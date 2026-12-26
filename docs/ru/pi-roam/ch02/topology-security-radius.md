---
title: "Топология, Worker-ы на 55 MiB, аутентификация без cookie, Secrets и Radius"
---

<div class="section-kicker">PI ROAM / CH 02 · TOPOLOGY, SECURITY & RADIUS</div>

# Топология, Worker-ы на 55 MiB, аутентификация без cookie, Secrets и Radius

---

Pi Roam разделяет персональный хост агентов на четыре взаимодействующих слоя — **Supervisor**, **Server**, **Worker-ы на 55 MiB для каждой сессии** и **Rust-демон `pi-env`**, — связанных браузерной аутентификацией без cookie, внеполосными (out-of-band) Secrets на AES-256-GCM, отказоустойчивой по закрытию (fail-closed) Device Policy и совместным доступом через Radius с нулевой связанностью.

## 1. Четырёхслойная топология процессов и `startCheck`

```text
[Browser / macOS & Windows Native Apps / Radius Shell]
   ├── WebSocket /chord (subprotocol: ["pi-roam", "pi.token.<token>"])  ──▶ Chord Link
   ├── WebSocket /x/pi.terminals/attach/:session/:terminal              ──▶ Dedicated PTY WS
   ├── Sandboxed <iframe> /x/pi.html-widgets/frame (opaque origin)      ──▶ postMessage bridge
   └── HTTP /_pi-roam/* (compat /_p4/*), /x/<plugin>/*
          │
          ▼
[Supervisor (supervisor.ts)] ──monitors──▶ [pi-roam Server (server.ts)]
   │  lock: <data>/supervisor.sock            │  lock: <data>/server.sock (Win: Named Pipe + HMAC)
   │  log:  <state>/logs/server.log           │  store: <data>/server/store.sqlite + search.sqlite
   │  fail: <state>/start.json                │  runs: Chord HTTP / ObservedPlugins / World
          │                                          │
          │                                          ▼  IPC Link + Session({ session }) admitRoute
          │                                 [Session Worker (worker.ts)] (1 per active session)
          │                                    ├── store: <data>/workers/<session>/store.sqlite
          │                                    ├── budget: <= 55 MiB USS (WORKER_V8_FLAGS)
          │                                    ├── runs: Durable Harness + SessionObjects
          │                                    └── thread: codemode-worker.ts (QuickJS WASI 64 MiB)
          │                                          │
          ▼                                          ▼
[pi-env Daemon (Rust)]  (local / SSH / Radius: persistent PTYs & remote files/commands)
```

### Backoff в Supervisor и шлюз перед перезапуском (`supervisor.ts`, `start-check.ts`)

`supervisor.ts` отслеживает, отправил ли сервер IPC-сообщение `{ kind: "listening", port }`, чтобы отличать неверную конфигурацию запуска от падений во время работы:
- Выход с кодом `0`: чистое завершение; Supervisor тоже завершается.
- Выход с кодом `75` (`RESTART_EXIT`) после начала обслуживания: **немедленный перезапуск** без backoff.
- Падение после начала обслуживания: экспоненциальный backoff `1s → 2s → 4s → … → 30s` (`FIRST_DELAY_MS = 1000`, `LONGEST_DELAY_MS = 30_000`), сбрасывается через `60s` (`SETTLED_MS`).
- Выход до начала обслуживания: немедленное завершение с записью структурированного `<state>/start.json` (`config | policy | sources | plugins | port | other`), чтобы неверная конфигурация никогда не приводила к циклу перезагрузок.
- Сбой запуска после предыдущего успешного запуска: до `TRIES = 5` повторов (1/2/4/8/16s) и отчёт `FAILED_STARTS` следующему живому экземпляру.

Перед любым контролируемым перезапуском **`apps/roam/src/start-check.ts`** проверяет: (1) Device Policy разбирается без ошибок, (2) `package-lock.json` совпадает с `node_modules/.package-lock.json`, (3) ни один `dist/` рабочего пространства не старше `src/`, (4) холостые запуски `bin.ts --version`, `worker.ts` и `supervisor.ts` завершаются с кодом `0` и (5) за время проверки не изменился ни один файл. Если какой-либо шаг не проходит, **работающий сервер отказывается перезапускаться** и возвращает точную команду для исправления.

### Как удержать каждый Session Worker в пределах `<= 55 MiB USS`

