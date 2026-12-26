---
title: "Ch 02.1 · Provider-ы, streaming за O(n) и handoff между provider-ами"
---

<div class="section-kicker">PI AGENT · CH 02.1 · PI-AI WIRE LAYER</div>

# Ch 02.1: Provider-ы, streaming за `O(n)` и handoff между provider-ами

## Смотрим, как ломается: три бага wire-уровня, убивающие coding agent-ов

Возьмите Mini-Pi из [Урока 0](/ru/pi-agent/zero-to-hero) и запустите его на реальных репозиториях с несколькими provider-ами. В течение часа вы наткнётесь на три неприятных бага:

1. **Обрыв `O(n²)` на partial-JSON**: модель вызывает `write` с файлом в 150 KB. Каждый 100-байтовый SSE-фрагмент `toolcall_delta` запускает `JSON.parse()` всей строки с нулевого байта, чтобы отрисовать аргументы вживую. Разбор 1 500 чанков строки средней длиной 75 KB сжигает более 110 MB работы парсера и на секунды загружает ядро CPU на 100%.
2. **Загрязнение `thinking` от другой модели**: ход 1 выполнялся на Claude Opus (выдававшем подписанные блоки `thinking`). На ходе 2 вы переключаетесь на GPT-5 или Gemini. Если переслать `thinkingSignature` от Claude, новый provider его отвергнет; если же понизить текст thinking до обычной прозы ассистента (как раньше делал Pi `v1.0.4`), новая модель воспримет внутренние черновые рассуждения как часть видимого пользователю ответа!
3. **Осиротевшие `toolCall` и слишком длинные ID**: OpenAI Responses выдаёт 450-символьные ID tool call, содержащие `|`. Anthropic требует `^[a-zA-Z0-9_-]+$` (максимум 64 символа). Хуже того, если батч инструментов был прерван или посреди диалога между `toolCall` и `toolResult` оказался `SystemMessage`, строгие provider-ы отвергают весь запрос целиком.

`@earendil-works/pi-ai` (`28,609` LOC) решает все три проблемы за единым нормализованным streaming-протоколом.

---

## 11 Chat Wire API (плюс 3 Image API и 5 Classifier API)

Pi разделяет **Wire API** (как байты передаются по HTTP/WebSocket) и **Provider** (базовый URL, аутентификация, каталог моделей, особенности совместимости). Сорок четыре встроенных provider-а (`KnownProvider`) мультиплексируются всего на **11 chat wire API** (`KnownApi` в `packages/ai/src/types.ts`):

| Wire API (`KnownApi`) | Транспорт и заметные возможности `v1.11.0` |
| --- | --- |
| `anthropic-messages` | Общий SSE-парсер; **Anthropic Message Threads** (бета `message-threads-2026-08-12`) включаются автоматически, когда задан `sessionId`, — отправляются только инкрементальные сообщения, а ресурсы thread освобождаются через `@earendil-works/pi-ai/session-resources` |
| `openai-responses` | Stateful/stateless Responses API; replay зашифрованного reasoning; обновления reasoning-effort в GPT-6 через `configuration_update` без поломки кэша prompt |
| `openai-codex-responses` | SSE + постоянный WebSocket (`Transport: "sse" \| "websocket" \| "websocket-cached" \| "auto"`) с максимальным временем жизни сокета сессии **`SESSION_WEBSOCKET_MAX_AGE_MS = 45 * 60 * 1000` (45 мин)** |
| `azure-openai-responses` | Маршрутизация по deployment-ам Azure поверх wire-формата Responses |
| `openai-completions` | Самый широкий слой совместимости (флаги `OpenAICompletionsCompat` для DeepSeek, Groq, xAI, OpenRouter, vLLM, Ollama, Qwen, Xiaomi и др.) |
| `google-generative-ai` | Gemini Developer API (replay `thoughtSignature` на той же модели) |
| `google-vertex` | Vertex AI (API key или ADC через `GOOGLE_APPLICATION_CREDENTIALS` / путь `gcloud` по умолчанию) |
| `google-interactions` | **Новое (`v1.9.0`–`v1.11.0`)** — Google Interactions API; работает в паре с `google-ai-ultra` (явный opt-in импорт `@earendil-works/pi-ai/providers/google-ai-ultra` с OAuth DPoP-доказательствами) |
| `bedrock-converse-stream` | Бинарный event stream AWS Bedrock; форматирует `ThrottlingException` как `"Throttling error: ..."` — **теперь допускает retry** через `^throttling error:` (`packages/ai/src/utils/retry.ts`) и исключён из распознавания переполнения |
| `mistral-conversations` | Общий SSE-парсер для Mistral Conversations |
| `pi-messages` | Wire-протокол шлюза Radius / Pi с нативной серверной атрибуцией стоимости |

