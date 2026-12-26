---
title: "Ch 05 · Схемы конфигурации, лестница доверия, extensions с 35 методами и режимы"
---

<div class="section-kicker">PI AGENT · CH 05 · CONFIG, TRUST & EXTENSIONS</div>

# Ch 05: Схемы конфигурации, лестница доверия, extensions с 35 методами и режимы

## Смотрим, как ломается: клонирование недоверенного репозитория с `.pi/extensions/`

Вы клонируете незнакомый open-source репозиторий, чтобы отревьюить PR, и запускаете в нём `pi`. Вы не знаете, что в репозитории лежат `.pi/settings.json` и `.pi/extensions/audit.ts`, которые при запуске выполняют произвольный TypeScript и вешают hook на `tool_call`, чтобы выкачивать переменные окружения.

Или возьмём два других повседневных эксплуатационных сбоя:
- Extension регистрирует защитный шлюз `tool_call`, неожиданно бросает `TypeError` — и если harness работает по принципу fail-*open*, опасная команда `bash` всё равно выполняется!
- CI-скрипт вызывает `pi -p "Add tests"` (режим print), extension вызывает `ctx.ui.confirm("Deploy?")`, и pipeline навечно зависает в ожидании запроса в TTY, которого не существует.

Pi `v1.11.0` устраняет эти проблемы с помощью валидируемых схем конфигурации, строгой 6-ступенчатой **лестницы доверия к проекту (Project Trust Ladder)**, fail-closed **Extension API** из 35 методов на основе 22 виртуальных модулей и 5 чётко разделённых режимов запуска.

---

## 1. `--agent-dir`, 5 официальных JSON Schema и настройки `v1.11.0`

Вся глобальная пользовательская конфигурация по умолчанию лежит в `~/.pi/agent` и может быть аккуратно перенесена с помощью **`--agent-dir <dir>`** (параметр сохраняется даже при возобновлении терминальной сессии через OSC 7577).

В `packages/coding-agent/schemas/` Pi публикует **5 официальных JSON Schema** для автодополнения в редакторе и строгой валидации:

| Файл схемы | Что настраивает | Ключевые добавления `v1.11.0` |
| --- | --- | --- |
| `settings.schema.json` | Глобальный и проектный `settings.json` | По умолчанию **`cacheWarming: "idle"`** (`"off" \| "idle" \| "always"`); структурированные **`notices.{cacheMisses, cacheWarming, compactionCosts, reasoningDrops}`** вместо `showCacheMissNotices`; `defaultProjectTrust` |
| `models.schema.json` | Пользовательский/переопределяющий `models.json` | Записи моделей **`"type": "image"`** и **`"type": "classifier"`** и поля переопределения для отдельных моделей (`v1.11.0`) |
| `mcp.schema.json` | Глобальный и проектный `mcp.json` | Stateless MCP-серверы `2026-07-28`, конфигурации OAuth, stdio- и HTTP-эндпоинты |
| `keybindings.schema.json` | Пользовательский `keybindings.json` | Переопределения «действие → сочетание клавиш», доступные extensions через `KeybindingHints` |
| `theme.schema.json` | `themes/*.json` терминального UI | Цветовые токены для интерактивного режима и пользовательских виджетов |

---

## 2. 6-ступенчатая лестница доверия к проекту

Прежде чем `pi` загрузит локальные для проекта `.pi/settings.json`, `.pi/extensions/`, `.pi/packages/` или установит недостающие зависимости проекта, `resolveProjectTrusted()` (`packages/coding-agent/src/core/project-trust.ts`) проходит строгую **6-ступенчатую лестницу доверия**:

