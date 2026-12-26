---
title: "Справочник: CLI, пути, 44 встроенных plugin-а, SDK и бюджеты"
---

<div class="section-kicker">PI ROAM / REFERENCE · v1.11.0</div>

# Справочник: CLI, пути, 44 встроенных plugin-а, SDK и бюджеты

---

Полный эксплуатационный справочник по `@earendil-works/pi-roam@1.11.0` (commit `a6f957f279`). Для работы требуется **Node.js `>= 26.15.1`**.

## 1. Полный CLI `pi-roam` и глобальные флаги (`apps/roam/src/bin.ts`)

| Команда | Категория | Поведение |
| --- | --- | --- |
| `pi-roam [start]` | Жизненный цикл | Запускает Pi Roam под Supervisor-ом (`--pi default` по умолчанию слушает `8799`; именованные Pi выделяют свободный порт `0` и сохраняют его в `<data>/port.json`) |
| `pi-roam server` | Жизненный цикл | Запускает Server на переднем плане без Supervisor-а (для отладки или внешнего менеджера служб) |
| `pi-roam status` | Жизненный цикл | Запрашивает статус и порт по локальному командному каналу (Unix socket / Win Named Pipe HMAC) |
| `pi-roam stop [--wait <s>]` | Жизненный цикл | Корректно останавливает Server и активные Worker-ы |
| `pi-roam restart` | Жизненный цикл | Прогоняет проверку `startCheck`; при успехе завершается с кодом `75` (`RESTART_EXIT`) для немедленного перезапуска Supervisor-ом |
| `pi-roam apply` | Жизненный цикл | Горячо применяет ожидающие изменения plugin-ов/конфигурации через `PluginChanges` по цепочке Server → Workers → Clients |
| `pi-roam list [--json]` | Жизненный цикл | Перечисляет настроенные/запущенные экземпляры Pi на этой машине |
| `pi-roam paths [--json]` | Жизненный цикл | Выводит разрешённые каталоги Config / Data / State / Cache |
| `pi-roam login [--radius \| --link]` | Аутентификация и эксплуатация | Выполняет вход в Pi (запуская его, если он остановлен). `--radius`: вход Pi в Radius; `--link`: выпускает **свежую одноразовую ссылку владельца на 10 минут**, которая открывается на этой машине (не ссылка устройства) |
| `pi-roam logout` | Аутентификация и эксплуатация | Выводит работающий Pi **из Radius** (останавливая модели, инструменты, машины и удалённый доступ Radius); **локальные браузеры, вошедшие в Pi, остаются в системе** |
| `pi-roam config [check] [--json]` | Аутентификация и эксплуатация | Выводит объединённые Device Policy + Pi Config или проверяет конфигурацию |
| `pi-roam restore [--from <dir> \| --radius] [--device <id>]` | Аутентификация и эксплуатация | Восстанавливает хранилища Server-а и сессий (для Secrets требуется ключ восстановления в Crockford Base32) |
| `pi-roam migrate [--dry-run]` | Аутентификация и эксплуатация | Выполняет только прямые (forward-only) миграции данных (`--dry-run` показывает предварительный просмотр) |
| `pi-roam plugin new <dir> --name ... --description ...` | Разработка plugin-ов | Создаёт каркас plugin-а с 3 фасетами (`plugin.json`, `package.json`, точки входа фасетов) |
| `pi-roam plugin check [<dir>] [--json]` | Разработка plugin-ов | Проверяет манифест, границы импортов и вывод esbuild |
| `pi-roam plugin off\|on <names...> [--only]` | Управление plugin-ами | Отключает/включает plugin-ы (с учётом `BASE_REQUIRED` и блокировок политики) |
| `pi-roam plugin list [--json]` | Управление plugin-ами | Перечисляет обнаруженные plugin-ы, корни, состояние включения и диагностику |
| `pi-roam plugin install\|remove\|update\|retry\|check-updates\|sources` | Источники | Управляет внешними источниками plugin-ов из npm / Git / папок |

**Глобальные флаги**: `--pi <name>` (по умолчанию `default`), `--dir <path>` (сводит все 4 каталога в одну папку), `--port <n>` (`8799` **только для Pi `default`**; именованные Pi по умолчанию используют `0`, приоритет: `--port` > `pi.json` > `<data>/port.json` > значение по умолчанию), `--host <addr>` (`127.0.0.1`), `--public-host <name>`, `--json`, `--version`, `--help`.

