---
title: "Ch 11 · Интеграция с Chord v2 и Rust-демон @earendil-works/pi-env"
---

<div class="section-kicker">PI DURABLE · CH 11 · CHORD v2 & PI-ENV DAEMON</div>

# Ch 11: Интеграция с Chord v2 и Rust-демон `@earendil-works/pi-env`

## Смотрим, как ломается: выводим durable-движок за пределы одного локального процесса

Ваш durable-движок уже переживает произвольные `SIGKILL` на SQLite. Теперь попробуйте сделать его основой настоящей многомашинной персональной платформы ([Pi Roam](/ru/pi-roam/)):

1. **Дублирование состояния и разделённые транзакции**: в вашей платформе живые объекты UI/рабочего пространства находятся в Chord v2, *а* разговоры — в Pi Durable. Если они пишут в разные базы SQLite с разными журналами синхронизации, перезагрузки плагинов гоняются с выполняющимися задачами, а резервные копии распадаются на два несогласованных снимка.
2. **Хрупкое удалённое выполнение**: запуск tools через самодельный `ssh host "bash -c ..."` умирает в ту же секунду, когда моргает Wi-Fi, теряет удалённые dev-серверы и PTY с `vim` при перезапуске, оставляет осиротевшие процессы-внуки в Windows и не может достучаться до приватных внутренних HTTP/stdio MCP-серверов за корпоративным NAT, не открывая входящих портов!

Pi `v1.11.0` аккуратно решает обе половины задачи с помощью **3 чётких швов интеграции с Chord v2** и **Rust-демона `@earendil-works/pi-env` на 18 480 строк**.

---

## 1. Три шва интеграции с Chord v2

В `v1.11.0` `@earendil-works/chord` вырос более чем в 10 раз (до **85 749 LOC**) и превратился в полноценный runtime живых объектов, дельта-хранилища и 4-фазной горячей перезагрузки. Вместо того чтобы переплетать внутренности, `pi-durable` встречается с Chord v2 по **трём явным швам** (плюс общие вспомогательные subpath `@earendil-works/chord/{context,delta,output,sqlite,telemetry-sqlite}`):

| Шов | Исходный файл | Точный механизм |
| --- | --- | --- |
| **1. `StoreStorage`** | `packages/durable/src/storage/store/storage.ts` | Занимает эксклюзивное пространство имён `owner` внутри `ChordStore` для всех таблиц Durable (`Conversations`, `Entries`, `EntryHeads`, `RecordIds`, `Submissions`, `Tasks`, документы). Отображает Group Commit из Durable прямо в **`ChordStore.commitSeries(...)`** (одна общая SQLite-транзакция + журнал Outbox!) и подключает `Storage.publishing()` к `batch.within(...)` из Chord, чтобы все наблюдающие объекты Chord обновлялись в одном атомарном батче публикации. |
| **2. `registryReader()`** | `packages/durable/src/harness/registry-reader.ts` | Адаптирует реактивный `RegistryValue<RegistrySnapshot>` из Chord к `RegistryReader` из Durable (`snapshot()` + синхронный `subscribe()`). Как только Chord завершает 4-фазный hot reload плагина, Durable Harness принимает новые tools, hook и секции prompt внутри того же самого батча хоста. |
| **3. Мост `Observer<T>`** | `packages/durable/src/harness/` + `@earendil-works/chord/watch` | Синхронные `observeDoc` / `observeConversation` / `observeTaskGraph` / `observeCommits` питают `self.follow` / `whileFollowed` из Chord напрямую, **без двойной буферизации**, используя тот же самый коалесцер `PendingOps` на 10 000 операций и немедленно завершаясь с `failed`, если нижележащая Session закрывается. |

---

## 2. Rust-демон `@earendil-works/pi-env` (`18 480` LOC на Rust + `3 591` LOC на TS)