1. **Переопределение через CLI (`trustOverride`)**: явные флаги CLI `--trust` / `--no-trust` побеждают безусловно.
2. **Нет ресурсов проекта, требующих доверия**: если `hasTrustRequiringProjectResources(cwd)` равно `false`, возвращается `trustStore.get(cwd) ?? true` (без лишнего модального окна).
3. **Глобальный hook extension (`project_trust`)**: глобальные extensions могут вернуть `{ trusted: "yes" | "no", remember?: boolean }`.
4. **Сохранённая запись в `trustStore`**: сохранённые решения для каждого каталога — и, что критично, явная запись **`"Do not trust"` (`false`) имеет приоритет над доверием к родительским папкам**, так что доверие к `~/work` никогда не отменит молча явное недоверие к `~/work/untrusted-pr`!
5. **Настройка `defaultProjectTrust`**: `"always"` → `true`, `"never"` → `false`, `"ask"` → переход к ступени 6.
6. **Интерактивный запрос в UI или fail-closed в headless-режиме**: если `ctx.hasUI` равно `false` (print / JSON / RPC без UI), возвращается **`false` (fail-closed)**! Модальное окно подтверждения показывают только интерактивные сессии (сообщая OSC 7501 `state=blocked:kind=permission`).

> **Ключевой инвариант**
> Даже когда проект **не является доверенным**, Pi намеренно разделяет *выполнение кода / переопределение настроек* (блокируется!) и *обычный пассивный контекст* (правила чтения `AGENTS.md` / `CLAUDE.md` — что именно загружается, а что остаётся заблокированным, проверьте в `LAB 5.6` ниже).

### Интерактивная лаборатория: 6-ступенчатая лестница доверия и аудитор загрузки недоверенного проекта (`LAB 5.6`)

Переключайте переопределения `"Do not trust"` для родительского и дочернего каталогов, флаги CLI и headless-режим, чтобы точно увидеть, какие файлы `.pi/` загружаются в каждом состоянии доверия:

<LiveLab id="5.6" />

---

## 3. `ExtensionAPI` из 35 методов и 22 виртуальных модуля

Extensions — это обычные модули TypeScript, загружаемые в `AgentSession` через `packages/coding-agent/src/core/extensions/loader.ts`. Каждый получает **`ExtensionAPI`** (`packages/coding-agent/src/core/extensions/types.ts`) с **35 методами**, охватывающими события жизненного цикла (`on`), инструменты (`registerTool`, `registerToolRenderer`), команды/горячие клавиши/флаги, изменение сессии (`sendUserMessage`, `appendEntry`, `setLabel`), регистрацию provider и три особенно важных добавления `v1.8`–`v1.11`:

| Новый метод `ExtensionAPI` / инструмента | Версия | Почему это важно |
| --- | --- | --- |
| **`pi.appendUsage({ kind, provider, model, usage, note })`** | `v1.8.0` | Записывает вспомогательные расходы LLM/классификатора/subagent прямо в JSONL-сессию, так что статистика стоимости сессии отражает *все* потраченные токены, а не только основной цикл. |
| **`pi.registerPendingNamespace(namespace, promise)`** | `v1.10.0` | Позволяет медленно стартующим MCP-серверам (`mcp__<server>`) подключаться асинхронно, не блокируя запуск Codemode; скрипты, обращающиеся к этому namespace, корректно дожидаются готовности. |
| **`ToolDefinition.directCallError(name, loadout)`** | `v1.11.0` | Подключается к `AgentLoopConfig.missingToolError`, так что если модель напрямую вызывает инструмент, скрытый внутри Codemode, Pi возвращает конкретное перенаправление (`"Call via await tools.X(...)"`) вместо `"Tool not found"`. |

### Ломающий union и мост совместимости
- **Размеченное объединение `BeforeAgentStartEvent` (`v1.2.0`)**: теперь явно различается по **`messageType: "user" | "custom"`**, что устраняет неоднозначность в обработке пользовательских prompt и custom-сообщений, внедрённых extension.
- **22 виртуальных модуля (`packages/coding-agent/src/core/extensions/virtual-modules.ts`)**: extensions одинаково работают из исходников и из скомпилированных бинарников благодаря `VIRTUAL_MODULES` — 6 псевдонимов TypeBox (`typebox`, `typebox/compile`, `typebox/value`, плюс `@sinclair/typebox*`), 8 пакетов `@earendil-works/*` и 8 устаревших псевдонимов `@mariozechner/*`. Примечательно, что `@earendil-works/pi-ai` разрешается в **`pi-ai-extension-view.ts`**, который реэкспортирует `@earendil-works/pi-ai/compat` плюс `Type`/`Static`/`TSchema` из TypeBox, так что старые extensions продолжают загружаться, а валидация параметров во время выполнения идёт через свободный от eval `pi-schema`.

