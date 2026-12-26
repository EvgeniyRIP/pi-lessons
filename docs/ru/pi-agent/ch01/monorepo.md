---
title: "Ch 01 · Архитектура и монорепозиторий из 12 пакетов v1.11"
---

<div class="section-kicker">PI AGENT · CH 01 · ARCHITECTURE</div>

# Ch 01: Архитектура и монорепозиторий из 12 пакетов (`v1.11.0`)

## Проблема: почему бы не держать всё в одном пакете?

Если продолжать прикручивать к нашему 60-строчному Mini-Pi новые возможности — адаптеры provider-ов, вход через OAuth, отрисовку diff в терминале, MCP-серверы, sandbox на QuickJS, устойчивое к сбоям хранилище и многопроцессные живые рабочие пространства — внутри одного пакета `coding-agent`, сразу ломаются три вещи:

1. **Привязка к runtime**: Cloudflare Worker или вкладка браузера не могут импортировать Node `fs` или драйверы escape-последовательностей терминала только ради того, чтобы провалидировать схему инструмента или стримить token-ы Claude.
2. **Циклические зависимости**: если расширения, durable-воркфлоу и CLI импортируют глобальные объекты друг друга, изменение сигнатуры одного инструмента ломает всех потребителей.
3. **Протекающие абстракции**: в Pi `v1.0.4` экспериментальный клиент-серверный стек (`pi-server`, `pi-client`, `pi-protocol` и ~9,9K LOC в `packages/coding-agent/src/experimental/`) был переплетён с coding agent.

В **`v1.11.0` (`a6f957f279`)** Pi решил эту проблему: удалил устаревший экспериментальный стек (`v1.2.0`), добавил `@earendil-works/pi-schema` без eval (`v1.5.0`) и организовал весь репозиторий в **12 чисто разделённых по слоям библиотечных пакетов** общим объёмом **265 427 строк исходного кода** (246 947 TypeScript + 18 480 Rust в `pi-env`), плюс отдельный каталог верхнего уровня **`apps/`** (`apps/roam`, `apps/roam-mac`, `apps/roam-windows` и выводимый из эксплуатации прототип `apps/p2`).

---

## Монорепозиторий из 12 пакетов (`v1.11.0`)

| Каталог пакета | npm-пакет (`v1.11.0`) | LOC исходников | Слой | Ответственность |
| --- | --- | --- | --- | --- |
| `packages/schema` | `@earendil-works/pi-schema` | 4,307 | L0 · Фундамент | Компилятор JSON Schema Draft 2020-12 / 7 в замыкания без зависимостей и без eval (8,5 KB gzip) |
| `packages/telemetry` | `@earendil-works/pi-telemetry` | 1,473 | L0 · Фундамент | Распространение контекста, связи span-ов, метрики, `TelemetryStore`, `renderTrace()` |
| `packages/ai` | `@earendil-works/pi-ai` | 28,609 | L1 · Wire-уровень моделей | 11 chat API, 3 image API, 5 classifier API, 44 provider-а, 10 OAuth-потоков, streaming за `O(n)` |
| `packages/tui` | `@earendil-works/pi-tui` | 18,805 | L1 · Терминальный UI | Diff-рендерер (`readonly string[]`), адаптивный темп `[16ms, 100ms]`, инкрементальный `Editor`, OSC 7501/7577 |
| `packages/agent` | `@earendil-works/pi-agent-core` | 2,328 | L2 · Ядро цикла | Минимальный `runLoop`, очереди Steering/Follow-up, параллельные батчи инструментов, класс `Agent` |
| `packages/mcp` | `@earendil-works/pi-mcp` | 5,430 | L2 · Протоколы | Stateless MCP `2026-07-28` (`server/discover`), `PipeTransport`, двухчастный `/oauth` |
| `packages/codemode` | `@earendil-works/pi-codemode` | 3,965 | L2 · Sandbox | Запуск скриптов на QuickJS, discovery через `api()`, детерминированный `sandbox.start()`, `/portable`, `/cloudflare` |
| `packages/env` | `@earendil-works/pi-env` | 3,591 TS + 18,480 Rust | L2 · Исполнение | Кроссплатформенный daemon исполнения, бинарный фрейминг v1, удерживаемые PTY через `pi-env hold`, relay Radius на `X25519MLKEM768` |
| `packages/chord` | `@earendil-works/chord` | 85,749 | L3 · Живой runtime | Межпроцессные живые объекты, хранилище дельт на SQLite, Wire v5 `K=2`, 4-фазная горячая перезагрузка |
| `packages/durable` | `@earendil-works/pi-durable` | 35,426 | L3 · Durable-движок | Атомарный commit gate, задачи с 6 состояниями (`sleeping` + signals), групповые/отложенные commit-ы, 5 backend-ов хранения |
| `packages/coding-agent` | `@earendil-works/pi-coding-agent` | 74,394 | L4 · CLI harness | `AgentSession`, prompt из 10 секций, 8 инструментов, JSONL-дерево, compaction, расширения с 35 методами, 5 режимов |
| `packages/evals` | `@earendil-works/pi-evals` | 1,348 | L4 · Верификация | Запуск бенчмарков в Docker: 3 eval-а хоста + 6 eval-ов документации |

