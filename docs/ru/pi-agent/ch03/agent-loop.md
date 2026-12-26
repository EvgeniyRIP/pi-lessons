---
title: "Ch 03 · runLoop, очереди, параллельные инструменты и agent_settled"
---

<div class="section-kicker">PI AGENT · CH 03 · AGENT LOOP & SESSION</div>

# Ch 03: `runLoop`, очереди, параллельные инструменты и `agent_settled`

## Смотрим, как ломается: три бага конкурентности и жизненного цикла в Mini-Pi

Доработаем Mini-Pi так, чтобы он выполнял несколько tool call одновременно (`Promise.all`), и подключим его к терминальному UI. На запросе `"Add tests to src/utils.ts and deploy"` сразу всплывают три коварных бага:

1. **`toolResult` не по порядку и «дыры» после прерывания**: модель вызывает `[read("a.ts"), bash("pnpm test"), read("b.ts")]`. `read("b.ts")` завершается за 2 мс, `read("a.ts")` — за 5 мс, а пользователь нажимает `Esc`, пока `bash` ещё выполняется. Если отдавать результаты по мере их готовности и забыть про `bash`, в `messages[]` окажутся перемешанные результаты и осиротевший `toolCall`.
2. **Неверная семантика очередей**: пользователь набирает `"Skip deploy"` *во время* `pnpm test` и одновременно ставит в очередь `"Now open a PR"` на время *после* завершения текущей задачи. При одной FIFO-очереди либо `"Open a PR"` прерывает тесты на полпути, либо `"Skip deploy"` ждёт до момента, *когда* `deploy` уже выполнился!
3. **Преждевременный сигнал «Готово»**: третий ход получает HTTP 429. Цикл отправляет `agent_end`, UI разблокирует поле ввода и звенит терминальным колокольчиком — а через 1,5 секунды auto-retry в `AgentSession` снова начинает streaming поверх нового prompt пользователя.

`packages/agent/src/agent-loop.ts` (всего 2 328 строк кода в `pi-agent-core`) и `packages/coding-agent/src/core/agent-session.ts` устраняют все три проблемы с хирургической точностью.

---

## 1. Вложенный `runLoop` и очереди Steering и Follow-up

`runLoop()` (`packages/agent/src/agent-loop.ts:154`) — это **двухуровневый вложенный цикл**, управляемый двумя разными пользовательскими очередями:

<<< @/snippets/pi-agent/run-loop-nested.ts

| Очередь | Где опрашивается | Режим доставки (`all` или `one-at-a-time`) | Назначение |
| --- | --- | --- | --- |
| **Steering** (`getSteeringMessages`) | В начале цикла, после `prepareNextTurn` и после каждого раунда инструментов (внутренний цикл) | Настраивается (`setSteeringMode`) | Немедленно перенаправить выполняющийся run (`"Skip deploy, only lint"`) |
| **Follow-up** (`getFollowUpMessages`) | Только когда во внутреннем цикле нет ни ожидающих инструментов, ни steering-сообщений (внешний цикл) | Настраивается (`setFollowUpMode`) | Поставить следующую задачу в очередь, не сбивая текущую (`"Then draft changelog"`) |

### Интерактивная лаборатория: симулятор вложенного `runLoop` с двумя очередями (`LAB 3.1`)

Добавляйте сообщения Steering и Follow-up посреди хода, переключайте доставку `one-at-a-time` и `all` и наблюдайте точные переходы между ходами:

<LiveLab id="3.1" />

---

## 2. Параллельные пакеты инструментов: preflight → конкурентный запуск → восстановление исходного порядка

Когда ход ассистента содержит `N` tool call, `runLoop` прогоняет строгий **трёхфазный конвейер** (по умолчанию `toolExecution: "parallel"`, можно переключить на `"sequential"`):

1. **Последовательный preflight (в исходном порядке)**:
   - Найти инструмент. Если его нет, вызвать **`config.missingToolError?.(toolCall)`** (`v1.11.0`) — это позволяет extension вроде Codemode вернуть адресную подсказку (`directCallError`), направляющую модель вызвать `await tools.X(...)` вместо общего `"Tool X not found"`.
   - Выполнить специфичный для инструмента `prepareArguments` и провалидировать параметры с помощью `pi-schema` (`validateToolArguments`).
   - Последовательно выполнить hook-и `beforeToolCall`; любой `{ block: true, reason }` превращает этот слот в результат-ошибку ещё до начала выполнения.
2. **Конкурентное выполнение (`Promise.all`)**:
   - Каждый подготовленный и незаблокированный инструмент выполняется конкурентно с общим `AbortSignal`, транслируя живые события `tool_execution_update` и записывая **`ToolResultMessage.durationMs`** (по аналогии с `AssistantMessage.durationMs`).
   - **Безопасное прерывание посреди пакета (`v1.6+`)**: если `signal` срабатывает посреди пакета, для каждого прерванного или ещё не выполненного слота синтезируется **`createErrorToolResult("Operation aborted")`** (`agent-loop.ts:626, 721, 750`). Каждому `toolCall` в сообщении ассистента гарантированно соответствует `toolResult` — ни одного осиротевшего ID!
3. **Финализация и восстановление исходного порядка**:
   - Даже если инструмент №3 завершился за 2 мс, а инструмент №1 работает 4 секунды, `runLoop` выполняет `afterToolCall` и отправляет/добавляет итоговые сообщения `toolResult` в **строгом исходном порядке `[call_0, call_1, call_2]`**, чтобы детерминированный replay и валидация на стороне provider всегда совпадали с последовательностью вызовов ассистента.

### Интерактивная лаборатория: водопад параллельного пакета инструментов (`LAB 3.2`)

