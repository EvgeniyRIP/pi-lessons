---
title: "Ch 02.2 · Auth, многоуровневая стоимость, retry и каталог"
---

<div class="section-kicker">PI AGENT · CH 02.2 · AUTH, COST & RETRIES</div>

# Ch 02.2: Auth, многоуровневая стоимость, retry и каталог

## Смотрим, как ломается: когда rate limit запускает compaction

Предположим, ваш агент работает на Amazon Bedrock и упирается в кратковременный burst-лимит. Bedrock отвечает:

```text
ThrottlingException: Too many tokens, please wait before trying again.
```

Посмотрите, что происходит в наивном агенте:
1. Его регулярное выражение для переполнения проверяет `/too many tokens/i` — **и оно совпадает!**
2. Вместо того чтобы подождать 2 секунды и повторить запрос, агент решает, что контекстное окно заполнено, и запускает дорогую **auto-compaction** с потерями, выбрасывая половину истории диалога из-за обычного throttle с кодом 429!
3. Хуже того, если пользователь пересекает ценовой обрыв модели для длинного контекста на 200K token-ов (где ставки за input и output вырастают в 2 раза для *всего* запроса), плоский оценщик `tokens * rate` молча занижает реальные расходы вдвое.

Pi `v1.11.0` устраняет эти сбои строгой сортировкой ошибок (`NON_OVERFLOW_PATTERNS` перед `OVERFLOW_PATTERNS`), единым `retryProviderRequest()`, многоуровневым `calculateCost()` и явной цепочкой разрешения учётных данных из 41 ключа окружения + 10 OAuth-потоков.

---

## Разрешение учётных данных: 41 переменная окружения с API key + 10 OAuth-потоков

`@earendil-works/pi-ai` разрешает учётные данные, не привязываясь к глобальным объектам Node при загрузке модуля (сборки для браузера/Vite остаются чистыми благодаря защищённым динамическим импортам в `packages/ai/src/env-api-keys.ts`).

### 1. Поиск API key в окружении (`findEnvKeys` / `getEnvApiKey`)
`packages/ai/src/env-api-keys.ts` сопоставляет встроенные provider-ы с **41 переменной окружения для API key** (включая fallback-и по тарифным планам вроде `QWEN_TOKEN_PLAN_TEAM_API_KEY` → `QWEN_TOKEN_PLAN_API_KEY`, `XIAOMI_TOKEN_PLAN_{CN,AMS,SGP}_API_KEY`, `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_OAUTH_TOKEN` / `ANTHROPIC_API_KEY`, а также автоматическое обнаружение окружающих учётных данных для Vertex ADC и профилей AWS/IAM/bearer-токенов Bedrock).

> **Подводный камень**
> `ANTHROPIC_AUTH_TOKEN` участвует в поиске по окружению (`findEnvKeys("anthropic")`), **но `getEnvApiKey("anthropic")` намеренно его пропускает**, потому что Anthropic требует передавать `ANTHROPIC_AUTH_TOKEN` в `Authorization: Bearer`, а не в `x-api-key`.

### 2. Десять встроенных OAuth-потоков (включая DPoP для `google-ai-ultra`)
Каждый OAuth-provider загружается лениво через `lazyOAuth()` в `packages/ai/src/providers/*.ts`:

| # | Provider | Режим OAuth / особые замечания (`v1.11.0`) |
| --- | --- | --- |
| 1 | `anthropic` | OAuth-вход + поток с refresh token |
| 2 | `openai` | OAuth для аккаунта OpenAI |
| 3 | `openai-codex` | OAuth для подписки ChatGPT / Codex |
| 4 | `github-copilot` | OAuth для подписки через device code (`isSubscription: true`) |
| 5 | `google-ai-ultra` | **Новое (`v1.9.0`–`v1.11.0`)** — OAuth с криптографической привязкой ключа **DPoP (Demonstrating Proof-of-Possession)**; opt-in через `@earendil-works/pi-ai/providers/google-ai-ultra` |
| 6 | `openrouter` | Обмен ключом через PKCE OAuth |
| 7 | `radius` | OAuth шлюза Radius (`loadRadiusOAuth`) |
| 8 | `xai` | OAuth-поток xAI |
| 9 | `kimi-coding` | OAuth-поток Kimi For Coding |
| 10 | `meta` | OAuth-поток Meta |

---

## Многоуровневый учёт стоимости: `calculateCost()`, `imageOutput` и `totalFromProvider`

`calculateCost(model, usage)` (`packages/ai/src/models.ts`) вычисляет стоимость хода в USD по пяти корзинам token-ов:

<<< @/snippets/pi-agent/calculate-cost.ts

Для точного биллинга огромное значение имеют две детали `v1.11.0`:
1. **Ценовые уровни для длинного контекста (`ModelCostTier`)**: когда `totalInput = usage.input + usage.cacheRead + usage.cacheWrite` пересекает порог уровня модели (например, `> 200,000` token-ов), `calculateCost` переключается на ставки этого уровня вместо базовых.
2. **Биллинг, сообщаемый provider-ом (`totalFromProvider: true`)**: шлюзы вроде OpenRouter и `pi-messages` возвращают точную выставленную к оплате сумму в долларах (включая динамические скидки маршрутизации или надбавки за image-token-ы через `Usage.imageOutput`). Если она присутствует, Pi устанавливает `usage.cost.totalFromProvider = true` и сохраняет точный `total` от шлюза, вместо того чтобы перезаписать его оценками по каталогу.

---