Изоляция каждой сессии в отдельном процессе остаётся доступной на персональных ноутбуках благодаря **`WORKER_V8_FLAGS`** в **`apps/roam/src/install.ts:85-92`**:
- **`--liftoff-only`**: отключает второй, оптимизирующий уровень компиляции V8 именно для **WebAssembly (HTTP-парсер `undici`)** — а не для JavaScript, — экономя мегабайты скомпилированного Wasm-кода на каждом Worker-е;
- `--optimize-for-size`, `--max-semi-space-size=4`, `--gc-memory-reducer-start-delay-ms=8000`, `--managed-zone-memory`;
- `--expose-gc`: позволяет `pi-images` немедленно запускать GC после всплесков вроде PNG 4000×3000 (по замерам память стабилизируется на ~35 MiB вместо 43–44 MiB).

Worker-ы подключают кеш компиляции `<cache>/workers` и сразу удаляют `NODE_COMPILE_CACHE` из своего окружения, чтобы shell-команды агента никогда его не засоряли, работают без накладных расходов на `esbuild` и самостоятельно останавливаются по трём таймерам: `SERVER_SILENCE_MS = 300_000`, **`IDLE_MS = 300_000`** (**`apps/roam/src/server.ts:316`**) и `FORCED_EXIT_MS = 3000`.

### Локальный командный канал (`local-socket.ts`, `local-pipe.ts`)

Команды CLI обходят HTTP через приватный локальный канал:
- **POSIX (macOS / Linux)**: каталог данных с правами `0700` и атомарным временным сокетом + `rename` в `server.sock` (с откатом на короткую символическую ссылку в `DARWIN_USER_TEMP_DIR` или `$XDG_RUNTIME_DIR`, если длина пути превышает `MAX_SOCKET_PATH_BYTES`: 103 B в macOS / 108 B в Linux).
- **Windows**: именованный канал `\\.\pipe\pi-roam-<hash>` в паре со случайным `server.key` в `<data>`. CLI отправляет случайный nonce и **требует от сервера корректное HMAC-доказательство**, прежде чем отправить любую команду (иначе — `unproven`), что предотвращает атаки с захватом локального канала (pipe-squatting).

## 2. Аутентификация по токенам без cookie, хранилище Secrets и двухуровневая политика

Поскольку браузерные cookie изолируются по хосту и **никогда по порту** — превращая любой dev-сервер на `localhost:3000` в вектор CSRF/утечки против `localhost:8799`, — Pi Roam полностью запрещает cookie:

1. **Закрепление токена за вкладкой**: непрозрачные токены хранятся в `localStorage` (`pi.sign-in`) и закрепляются в `sessionStorage` каждой вкладки (`pi-roam.page-sign-in`).
2. **Аутентификация через подпротокол WebSocket**: `/chord` аутентифицируется через `["pi-roam", "pi.token.<token>"]`; сервер возвращает в ответ только `"pi-roam"`. При переподключении проверяется `GET /_pi-roam/signed-in` с `Authorization: Bearer <token>`, а `POST /_pi-roam/sign-out` закрывает через `SignInLinks` только соединения, принадлежащие этому входу.
3. **Две 10-минутные ссылки, хранящиеся только в виде хеша, против ссылок-приглашений для участников**:
   - **2 одноразовые 10-минутные ссылки, хранящиеся только в виде хеша** (секрет отбрасывается после хеширования):
     - **Ссылка Owner**: `/_pi-roam/sign-in/owner/` (одноразовый вход владельца на этой машине).
     - **Ссылка Device**: `/_pi-roam/sign-in/link/` (`plugins/sign-in/device-link.ts:36`, `DEVICE_LINK_MS = 10 * 60_000`, привязывает другое устройство того же человека).
   - **Ссылка-приглашение для участника** (`/_pi-roam/invite/#<id>.<secret>`, `src/things/invites.ts:48`): по умолчанию действует **7 дней** (настраивается от **1 минуты до 90 дней**, **от 1 до неограниченного числа использований**). Секрет находится во фрагменте URL после `#` (никогда не попадая в HTTP-логи и прокси), и, в отличие от ссылок Owner/Device, сервер хранит **секрет вместе с его хешем**, чтобы держатели права Share могли позже снова скопировать ссылку-приглашение.

### Внеполосные Secrets на AES-256-GCM (`plugins/secrets/`)