`@earendil-works/pi-env` (`packages/env/daemon/src/`, 53 файла на Rust) заменяет хрупкую обвязку «shell поверх SSH» единым самостоятельно разворачивающимся кроссплатформенным бинарником на Rust, который поддерживает три клиента `ExecutionEnv`:
- **`RemoteExecutionEnv`**: общается по SSH (`connectSsh` с автоматическим развёртыванием по SHA-256, строгим `knownHostsFile`, `controlPath`) или через relay-транспорт Radius с удалённым `pi-env serve`.
- **`LocalExecutionEnv`**: объединяет локальный `NodeExecutionEnv` с локальным `pi-env` ради `listFiles()` со скоростью Rust и учётом `.gitignore` (crate `ignore`) и нечёткого поиска `openFileSearch()` за миллисекунды (`nucleo-matcher`).
- **`DaemonCommandsExecutionEnv`** (`v1.11.0`): направляет работу с локальными файлами через Node, а все дочерние команды выполняет внутри локального `pi-env` — **настоятельно рекомендуется в Windows**, где Windows Job Objects предотвращают утечку осиротевших процессов-внуков.

### Бинарный фрейминг v1 (`packages/env/docs/protocol.md`)
1. **Синхронный handshake**: демон печатает `PI-ENV <token>\n`, чтобы клиент отбросил произвольный шум баннеров `.bashrc` / MOTD до начала бинарного фрейминга.
2. **13-байтовый заголовок фрейма в big-endian** (максимум 16 MiB на фрейм):
   ```text
   | u32 length | u8 type (1=req, 2=res, 3=err, 4=evt, 5=cancel, 6=ping) | u32 id | u32 jsonLen | UTF-8 JSON | raw payload |
   ```
3. **Приоритетное планирование и сторожевой таймер живости**: управляющие ответы, ошибки, ping и события `watch` **вытесняют** объёмный stdout; payload больше 64 KiB уступают очередь выводу; backpressure 4 MiB на поток; **ping каждые 5 с / самоуничтожение после 30 с тишины** предотвращают появление удалённых зомби-демонов после обрыва сети.
4. **Согласование возможностей (`hello.features`)**: динамически объявляет `listFiles`, `process`, `fsyncdir`, `search`, `pty`, `keptPty`, `forwards`, `http`, а также `hello.exe` и `hello.dataHome`.

### Разделение возможностей `serve` / `agent` / `http` и ключевые функции

| Подкоманда / режим | Что запускает | Критичные инженерные детали |
| --- | --- | --- |
| **`pi-env serve --token <hex>`** | Основной мультиплексированный RPC-демон (ФС, `fsyncdir`, поиск через `nucleo-matcher`, `exec`, `openProcess`, PTY) | В Linux убивает целые группы процессов через `pidfd`; в **Windows** использует передачу через переменную окружения **`PI_BASH_COMMAND`** (обходя лимит `argv` в 8 KB), **Windows Job Objects** (никаких осиротевших процессов-внуков) и встроенный **Microsoft ConPTY** (`conpty.dll` + `OpenConsole.exe` распаковываются при первом использовании в `conpty-<hash>` в Tools). `openProcess()` подключается напрямую к `PipeTransport` из `pi-mcp` для удалённых stdio MCP! |
| **`pi-env hold`** | Отсоединённый процесс-хранитель для постоянных интерактивных PTY (`keep: true`) | Поддерживает **кольцевой буфер вывода на 4 MiB**, переживающий отключения, перезапуски сервера и убийство worker (`ptyAttach` / `ptyList` / `ptyClose`). |
| **`pi-env http --token <hex>`** | Локальный/удалённый HTTP-переносчик (`openHttp()` / `connectionFetch()`) | Управление потоком `httpCredit` на 1 MiB, пул keep-alive на 64 слота и хранилище корневых CA операционной системы — локальные агенты и MCP OAuth прозрачно вызывают приватные внутренние API на удалённой машине без ручных SSH-туннелей. |
| **`pi-env agent`** (`install \| enroll \| status \| uninstall \| paths`) | Исходящий **обратный relay Radius** (`pi-server.host.v5`) | **Ноль открытых входящих портов, SSH не нужен вообще!** Поддерживает постоянный исходящий WebSocket поверх `rustls` + `aws-lc-rs` с гибридным постквантовым обменом ключами **`X25519MLKEM768`**, мультиплексируя каналы окружения и публичные/приватные пробросы портов HTTP+WS; нативно управляется через `systemd-user` / `launchd` / `schtasks` / `termux`. |