## Retry и распознавание переполнения контекста по 28 паттернам

### 1. Retry на уровне запроса (`retryProviderRequest`)
`packages/ai/src/utils/provider-retry.ts` и `packages/ai/src/utils/retry.ts` оборачивают каждый вызов provider-а:
- Учитывают HTTP-заголовки `Retry-After` / `retry-after-ms` и экспоненциальную задержку с jitter.
- Повторяют запросы при временных HTTP-статусах (`408`, `429`, `500`, `502`, `503`, `504`, `529`), обрывах сети, а в `v1.11.0` явно сопоставляют **`^throttling error:`** (`packages/ai/src/utils/retry.ts:57`), чтобы человекочитаемый `ThrottlingException` от AWS Bedrock (`"Throttling error: ..."`) корректно уходил в retry, а не прерывал ход.
- Вызывают `onResponse` на *каждой* попытке (включая повторные), чтобы hook-и наблюдаемости видели настоящий водопад retry.

### 2. Распознавание переполнения контекста в трёх случаях (`isContextOverflow`)
`packages/ai/src/utils/overflow.ts` определяет, должна ли ошибка ассистента запускать **auto-compaction**, а не обычную ошибку или retry:

1. **СНАЧАЛА — фильтр исключений (`NON_OVERFLOW_PATTERNS`)**: сопоставляет `/^(Throttling error|Service unavailable):/i`, `/rate limit/i` и `/too many requests/i`. Любое совпадение **сразу возвращает `false`** — так `"Throttling error: Too many tokens..."` от Bedrock никогда не запустит compaction по ошибке!
2. **28 `OVERFLOW_PATTERNS` + 400/413 без тела от Cerebras**: охватывают лимиты окна token-ов и размера в байтах у Anthropic (`prompt is too long`, `request_too_large`), OpenAI (`exceeds the context window`), Bedrock (`input is too long for requested model`), Google, xAI, Groq, OpenRouter, Together, GitHub Copilot, llama.cpp, LM Studio, MiniMax, Kimi, DS4, Mistral, z.ai, Ollama, DashScope/Qwen, OpenCode Go (`decoded body exceeds N bytes`) и сырой HTTP `413`.
3. **Молчаливые переполнения и переполнения с остановкой по длине**:
   - **Молчаливое переполнение (в стиле z.ai)**: `stopReason === "stop"`, но `usage.input + usage.cacheRead > contextWindow`.
   - **Переполнение с остановкой по длине (в стиле Xiaomi MiMo)**: `stopReason === "length"`, `usage.output === 0` и `usage.input + usage.cacheRead >= contextWindow * 0.99`.
   - Плюс `isRecoverableLength(message, desiredMaxOutput)` для ограниченного цикла «compact и retry», когда ответ упирается в `length` раньше, чем исчерпан запланированный вызывающей стороной бюджет вывода.

---

## Каталог моделей (`packages/ai/catalog/`)

Статические метаданные provider-ов хранятся в **`packages/ai/catalog/`** и компилируются в типизированные модули `*.models.ts` для каждого provider-а (с меткой времени из `model-data-generated-at.ts`). Каждая запись объявляет `id`, `api`, `provider`, `contextWindow`, `maxTokens`, модальности `input` (`"text" | "image"`), `reasoning` / `thinkingLevels`, многоуровневую `cost`, поддержку `promptCache` и переопределения `compat` для provider-а — это сохраняет быстрый старт runtime без обращения к удалённым discovery-эндпоинтам при загрузке.

> **Ключевой инвариант**
> Сортировка ошибок всегда выполняется в строгом порядке: **фатальные Auth/4xx** против **throttle, не являющегося переполнением (`NON_OVERFLOW_PATTERNS` → retry)** против **переполнения (`OVERFLOW_PATTERNS` / молчаливое / length-0 → compact и retry)**. Если поменять местами шаги 2 и 3, история диалога будет уничтожаться на временных 429.

---

## Интерактивная лаборатория: сортировка ошибок и ценовой обрыв тарифов

Прокрутите ниже, чтобы поработать с **`PiOverflowCostLab`** (монтируется автоматически для этой главы): проверьте `"Throttling error: Too many tokens"` от Bedrock против `NON_OVERFLOW_PATTERNS`, вызовите переполнение length-0 в стиле Xiaomi MiMo и перетащите количество входных token-ов через ценовой обрыв на 200K!

## Попробуйте сломать

1. **Проверьте ловушку Bedrock**: в лаборатории ниже подайте `"Throttling error: Too many tokens, please wait"` и сравните, что происходит *с* `NON_OVERFLOW_PATTERNS` и *без* них.
2. **Проверка молчаливого переполнения**: передайте ответ с `stopReason: "stop"`, `input: 180_000`, `cacheRead: 30_000` и `contextWindow: 200_000`. Почему `isContextOverflow` проверяет `input + cacheRead`, а не только `input`?
3. **Биллинг изображений OpenRouter**: когда `usage.cost.totalFromProvider === true`, почему нижестоящие дашборды *никогда* не должны повторно прогонять над этим значением `calculateCost()`?

**Далее**: [Ch 03 · `runLoop`, очереди, параллельные инструменты и `agent_settled` →](/ru/pi-agent/ch03/agent-loop)

> **Источники**: `packages/ai/src/env-api-keys.ts`, `packages/ai/src/models.ts`, `packages/ai/src/utils/overflow.ts`, `packages/ai/src/utils/provider-retry.ts`, `packages/ai/src/utils/retry.ts`, `packages/ai/catalog/`.