Сравните параллельное и последовательное выполнение, вызовите блокировку в `beforeToolCall` и устройте прерывание посреди пакета, чтобы увидеть синтез `"Operation aborted"` и восстановление исходного порядка:

<LiveLab id="3.2" />

---

## 3. `AgentSession`: 6 hook-ов цикла и 10 preflight-шлюзов `prompt()`

`AgentSession` (`packages/coding-agent/src/core/agent-session.ts`) оборачивает `Agent`, не изменяя `packages/agent`, и встраивается через **6 hook-ов цикла**:

| Hook в `AgentLoopConfig` | Что `AgentSession` к нему подключает |
| --- | --- |
| `prepareNextTurn` | Запускает пороговую auto-compaction между ходами инструментов и проверяет смену модели/режима thinking |
| `prepareRequest` | Вычисляет `diffSystemPromptSections()` и добавляет патчи system prompt и объявлений инструментов |
| `transformContext` | Запускает hook-и extension `context` и `context_with_system` на проекции сообщений |
| `convertToLlm` | Фильтрует и преобразует `AgentMessage` (custom-сообщения, сводки веток, сводки compaction) в wire-формат `Message[]` |
| `beforeToolCall` / `afterToolCall` | Запускает hook-и extension `tool_call` (fail-closed) и `tool_result`, затем масштабирует возвращённые изображения |
| `missingToolError` | Делегирует вызов `directCallError(name, loadout)` активных инструментов (`v1.11.0`) |

Ещё до того как `AgentSession.prompt(text, options)` войдёт в `runLoop`, запрос проходит **10 упорядоченных preflight-шлюзов**:
1. Отклонить или перенаправить, если streaming уже идёт (`streamingBehavior`: `"steer"` | `"followUp"`; если параметр не указан — ошибка).
2. Развернуть интерактивные/CLI-шаблоны prompt и вложения `@file`.
3. Запустить hook-и extension `input` (могут вернуть `{ action: "handled" }` или `{ action: "transform", text, images }`).
4. Разобрать и выполнить встроенные или extension slash-команды, если применимо.
5. Дождаться завершения или аккуратно прервать активные состояния auto-retry / compaction.
6. Убедиться, что для сессии выбрана допустимая модель.
7. Проверить аутентификацию provider / доступность OAuth-токена.
8. Запустить hook-и extension `before_agent_start` (могут внедрить сообщения или заменить system prompt).
9. Сохранить начальные записи в `SessionManager` (дерево JSONL).
10. Вызвать `agent.prompt()` (или `agent.continue()`) и включить отслеживание завершения (settlement).

### Интерактивная лаборатория: зонд 10 preflight-шлюзов `prompt()` (`LAB 3.7`)

Переключайте состояние занятости, `streamingBehavior`, отсутствие API-ключей и перехват в hook-е `input`, чтобы увидеть, какой именно шлюз принимает, ставит в очередь, преобразует или отклоняет prompt:

<LiveLab id="3.7" />

---

## 4. `agent_end (willRetry)` и `agent_settled { aborted }`

Один пользовательский prompt может породить **несколько** запусков `runLoop` под капотом — например:
- Попытка 1 упирается в переполнение контекста → `runLoop` отправляет `agent_end` (`willRetry: true`), `AgentSession` выполняет compaction и вызывает `agentLoopContinue`.
- Попытка 2 получает HTTP 529 → `runLoop` отправляет `agent_end` (`willRetry: true`), `AgentSession` ждёт с backoff и повторяет запрос.
- Попытка 3 успешна → `runLoop` отправляет `agent_end` (`willRetry: false`), а `AgentSession` отправляет **`agent_settled { aborted: false }`**.

> **Ключевой инвариант**
> `agent_end` означает, что **завершился один вызов `runLoop`** (и может нести `willRetry: true`). **`agent_settled`** срабатывает **ровно один раз за завершённый жизненный цикл prompt** с полем `{ aborted: boolean }` — *после* того как завершены все retry, compaction, steering и follow-up.

### Интерактивная лаборатория: трассировка `agent_end (willRetry)` и `agent_settled` (`LAB 3.8`)

Сымитируйте переполнение с compaction или временную ошибку 529 с повтором и посмотрите, как `agent_end` срабатывает несколько раз, а `agent_settled` — строго один раз в самом конце:

<LiveLab id="3.8" />

---

## Попробуйте сломать

1. **Steering во время `prepareNextTurn`**: допустим, auto-compaction внутри `prepareNextTurn` занимает 3 секунды, и пользователь отправляет Steering-сообщение, пока идёт compaction. Вернитесь к фрагменту из `agent-loop.ts`: почему `runLoop` повторно опрашивает `getSteeringMessages()` сразу после `prepareNextTurn` *только* когда `pendingMessages.length === 0`?
2. **Гонка параллельного и последовательного выполнения**: два параллельных вызова `edit` нацелены на *один и тот же* файл `src/utils.ts`. Раз `runLoop` выполняет инструменты конкурентно через `Promise.all`, что мешает двум вызовам `edit` затереть записи на диск друг друга? (Подсказка: `file-mutation-queue.ts` в [Ch 04](/ru/pi-agent/ch04/coding-agent-core)!)
3. **Завершение после прерывания**: если пользователь нажмёт `Esc` во время 5-секундного backoff перед повтором, каким будет значение `aborted` в итоговом событии `agent_settled`?

**Далее**: [Ch 04 · System prompt из 10 секций, 8 встроенных инструментов, дерево JSONL и compaction →](/ru/pi-agent/ch04/coding-agent-core)

> **Источники**: `packages/agent/src/agent-loop.ts`, `packages/agent/src/types.ts`, `packages/coding-agent/src/core/agent-session.ts`.