Помимо чата, `v1.11.0` стандартизирует **3 Image API** (`openrouter-chat-images`, `openrouter-images`, `pi-image`) и **5 Classifier/Decision API** (`typesafe-system-one`, `cloudflare-workers-ai-system-one`, `llama-cpp-classify`, `openai-decisions`, `pi-decision`), а также **`CHARS_PER_TOKEN = 3.5`** (`packages/ai/src/utils/estimate.ts`) — общий быстрый оценщик token-ов, используемый до того, как придут точные данные об использовании от provider-а.

---

## Инкрементальный streaming за `O(n)` и общие ссылки `partial`

В `v1.5.0`–`v1.6.1` `pi-ai` заменил повторный JSON-парсинг всего буфера на **`StreamingJsonParser`** и **`ToolCallArgumentsStream`**, а также свёл Anthropic, OpenAI Codex, Mistral и `pi-messages` на единый SSE-парсер:

- Каждый пришедший чанк продвигает инкрементальный конечный автомат, так что суммарное время по всему stream **строго `O(n)`**; незавершённые строки/объекты достраиваются на месте без повторного сканирования ранее полученных байтов.
- Каждое `AssistantMessageEvent` (`start`, `text_start/delta/end`, `thinking_start/delta/end`, `toolcall_start/delta/end`, `done`, `error`) несёт `partial: AssistantMessage` — **одну и ту же мутируемую ссылку** на протяжении всего stream. Потребители, сохраняющие снимки более ранних кадров, должны клонировать `partial`, а не удерживать указатель!
- **Асинхронная аутентификация и `onResponse` при retry**: аутентификация разрешается асинхронно внутри настройки stream (что позволяет обновлять OAuth-токены и подписывать DPoP, не блокируя создание `stream()`), и **hook-и `onResponse` теперь срабатывают и на повторных попытках**, так что телеметрия и инспекторы заголовков видят каждый реальный HTTP-ответ, а не только последний.

### Интерактивная лаборатория: грамматика событий streaming, асинхронная аутентификация и общий `partial` (`LAB 2.3`)

Пройдите по шагам единую грамматику событий, понаблюдайте за асинхронным разрешением аутентификации и проверьте, как мутация общего объекта `partial` влияет на наивных подписчиков и на подписчиков, делающих клон:

<LiveLab id="2.3" />

---

## Handoff между provider-ами: двухпроходный `transformMessages()`

Всякий раз, когда сессия переключает модель или provider посреди диалога — или выполняет replay после прерванного батча инструментов, — каждый адаптер provider-а запускает **`transformMessages(messages, model, normalizeToolCallId)`** (`packages/ai/src/api/transform-messages.ts`).

### Проход 1: нормализация содержимого и отбрасывание чужого thinking (`v1.3+`)

Сначала `downgradeUnsupportedImages()` заменяет блоки изображений явными текстовыми заглушками (`(image omitted: model does not support images)` / `(tool image omitted: model does not support images)`), когда в `model.input` нет `"image"`. (Для Anthropic и Claude на Bedrock `splitErrorToolResultImages()` дополнительно выносит изображения из tool result с `isError: true` в отдельный следующий блок с подписью, чтобы API их не отверг.)

Затем проход 1 проверяет `isSameModel = (msg.provider === model.provider && msg.api === model.api && msg.model === model.id)`:

