---
title: "Хост страницы, приложения, нативные оболочки, непрозрачные виджеты и терминалы"
---

<div class="section-kicker">PI ROAM / CH 06 · APPS, WIDGETS & TERMINALS</div>

# Хост страницы, приложения, нативные оболочки, непрозрачные виджеты и терминалы

---

Одна вкладка браузера Pi Roam или одно нативное окно рабочего стола одновременно координирует **три отдельных канала связи с радикально разными профилями безопасности и пропускной способности**: управляющий WebSocket Chord, iframe-ы HTML-виджетов с непрозрачным origin-ом, общающиеся через `postMessage`, и выделенные байтовые WebSocket-ы терминалов, подключённые к Rust-демонам `pi-env`.

## 1. Хост страницы, `HeldStore`, `pickApp` против `pickHomeApp` и 7 представлений `keepMounted`

Браузерный хост работает на React 19 + `@base-ui/react` + Elanor и требует **Navigation API** (`"navigation" in window`: Chrome 102+, Safari 26.2+, Firefox 147+; старые браузеры отображают `<TooOld />`).

- **`HeldStore` (удержание 30 с)**: когда представление размонтирует удалённую ссылку Chord, `HeldStore` поддерживает нижележащий Hold живым ещё **30 секунд**, устраняя мерцание при быстром переключении между сессиями или документами.
- **`Locate` + маршрутизация приложений (`apps/roam/src/things/app-order.ts`)**: URL-адреса входа вида `/at/w/<workspace>?from=<app>` разрешают цепочку предков и значения по умолчанию за 1–2 обмена с сервером, а затем чётко разделяют два правила маршрутизации:
  - **`pickApp` (`app-order.ts:24`, маршруты к целевому workspace-у/Thing-у)**: проверяет `?view=` (возвращает `NONE` для автономного представления), затем `?app=`, затем настройку `"Opens with"` самого глубокого предкового workspace-а — и **возвращает `NONE`, если ничего не подошло**.
  - **`pickHomeApp` (`app-order.ts:101`, маршрут Home)**: проверяет явный запрос / значение по умолчанию при установке, а затем откатывается к **порядку регистрации приложений**.
- **`PaneLayout` и 7 plugin-ов с `keepMounted: true`**: многопанельные разбиения (`plugins/layout/`, поддерживающие `extendIntoTitleBar: true` с расчётом безопасных областей через `useTitleRow`) выставляют **`keepMounted: true`** для **7 представлений с состоянием** — **`canvas`**, **`files`**, **`html-widgets`**, **`markdown-documents`**, **`terminals`**, **`transcript`** и **`vcs`**, — сохраняя DOM, WASM, iframe и состояние прокрутки при переключении вкладок.

### Три механизма расширения UI и нативные настольные приложения

Вместо парсинга DOM или monkey-patching-а UI-plugin-ы расширяют workspace через три hook-а с горячей перезагрузкой (`apps/roam/docs/ui-extension-points.md`):
1. **Замена токенов компонентов**: `componentOf(Token, Impl, { replaces: true })` (`TitleBarView`, `RailView`, `PaneTab`, `ComposerFooterView`, `AnswerFoot`).
2. **Реестры позиций**: `contribute` карточек или renderer-ов в `CodingRailSections`, `SessionParts`, `ComposerParts`, `HomeParts`, `ToolCards`, `EntryRenderers`, `FileViewers`, `MentionTypes` (например, 12-шаговое руководство *«Build your Pi»* из `plugins/onboarding/` встраивается в Home без единой ветки `if (onboarding)` в базовом коде).
3. **Декларативная встраиваемая инъекция**: `<TitleBarItem>`, `<TitleBarTitle>` и `useChrome`.

Две тонкие нативные оболочки оборачивают ту же самую web-поверхность и координируют безопасные области + показ первой отрисовки без вспышки через **`plugins/host-bridge/`**:
- **`apps/roam-mac`**: SwiftUI + `WebView` (macOS 26.2+ / WebKit 26.2+ на Apple Silicon ради Navigation API), плавающие нативные «светофорные» кнопки окна, Back/Forward, Home и переключатель между несколькими Pi — локальными и связанными через Radius.
- **`apps/roam-windows`**: C# + WinUI 3 (Windows App SDK 2.7) + WebView2 (Windows 11 x64/ARM64, Native AOT + автообновления MSIX). `Pi.Core/LocalPiChannel.cs` аутентифицирует локальный Pi через его Windows **Named Pipe + HMAC challenge** (`apps/roam/src/local-pipe.ts`), чтобы получить его origin и ссылки владельца, никогда не запуская и не останавливая саму службу Pi.

## 2. HTML-виджеты в sandbox-е с непрозрачным origin-ом (`plugins/html-widgets/`)

Сгенерированные агентом интерактивные дашборды на HTML/JS/CSS выполняются внутри строжайшего sandbox-а браузера (`apps/roam/plugins/html-widgets/frame.ts:142-156`):