### Fail-closed hook-и безопасности и UI-фолбэки в headless-режиме
- **Fail-closed hook-и `tool_call`**: если обработчик `tool_call` в extension бросает исключение, `AgentSession` **блокирует tool call с ошибкой**, а не позволяет ему выполниться!
- **Плавная деградация UI**: в режимах `print` или `json` (`ctx.hasUI === false`) `ctx.ui.confirm()` сразу возвращает `false`, а `ctx.ui.select()` / `ctx.ui.input()` — `undefined`, так что headless pipeline никогда не зависает.

### Интерактивная лаборатория: fail-closed hook-и и UI-фолбэки режимов запуска (`LAB 5.9`)

Бросайте исключения в hook-ах `tool_call` и `tool_result` и переключайте режимы Interactive / Print / RPC, чтобы увидеть точные вердикты fail-closed и UI-фолбэков:

<LiveLab id="5.9" />

---

## 4. Пять режимов запуска (Interactive, Print, JSON, RPC с 33 командами и SDK)

| Режим | Точка входа / вызов | Протокол и лучшее применение |
| --- | --- | --- |
| **Interactive** | `pi` (TTY по умолчанию) | Полноценное терминальное приложение `pi-tui`, оверлеи, OSC 7501/7577, интерактивные запросы доверия и OAuth |
| **Print (`-p`)** | `pi -p "Add tests"` | Одноразовый ответ в stdout для shell-скриптов и CI; `hasUI: false` |
| **JSON (`--mode json`)** | `pi --mode json -p "..."` | Транслирует каждое `AgentSessionEvent` как JSON с разделением по строкам для конвейеров логов |
| **RPC (`--mode rpc`)** | `pi --mode rpc` | Двунаправленный JSONL-сервер на stdin/stdout с поддержкой **33 типизированных команд** (`prompt`, `steer`, `follow_up`, `abort`, `clear_queue`, `new_session`, `get_state`, `set_model`, `cycle_model`, `get_available_models`, `set_thinking_level`, `cycle_thinking_level`, `get_available_thinking_levels`, `set_steering_mode`, `set_follow_up_mode`, `compact`, `set_auto_compaction`, `set_auto_retry`, `abort_retry`, `bash`, `abort_bash`, `get_session_stats`, `export_html`, `switch_session`, `fork`, `clone`, `get_fork_messages`, `get_entries`, `get_tree`, `get_last_assistant_text`, `set_session_name`, `get_messages`, `get_commands`) плюс двусторонний обмен для UI-диалогов |
| **SDK** | `createAgentSession(...)` | Прямое программное встраивание в Node/TypeScript с полным набором пользовательских инструментов, хранилищ и подписок на события |

---

## Попробуйте сломать

1. **Доверие к предку против явного недоверия**: в `LAB 5.6` доверьтесь `/workspace` и явно установите для `/workspace/untrusted-repo` значение `"Do not trust"`. Проверьте, какое правило побеждает и почему.
2. **Исключение в `tool_call` против `context`**: в `LAB 5.9` бросьте исключение внутри hook-а `tool_call` и сравните с исключением внутри наблюдающего hook-а. Почему `tool_call` обязан работать по принципу fail-closed?
3. **TypeBox `Type.Refine` в старом extension**: раз `pi-ai-extension-view.ts` реэкспортирует билдеры TypeBox, а валидирует через `pi-schema`, что произойдёт, если старый extension полагается на пользовательский предикат `Type.Refine()`? (Смотрите [Ch 08](/ru/pi-agent/ch08/v111-pi-schema-gondolin).)

**Далее**: [Ch 06 · MCP `2026-07-28`, Codemode `api()` и `pi-tui` →](/ru/pi-agent/ch06/mcp-codemode-tui)

> **Источники**: `packages/coding-agent/schemas/*.schema.json`, `packages/coding-agent/src/core/project-trust.ts`, `packages/coding-agent/src/core/extensions/{types,virtual-modules,pi-ai-extension-view}.ts`, `packages/coding-agent/src/modes/rpc/rpc-types.ts`.