### Каталог верхнего уровня `apps/`

| Каталог приложения | Роль в `v1.11.0` |
| --- | --- |
| `apps/roam` | `@earendil-works/pi-roam@1.11.0` — персональная агентная ОС («One Pi per Person»), построенная напрямую на `chord`, `pi-durable`, `pi-ai`, `pi-env`, `pi-codemode`, `pi-mcp` и `pi-schema` (никакой зависимости от `pi-coding-agent`). См. [Книга 03 · Pi Roam](/ru/pi-roam/). |
| `apps/roam-mac` / `apps/roam-windows` | Нативные десктопные оболочки для Pi Roam. |
| `apps/p2` | Выводимый из эксплуатации переходный прототип, вытесненный `apps/roam`. |

### Ключевые числа, сверенные с `v1.11.0` (`a6f957f279`)

| Измерение | Точное количество | Где определено |
| --- | --- | --- |
| Wire API для чата / генерации | **11** | `KnownApi` в `packages/ai/src/types.ts` |
| Wire API для генерации изображений | **3** | `KnownImageApi` (`openrouter-chat-images`, `openrouter-images`, `pi-image`) |
| API классификаторов / решений | **5** | `KnownClassifierApi` (`typesafe-system-one`, `cloudflare-workers-ai-system-one`, `llama-cpp-classify`, `openai-decisions`, `pi-decision`) |
| Встроенные provider-ы моделей | **44** | `KnownProvider` в `packages/ai/src/types.ts` |
| Встроенные OAuth-потоки | **10** | `packages/ai/src/providers/*.ts` (вкл. DPoP для `google-ai-ultra`) |
| Встроенные инструменты coding agent | **8** | `read`, `bash`, `powershell`, `edit`, `write`, `grep`, `find`, `ls` |
| Методы `ExtensionAPI` | **35** | `packages/coding-agent/src/core/extensions/types.ts` |
| RPC-команды | **33** | `packages/coding-agent/src/modes/rpc/rpc-types.ts` |

---

## 4-слойный граф зависимостей

Обратите внимание, насколько чист этот DAG: стрелки направлены строго вниз, а **Pi Agent** (`coding-agent`) и **Pi Durable / Pi Roam** используют один и тот же фундамент L0–L2, не таща за собой допущения о runtime друг друга:

```text
Layer 4 (Applications & Harnesses)
  ├── packages/coding-agent (CLI / TUI / RPC / SDK) ───▶ packages/evals
  └── apps/roam (Pi Roam OS) ──────────────────────────▶ (NO dep on coding-agent!)

Layer 3 (State & Live Object Runtimes)
  ├── packages/durable (atomic commits, sleeping/signals, 5 storage backends)
  └── packages/chord   (live objects, Wire v5, 4-phase hot reload, SQLite store)

Layer 2 (Agent Loop, Protocols & Execution)
  ├── packages/agent    (2.3K LOC minimal runLoop + Steering/Follow-up)
  ├── packages/mcp      (stateless 2026-07-28, PipeTransport, /oauth)
  ├── packages/codemode (QuickJS sandbox, api() discovery)
  └── packages/env      (Rust binary daemon, kept PTYs, Radius relay)

Layer 1 & 0 (Wire, Terminal & Zero-Dep Primitives)
  ├── packages/ai       (11 chat / 3 image / 5 classifier APIs, 44 providers)
  ├── packages/tui      (cached diff renderer, incremental Editor, OSC 7501/7577)
  ├── packages/schema   (eval-free closure compiler, 0 runtime deps)
  └── packages/telemetry (spans, metrics, TelemetryStore, renderTrace)
```

> **Ключевой инвариант**
> `packages/agent` намеренно заморожен на объёме ~2 328 строк. Он ничего не знает о файлах, JSONL-сессиях, compaction, терминалах или расширениях. Все возможности coding agent живут в `AgentSession` (`packages/coding-agent`), который подключается к `runLoop` строго через 6 callback hook-ов.