1. **Непрозрачный origin (`origin === "null"`)**: отдаётся через подписанный одноразовый `/x/pi.html-widgets/frame` с `FRAME_CSP`:
   ```http
   Content-Security-Policy: default-src 'none'; script-src 'unsafe-inline' 'unsafe-eval' 'wasm-unsafe-eval' https:; ...
   sandbox allow-scripts allow-modals
   ```
   **Отсутствие `allow-same-origin`** даёт каждому виджету непрозрачный origin, блокируя на уровне движка браузера доступ к `localStorage` страницы Pi (`pi.token`), IndexedDB или same-origin API. Доступ к сырому HTML `source` — это тик **только для агентов** (`plugins/html-widgets/README.md:97-105`).
2. **Двухэтапный мост `postMessage` и упорядочивание «в полёте»**: поскольку непрозрачный origin не может загружать статические ресурсы Pi, Server встраивает крошечный `BRIDGE_SCRIPT`; по готовности родитель (`widget-frame.tsx`) отправляет в iframe ~40 KB Chord Delta `state-bridge.ts`, который предоставляет:
   - **`pi.state`** (1 MiB синхронизируемого JSON, защищённого **упорядочиванием «в полёте»** (flight ordering), так что оптимистичные записи и подтверждения сервера никогда не применяются дважды),
   - **`pi.presence`** (эфемерные многопользовательские курсоры/фокус с частотой 10 Гц),
   - **`pi.send`** (64 KiB структурированного намерения пользователя, маршрутизируемого через `SessionControl.send`),
   - обратную связь о 20 последних ошибках выполнения плюс инструменты инспекции для агента (`frames()` и живой `run(code)`).

## 3. Постоянные терминалы: `pi-env hold`, раздельная загрузка WASM `ghostty-vt` и `CLOSE_ACCESS`

Интерактивные терминалы производят многомегабайтные всплески байтов, которые никогда не должны делить WebSocket с JSON-состоянием Chord, чувствительным к задержкам (`plugins/terminals/`):

- **PTY, устойчивые к сбоям и перезапускам**: PTY живут внутри Rust-**демона `pi-env`** целевой машины через `pi-env hold` (с кольцевым буфером вывода на **4 MiB**). Закрытие браузера, перезагрузка plugin-ов, падения Worker-ов и полные перезапуски Server-а оставляют работающие сессии `vim` и сборки нетронутыми.
- **Раздельная загрузка WASM `libghostty-vt`**:
  - **Браузер**: загружает `ghostty-vt.wasm` через статический импорт ресурса Vite `?url` (**`plugins/terminals/ghostty-module.ts:5`**), инстанцируя его один раз на окно при первом показе терминала и добавляя `'wasm-unsafe-eval'` в CSP страницы.
  - **Server**: использует **`pluginFile`** Chord (**`plugins/terminals/ghostty-wasm.ts`**) исключительно для **серверной headless-эмуляции терминала** (агентские `read`/`capture`).
- **Выделенный WS и понижение прав на лету (`attach.ts`, `socket-protocol.ts`)**: браузеры подключаются напрямую к `/x/pi.terminals/attach/:session/:terminal` с побайтовым управлением потоком `ACK_BATCH` и тихим переподключением после 3 ping-ов, отслеживая при этом доступ к `Machines`:
  - **`Use` (`here: true`)**: доступ на чтение/запись; **последний печатавший получает владение размером (Resize Ownership)**.
  - **Понижение/смена между `Use` и `Read`**: Server немедленно закрывает соединение с **`CLOSE_ACCESS = 4409`**, побуждая клиента чисто переподключиться в режиме только для чтения.
  - **Полная потеря доступа**: Server окончательно закрывает соединение с **`CLOSE_FORBIDDEN = 4403`** (`FINAL_CLOSES` — клиент не переподключается).
- **Лимит терминалов агента**: `pi__terminals__tools` (`open`, `send`, `read`, `capture`, `list`, `close`, идемпотентны по ключу вызова) применяет **`MAX_AGENT_TERMINALS = 8`** (**`tools-object.ts:47`**) именно к терминалам, **открытым агентом**, в рамках сессии (терминалы, открытые человеком, не ограничены).

<LiveLab id="R.3" />

> **Далее:** [Справочник: команды CLI, кроссплатформенные пути, 44 plugin-а, SDK и бюджеты →](/ru/pi-roam/reference/cli-plugins-budgets)

> **Источники:** `apps/roam/docs/ui-extension-points.md`, `src/things/app-order.ts`, `plugins/layout/`, `plugins/html-widgets/frame.ts`, `widget-frame.tsx`, `plugins/terminals/ghostty-module.ts`, `ghostty-wasm.ts`, `attach.ts`, `socket-protocol.ts`, `tools-object.ts`, `apps/roam-mac/README.md`, `apps/roam-windows/README.md`