---

## 3. Жёстко заданные пути в Linux без XDG (`packages/env/docs/paths.md`)

> **Ключевой инвариант (почему `pi-env` намеренно игнорирует `$XDG_*` в Linux!)**
> Хотя **Pi Roam** в Linux учитывает `$XDG_CONFIG_HOME`, `$XDG_DATA_HOME`, `$XDG_STATE_HOME` и `$XDG_CACHE_HOME`, **`pi-env` в Linux явно НЕ читает НИКАКИХ переменных `XDG_*`**!
> Его пути в Linux **всегда** жёстко заданы относительно `$HOME`:
> - Данные (регистрация машины, учётные данные, установленный бинарник): **`~/.local/share/pi/env`**
> - Состояние (`agent.log`, `status.json`): **`~/.local/state/pi/env`**
> - Развёрнутые через SSH бинарники (`pi-env-<hash>`): **`~/.local/share/pi/tools`**
> - Загрузки (`uploads/<session>`): **`~/.local/share/pi/uploads/<session>`**
>
> **Почему?** Потому что команды `pi-env` вызываются из интерактивных login-shell, неинтерактивных сессий `ssh host command`, `cron` и менеджеров сервисов `systemd-user` — а они регулярно выставляют разные переменные `XDG_*` (или не выставляют их вовсе!). Жёсткая привязка к `$HOME` гарантирует, что каждый вызов найдёт **ровно ту же регистрацию машины** (вместо того чтобы случайно зарегистрироваться заново в одном shell и не суметь удалить регистрацию в другом). *(В Windows `%LOCALAPPDATA%\Pi\{env,logs\env,tools,uploads}` ОДИНАКОВ для всех процессов пользователя, поэтому `LOCALAPPDATA` учитывается; в macOS всегда используются `~/Library/Application Support/Pi/{env,tools,uploads}` и `~/Library/Logs/Pi/env`.)*

---

## Попробуйте сломать

1. **Почему самоуничтожение через 30 секунд есть у `pi-env serve`, но НЕТ у `pi-env hold`?**: если ноутбук теряет Wi-Fi на 2 минуты во время SSH-сессии, что происходит с эфемерным процессом `pi-env serve` и что — с отсоединённым PTY `pi-env hold`, в котором работает ваш сервер `pnpm dev`?
2. **Проверьте правило «без XDG» в Linux**: допустим, вы запускаете `XDG_DATA_HOME=/tmp/alt pi-env enroll` на Linux-машине. Куда `pi-env` запишет файлы регистрации и что покажет `pi-env paths`?
3. **Завершите арку из 3 книг**: у вас уже есть одноагентные циклы ([Книга 01 · Pi Agent](/ru/pi-agent/)), устойчивое к крахам durable-состояние + удалённое выполнение на Rust (Книга 02 · Pi Durable) и интеграция с Chord v2. Переходите к **[Книге 03 · Pi Roam](/ru/pi-roam/)**, чтобы увидеть, как всё это собирается в персональную агентную ОС из 44 плагинов с worker на 55 MiB!

> **Источники**: `packages/durable/src/storage/store/storage.ts`, `packages/durable/src/harness/registry-reader.ts`, `packages/env/docs/{protocol,http,agent,paths}.md`, `packages/env/src/index.ts`, `packages/env/daemon/src/`.