---

## Жизненный цикл одного prompt: от `prompt()` до `agent_settled`

Проследим `"Add tests to src/utils.ts and deploy"` через 4 слоя внутри `pi-coding-agent`:

1. **Предварительные проверки (`AgentSession.prompt()`)**: prompt проходит 10 preflight-проверок — проверяется состояние занятости + `streamingBehavior`, запускаются hook-и расширений `input` (которые могут преобразовать ввод или обработать slash-команды), раскрываются ссылки `@file` и шаблоны prompt, проверяются модель и учётные данные, вызывается `before_agent_start`.
2. **Патчинг system prompt**: `buildSystemPromptSections()` строит упорядоченную карту из 10 секций; `diffSystemPromptSections()` добавляет патч-`SystemMessage` только для реально изменившихся секций, сохраняя более ранние байты префикса «тёплыми» в кэше.
3. **Цикл и конвейер контекста (`packages/agent`)**: `runLoop` вызывает `prepareRequest`, `transformContext` (hook-и расширений `context` / `context_with_system`), `convertToLlm` и передаёт массив в `streamFn`.
4. **Wire-уровень и streaming за `O(n)` (`packages/ai`)**: `transformMessages()` вычищает состояние, специфичное для других provider-ов, `retryProviderRequest()` обрабатывает временные 429/5xx и throttling Bedrock, а `StreamingJsonParser` выдаёт инкрементальные `AssistantMessageEvent` с общими ссылками `partial`.
5. **Параллельный батч инструментов**: когда модель выдаёт `toolCall`, `runLoop` валидирует схемы через замыкания `pi-schema`, последовательно запускает hook-и `beforeToolCall`, выполняет инструменты конкурентно (параллельный режим по умолчанию), запускает `afterToolCall` и переупорядочивает `toolResult` обратно в точный исходный порядок.
6. **Восстановление и завершение**: если модель переполнилась или получила ошибку, допускающую retry, `AgentSession` вызывает `agent_end` с `willRetry: true`, запускает автоматическую compaction или retry с экспоненциальной задержкой и снова входит в `agentLoopContinue`. Только когда *не* осталось ни retry, ни steering, ни follow-up, `AgentSession` выдаёт единственное терминальное событие **`agent_settled { aborted }`**.

> **Подводный камень**
> Никогда не считайте `agent_end` сигналом «агент закончил». Во время восстановления через auto-retry или auto-compaction `agent_end` срабатывает с `willRetry: true` *до* начала следующей попытки. Остановка спиннеров в UI, RPC-автоматизация и сигналы OSC 7501 `done` должны ждать **`agent_settled`**.

---

## Попробуйте сломать

1. **Проверка границ зависимостей**: почему `apps/roam` зависит от `packages/durable`, `packages/ai`, `packages/mcp`, `packages/codemode` и `packages/env`, но не имеет **никакой** зависимости от `packages/coding-agent`? Разберитесь, какие возможности относятся к локальному терминальному harness, а какие — к многосессионной персональной ОС.
2. **Где находится `pi-schema`?**: посмотрите на слой 0. Если `packages/ai` валидирует аргументы инструментов с помощью `pi-schema`, что происходит со старым сторонним расширением `coding-agent`, которое всё ещё пишет `import { Type } from "@earendil-works/pi-ai"`? (Забегая вперёд: `pi-ai-extension-view.ts` в [Ch 05](/ru/pi-agent/ch05/config-trust-extensions) и [Ch 08](/ru/pi-agent/ch08/v111-pi-schema-gondolin).)
3. **Проследите границу retry**: если provider возвращает HTTP 529 на ходе 3, какой слой повторяет попытку *внутри* одного запроса (`retryProviderRequest` в `pi-ai`), а какой — *между* ходами (auto-retry в `AgentSession`)? См. [Ch 02.2](/ru/pi-agent/ch02/auth-cost-retries) и [Ch 03](/ru/pi-agent/ch03/agent-loop).

**Далее**: [Ch 02.1 · Provider-ы, streaming за `O(n)` и handoff между provider-ами →](/ru/pi-agent/ch02/streaming-and-wire-apis)

> **Источники**: `packages/*/package.json`, `packages/ai/src/types.ts`, `packages/agent/src/agent-loop.ts`, `packages/coding-agent/src/core/agent-session.ts`, `packages/coding-agent/src/core/extensions/types.ts`.