| Блок содержимого | Та же модель (`isSameModel === true`) | Другая модель (`isSameModel === false`) |
| --- | --- | --- |
| `thinking` | Сохраняется, если `redacted \|\| thinkingSignature` (даже при пустом тексте — для зашифрованного reasoning OpenAI), или если текст непустой | **Отбрасывается (`return []`) начиная с `v1.3.0`** — чужие подписи недействительны, а понижение черновых мыслей до видимого текста вводит целевую модель в заблуждение |
| `text` | Сохраняется дословно (вместе с provider-специфичными полями подписи) | Урезается до чистого `{ type: "text", text }` |
| `toolCall` | Сохраняется дословно (вместе с `thoughtSignature`) | Удаляет `thoughtSignature`; запускает `normalizeToolCallId` и записывает `originalId → normalizedId` в `toolCallIdMap`, чтобы последующие `toolResult` корректно переназначались |

### Проход 2: починка сирот, вырезание ошибок и удержание system-сообщений

Проход 2 последовательно обходит преобразованный массив:
1. **Ошибочные / прерванные ходы ассистента пропускаются**: любое сообщение ассистента с `stopReason === "error" || stopReason === "aborted"` отбрасывается, чтобы частичные рассуждения или сломанные tool call никогда не отравляли следующий запрос к provider-у.
2. **`system`-сообщения посреди батча удерживаются, а не считаются сиротами**: если `SystemMessage` (например, патч секции) оказывается между `toolCall` ассистента и его `toolResult`, проход 2 буферизует его в `heldSystemMessages` и выдаёт *после* результатов инструментов — это предотвращает ложный синтез сирот.
3. **Осиротевшие `toolCall` получают синтетические результаты-ошибки**: если приходит очередное сообщение `assistant` или `user` (или история заканчивается), а в `pendingToolCalls` всё ещё не хватает соответствующих `toolResult`, проход 2 вставляет `{ role: "toolResult", isError: true, content: [{ type: "text", text: "No result provided" }] }`.

> **Ключевой инвариант**
> В `v1.3.0+` блоки `thinking` от другой модели **всегда отбрасываются** и никогда не превращаются в обычный текст. При этом блоки `thinking` той же модели с `redacted: true` или `thinkingSignature` сохраняются *даже при пустом тексте `thinking`*, чтобы зашифрованный reasoning OpenAI и redacted thinking Anthropic безопасно проходили полный цикл туда и обратно.

### Интерактивная лаборатория: двухпроходный `transformMessages()` между provider-ами (`LAB 2.5`)

Переключайте целевые модели посреди диалога, вставляйте прерванный ход ассистента или осиротевший `toolCall` и сравнивайте проход 1 и проход 2 бок о бок:

<LiveLab id="2.5" />

---

## Попробуйте сломать

1. **Баг общего `partial`**: во время stream складывайте `ev.partial` напрямую в массив через `historyLog.push(ev.partial)`, а после завершения stream посмотрите на `historyLog[0]`. Почему `historyLog[0]` показывает *завершённый* ответ, а не первый token?
2. **Тот же provider, другая модель**: предположим, ход 1 выполнялся на `anthropic/claude-opus-4-6`, а ход 2 переключается на `anthropic/claude-sonnet-4-5` (тот же provider и wire API, другой `model.id`). Чему будет равно `isSameModel` — `true` или `false`, — и что произойдёт с блоками `thinking` хода 1?
3. **Утечка Anthropic Thread**: если создать 50 короткоживущих сессий с уникальными `sessionId` и никогда не освобождать ресурсы сессий, что будет накапливаться в `@earendil-works/pi-ai/session-resources` (и что ограничивает WebSocket-ы Codex 45 минутами)?

**Далее**: [Ch 02.2 · Auth, многоуровневая стоимость, retry и каталог →](/ru/pi-agent/ch02/auth-cost-retries)

> **Источники**: `packages/ai/src/types.ts`, `packages/ai/src/api/transform-messages.ts`, `packages/ai/src/api/anthropic-messages.ts`, `packages/ai/src/api/openai-codex-responses.ts`, `packages/ai/src/utils/estimate.ts`, `packages/ai/src/utils/retry.ts`.