## 2. Кроссплатформенная структура каталогов (`src/files.ts`, `packages/env/docs/paths.md`)

| Категория | macOS | Linux (XDG) | Windows | Права доступа и видимость для агентов |
| --- | --- | --- | --- | --- |
| **Config** | `~/.config/pi/server/<name>`<br>Общие plugin-ы: `~/.config/pi/plugins/` | `$XDG_CONFIG_HOME/pi/server/<name>`<br>Общие plugin-ы: `~/.config/pi/plugins/` | `%USERPROFILE%\.config\pi\server\<name>`<br>Общие plugin-ы: `%USERPROFILE%\.config\pi\plugins\` | Принадлежит пользователю; **никогда не подвергается `chmod`** (безопасно для Nix/`home-manager`); **виден агентам** для живого редактирования plugin-ов |
| **Data** | `~/Library/Application Support/Pi/pis/<name>` | `$XDG_DATA_HOME/pi/pis/<name>` | `%LOCALAPPDATA%\Pi\pis\<name>` | Приватный `0700`; входит в `MachineHost.hidden` (**скрыт от агентов**) |
| **State** | `~/Library/Logs/Pi/pis/<name>` | `$XDG_STATE_HOME/pi/pis/<name>` | `%LOCALAPPDATA%\Pi\logs\pis\<name>` | Приватный `0700`; входит в `MachineHost.hidden` |
| **Cache** | `~/Library/Caches/Pi/pis/<name>` | `$XDG_CACHE_HOME/pi/pis/<name>` | `%LOCALAPPDATA%\Pi\cache\pis\<name>` | Приватный `0700`; можно безопасно очищать |

> **Ключ Secrets вне основного канала**: мастер-ключи файлового хранилища (file vault) находятся вне `<data>` и вне резервных копий — по пути **`<dirname(dataDir)>/.<basename(dataDir)>.secrets-key-<sha256(vault)>/key`** (с одной ведущей точкой, `plugins/secrets/file-vault.ts:208`) — или в macOS Keychain. `<data>/server/search.sqlite` является производным и исключён из резервных копий.

## 3. Экспорты SDK (`@earendil-works/pi-roam/v1*`) и 44 встроенных plugin-а

| Путь экспорта | Фасет | Сборка | Назначение |
| --- | --- | --- | --- |
| `@earendil-works/pi-roam/v1` | Общий | Внешний singleton | Общие схемы, ID Things, построители `pi-schema` |
| `@earendil-works/pi-roam/v1/server` | `server` | Внешний singleton | Регистрация Things (`workspace`/`thing`/`interface`/`seed`/`keyed`/`kept`/`thingValue`), допуск World |
| `@earendil-works/pi-roam/v1/worker` | `worker` | Внешний singleton | `admitBySessionAccess`, контекст Worker-а, hook-и Harness |
| `@earendil-works/pi-roam/v1/web` · `/v1/web/kit` | `web` | Внешний singleton | `namedContext`, `componentOf`, hook-и Chrome, `PageSlot`, `HeldStore`, UI-kit Elanor |
| `@earendil-works/pi-roam/v1/testing`<br>`/v1/testing/component` · `/v1/testing/register` | Только тестовые harness-ы | **Никогда не копируется; запрещён в runtime-фасетах** | `testServer`, утилиты тестирования компонентов и глобальная регистрация тестовых hook-ов (`PLUGIN_API_FILES`, `install.ts:144-148`) |
| `@earendil-works/pi-roam/v1/<plugin>`<br>`/v1/<facet>/<plugin>` | Соответствующий фасет | **Отслеживаемая копия (горячая перезагрузка)** | Публичные контракты и UI-токены встроенных plugin-ов |

**Все 44 встроенных plugin-а (`apps/roam/plugins/`)**:
- **Обязательные базовые (6)**: `sign-in`, `chrome`, `things`, `host-bridge`, `control`, `runner`
- **Сессии и агенты (9)**: `sessions`, `harness`, `tools`, `model-tools`, `subagents`, `agent-to-agent`, `prompt`, `context`, `commands`
- **Модели, учётные данные и связность (8)**: `providers`, `auth`, `secrets`, `mcp`, `environments`, `ssh`, `shell-env`, `ports`
- **Кодинг и богатые поверхности (11)**: `coding`, `home`, `layout`, `transcript`, `files`, `git`, `vcs`, `terminals`, `markdown-documents`, `html-widgets`, `canvas`
- **Поиск, совместный доступ и полировка (10)**: `search`, `mentions`, `docs`, `radius`, `public-address`, `backup`, `preferences`, `translations`, `onboarding`, `debug`

## 4. Жёсткие инженерные пороги и бюджеты производительности

| Подсистема | Константа / метрика | Значение | Назначение |
| --- | --- | --- | --- |
| Worker сессии | `WORKER_V8_FLAGS` (`install.ts:85-92`) | **`<= 55 MiB USS`** (`--liftoff-only` для WASM undici, `--expose-gc`) | Делает модель «1 процесс на сессию» жизнеспособной на персональном железе |
| Worker сессии | `IDLE_MS` (`server.ts:316`) / `SERVER_SILENCE_MS` / `FORCED_EXIT_MS` | `5 min` / `5 min` / `3 s` | Сон по простою, самоостановка осиротевшего Worker-а, принудительный выход |
| Code Mode | `CODEMODE_HEAP_BYTES` (`worker.ts:193-204`) | **`64 MiB`**, поток QuickJS WASI | Ограничивает скрипты; поток завершается во время сна в ожидании одобрения человеком |
| Wire v5 | Один streamed token / ответ на 2 000 token-ов | **23 B** (`binaryCodec`) против 34 B (`textCodec`) против ~98 B (JSON-фрейминг); **~196 KiB → ~45–46 KiB** | Компактный streaming Delta `"a"` по сотовым каналам |
| Wire v5 | Сжатие и лимиты для недоверенных сторон (`part.ts:61`, `provider.ts:657,740`) | Raw deflate при `> 16 KiB`; недоверенные `child`-соединения отвергают сжатые аргументы `call` (`hold.params` отвергаются везде); **`16 MiB` на проводе / `64 MiB` после распаковки** | Останавливает decompression bomb-ы от браузеров/TUI (доверенный IPC не ограничен) |
| Wire v5 | Окна потока (`state` / недоверенный `call` / `event`) | **`K = 2`** / **`N = 10,000`** / **`32`** | Никакого накопления устаревшего состояния; state сбрасывается перед `result`/`error` |
| Chord Delta / Store | Схлопывание `PendingOps` / чанки `rows` / `PROBES_PER_READ` (`skip.ts:34`) | **`10,000` операций** / **`100` строк на чанк** / **`8` проб** | Защищает медленных наблюдателей, избегает долгих блокировок и шквала проб |
| Горячая перезагрузка Chord | `reloadDrainTimeout` / `unbound_long` (`host.ts:843-1185`) | **`5 s`** / **`5 s`** | Ограниченный по времени дренаж `old: true` + мгновенный разрыв цикла `reload-cycle.ts` |
| HTML-виджеты | `pi.state` / `pi.send` / `pi.presence` (`frame.ts:142-156`) | `1 MiB` / `64 KiB` / `10 Hz` | Ограниченный обмен сообщениями с непрозрачным origin-ом (`origin === "null"`) |
| Терминалы | `MAX_AGENT_TERMINALS` (`tools-object.ts:47`) / кольцевой буфер / коды закрытия | **`8` открытых агентом** / **`4 MiB`** / `CLOSE_ACCESS = 4409`, `CLOSE_FORBIDDEN = 4403` | Ограничивает порождение терминалов агентом, переживает перезапуски, различает понижение прав и отзыв |
| Transcript / хост страницы | `KEEP_ROWS` / `STEP_ROWS` / `TRIM_PAST` / `BLOCK_LINES` / `HeldStore` | `30` / `10` / `100` / **`64`** (`code-colors.ts:50`) / **`30 s`** | Плавные длинные треды и переключение вкладок без мерцания |

---

[Назад на главную Pi Roam →](/ru/pi-roam/) · [Полное издание на китайском →](/zh-CN/pi-roam/)