API-ключи provider-ов и OAuth-токены шифруются **AES-256-GCM** в SQLite сервера и привязываются к жизненным циклам Thing через `ThingRecords`/`ThingCleanups`. Мастер-ключ хранится **вне `<data>` и вне резервных копий**:
- POSIX / файловое хранилище (`plugins/secrets/file-vault.ts:208`): **`<dirname(dataDir)>/.<basename(dataDir)>.secrets-key-<sha256(vault)>/key`** (одна ведущая точка, каталог `0700`, файл `0600`).
- macOS: опционально системный Keychain через CLI `security` (чтение по требованию, без резидентной копии в открытом виде) плюс экспорт ключа восстановления в Crockford Base32.
- **Жёсткая изоляция**: Session Worker-ы и инструменты агентов **никогда** не могут прочитать Secrets в открытом виде; привилегированные возможности сервера подставляют учётные данные от их имени.

### Device Policy (fail-closed) > Pi Config (`src/config/`)

| Слой | Пути на платформах | Доверие и семантика отказа |
| --- | --- | --- |
| **Device Policy** | Linux `/etc/pi/<file>` + `<stem>.d/*.json`<br>macOS `/Library/Application Support/Pi/...` и управляемые настройки `com.earendil.pi`<br>Windows `HKLM\SOFTWARE\Policies\Pi\Policy` | Владелец — Root/Admin; **fail-closed** (любая ошибка разбора запрещает запуск) |
| **Pi Config** | `<config>/pi.json`, `mcp.json`, `models.json`, `keybindings.json` | Владелец — пользователь; дружелюбно к read-only в Nix / `home-manager` (к файлам никогда не применяется `chmod`) |

Device Policy предоставляет `policy.restrict` (`make`/`allow`/`deny` для каждого Kind/Interface) и `policy.value` + `lock: true` на начальных значениях `Global` — пробивая любой переключатель скрытия и Quiet Place, — и применяется атомарно внутри SQLite `tx.check` через `checkLocks`.

## 3. Совместный доступ через сеть с помощью Radius (`pi-server.host.v6`)

Необязательный plugin `plugins/radius/` подключает ваш локальный Pi к Radius по протоколу хоста **`pi-server.host.v6`** (заменяющему v5 из `p2`) с соблюдением двух инвариантов (`apps/roam/docs/radius-sharing.md`):

1. **Pi решает, Radius зеркалирует**: Pi остаётся единственным источником истины для авторизации и при изменениях отправляет полную таблицу доступа через `PUT /v1/servers/:id/access` (`{ users, admissions }`).
2. **Вход, привязанный к каналу**: каждое ретранслируемое соединение несёт проверенную облаком идентичность канала (`owner`, `user`, `admission`, `joining` / `joiningUser`). Pi проверяет, что principal из `pi.token` строго совпадает с идентичностью канала, — украденный токен нельзя воспроизвести ни через какой другой канал Radius. Анонимное погашение приглашения прикрепляет `x-radius-admit: <id>` к единственному ответу на погашение, чтобы edge Radius и Pi выпускали учётные данные атомарно.

### Граница нулевой связанности: 3 реестра Chord + 1 local-объект Things

Базовый runtime и `plugins/sign-in` ничего не знают о Radius (это проверяется в CI тестом `apps/roam/test/radius-boundary.test.ts`). Развязка проходит ровно через четыре контракта:
- **3 реестра Chord**: `PublicAddresses`, `PiRelays` и `RelayedIdentities`;
- **1 `local`-объект слоя Things**: **`RolePersons`** (`apps/roam/src/things/contract.server.ts:1224`) — живой объект на основе World, сообщающий, какие люди имеют роли в рабочем пространстве, чтобы `plugins/radius` мог вычислить свой зеркальный список доступа.

> **Далее:** [Глава 3: Слой Things и движок World →](/ru/pi-roam/ch03/things-and-world)

> **Источники:** `apps/roam/src/install.ts`, `supervisor.ts`, `start-check.ts`, `server.ts`, `worker.ts`, `local-socket.ts`, `local-pipe.ts`, `src/config/`, `src/things/invites.ts`, `src/things/contract.server.ts`, `plugins/sign-in/device-link.ts`, `plugins/secrets/file-vault.ts`, `plugins/radius/`, `apps/roam/test/radius-boundary.test.ts`
