---
title: "Урок 0 · Собираем Mini-Pi в 60 строк с нуля"
---

<div class="section-kicker">PI AGENT · LESSON 0 · ZERO TO HERO</div>

# Урок 0: Собираем Mini-Pi в 60 строк с нуля

Любой крупный coding agent снаружи выглядит устрашающе: 12 пакетов, 44 provider-а моделей, 35 методов расширений, JSONL-деревья, sandbox-ы на QuickJS. Но если рассуждать от первых принципов, coding agent — это всего лишь **streaming-вызов LLM, обёрнутый в цикл `while`, который выполняет инструменты**, плюс ровно те защиты, которые вам приходится добавить, как только на него обрушиваются реальные пользователи и реальные сбои.

В этом уроке мы соберём **Mini-Pi** в 15 строк, посмотрим, как он ломается, расширим его до 60 строк, посмотрим, как *уже эта* версия ломается на трёх конкретных production-багах, и проследим один реальный prompt — **`"Add tests to src/utils.ts and deploy"`** — прямо до архитектуры Pi `v1.11.0`.

---

## Шаг 1: «Мозг без рук» в 15 строк

Начнём с самой маленькой программы, которая общается с любым из 44 provider-ов Pi через `@earendil-works/pi-ai`:

<<< @/snippets/pi-agent/stream-minimal.ts

### Смотрим, как ломается: `stopReason: "toolUse"`

Как только вы объявляете инструмент `read`, чтобы модель могла заглянуть в `src/utils.ts`, stream обрывается на полуслове:

```text
EVENT  toolcall_start  name="read"  id="toolu_01A"
EVENT  toolcall_delta  delta='{"path":"src/utils.ts"}'
EVENT  toolcall_end    arguments={ path: "src/utils.ts" }
EVENT  done            stopReason="toolUse"
```

Никто не прочитал `src/utils.ts`. Никто не отправил байты файла обратно модели. Наш 15-строчный скрипт завершился с неотвеченным `toolCall`, и человеку приходится вручную копировать содержимое файла во второй prompt.

---

## Шаг 2: Цикл инструментов Mini-Pi в 60 строк

Чтобы дать мозгу руки, добавим:
1. Реестр инструментов (`read`, `edit`, `bash`),
2. Внешний цикл `while (true)`, который выполняет каждый `toolCall` из ответа ассистента и дописывает соответствующие сообщения `toolResult`, и
3. Условие остановки, когда `toolCalls.length === 0`.

<<< @/snippets/pi-agent/mini-pi.ts

### Трассировка одного реального запуска: `"Add tests to src/utils.ts and deploy"`

| Ход | Что выдаёт ассистент | Что выполняет Mini-Pi | Что дописывается в `messages[]` |
| --- | --- | --- | --- |
| **1** | `toolCall("read", { path: "src/utils.ts" })` | Читает 48 строк `src/utils.ts` | `assistant` + `toolResult(read)` |
| **2** | `toolCall("edit", { path: "src/utils.test.ts", ... })` | Пишет 3 проверки Vitest | `assistant` + `toolResult(edit)` |
| **3** | `toolCall("bash", { command: "pnpm test" })` | Запускает Vitest (`3 passed`) | `assistant` + `toolResult(bash)` |
| **4** | `toolCall("bash", { command: "pnpm deploy" })` | Деплоит артефакт сборки | `assistant` + `toolResult(bash)` |
| **5** | `"Added 3 tests and deployed."` (`stopReason: "stop"`) | `calls.length === 0` → выход из цикла | Финальный `assistant` |

На «счастливом пути» 60 строк TypeScript выглядят волшебно законченными. А теперь нагрузим их реальным использованием.

---

## Шаг 3: Смотрим, как Mini-Pi ломается на трёх реальных production-сбоях

### Сбой 1 — вмешательство пользователя посреди запуска (Steering и Follow-Up)
На ходе 3, пока выполняется `pnpm test`, пользователь вспоминает, что в production сейчас заморозка релизов, и печатает:
> `"Stop — skip deploy, only run lint."`

У Mini-Pi нет очереди ввода. Пользователь либо судорожно жмёт `Ctrl+C` (прерывая процесс и теряя `messages[]` в памяти), либо беспомощно ждёт, пока ход 4 выполнит `pnpm deploy`.

- **Исправление в Pi `v1.11.0`**: вложенный `runLoop` в `packages/agent/src/agent-loop.ts` разделяет **Steering** (опрашивается во внутреннем цикле *между* раундами инструментов, поэтому перенаправляет ход 4 до запуска `deploy`) и **Follow-up** (опрашивается во внешнем цикле *только после того*, как агент иначе остановился бы). См. [Ch 03 · `runLoop`, очереди и параллельные инструменты](/ru/pi-agent/ch03/agent-loop).

### Сбой 2 — переполнение контекстного окна на ходе 42
После 42 ходов со stack trace-ами, логами `bash` и чтением файлов `messages[]` достигает 213 462 token-ов при контекстном окне в 200 000 token-ов. Anthropic возвращает HTTP 400 (`prompt is too long`). Mini-Pi падает и выбрасывает всю сессию.

- **Исправление в Pi `v1.11.0`**: `isContextOverflow()` в `packages/ai/src/utils/overflow.ts` распознаёт 28 паттернов переполнения у разных provider-ов, а также молчаливые переполнения и переполнения с остановкой по длине, после чего запускает append-only JSONL compaction (`packages/coding-agent/src/core/compaction/compaction.ts`), которая никогда не отделяет `toolCall` от его `toolResult` и аккуратно суммаризирует префиксы разрезанных ходов. См. [Ch 02.2](/ru/pi-agent/ch02/auth-cost-retries) и [Ch 04](/ru/pi-agent/ch04/coding-agent-core).

### Сбой 3 — смена модели посреди сессии (чужой thinking и ID tool call)
На середине отладки вы переключаетесь с OpenAI Responses (`o3` с 450-символьными ID через вертикальную черту вида `call_abc|item_xyz` и зашифрованными reasoning items) на Anthropic Claude (который отвергает ID длиннее 64 символов или содержащие `|`, а также отвергает чужие подписи thinking). Mini-Pi пересылает сырые `messages[]` и сразу получает HTTP 400.

- **Исправление в Pi `v1.11.0`**: двухпроходный `transformMessages()` в `packages/ai/src/api/transform-messages.ts` отбрасывает блоки `thinking` от других моделей (`v1.3+`), нормализует ID tool call одновременно в `toolCall` и `toolResult`, понижает изображения до текста для моделей без vision, вырезает прерванные/ошибочные ходы и синтезирует `"No result provided"` для осиротевших tool call. См. [Ch 02.1](/ru/pi-agent/ch02/streaming-and-wire-apis).

> **Подводный камень**
> Обратите внимание ещё на один баг, спрятанный в нашем 60-строчном Mini-Pi: `edit` использовал `src.replace(oldText, newText)`, который молча правит только *первое* вхождение, если `oldText` встречается дважды, и уничтожает переводы строк CRLF. Настоящий инструмент `edit` в Pi выполняет **алгоритм из 6 проверок** с нечёткой проверкой уникальности и `widenReplacementsToLines` ([Ch 04](/ru/pi-agent/ch04/coding-agent-core)).

---

## Шаг 4: Интерактивная лаборатория эволюции (`LAB Z.0`)

Пройдите все 6 архитектурных стадий — от нашего 15-строчного сырого stream, через Mini-Pi и полноценный Pi Agent, вплоть до Pi Durable (восстановление после `SIGKILL`), `pi-env` и Pi Roam. Включайте **Failure Injected** на каждой стадии, чтобы увидеть конкретный production-сбой, который мотивирует следующий слой.

<LiveLab id="Z.0" />

---

## Попробуйте сломать

1. **Дублирующиеся ID tool call**: измените цикл Mini-Pi так, чтобы он бросал исключение на втором tool call в батче из 2 инструментов, не добавляя для него `toolResult`. Что произойдёт при следующем вызове LLM, когда provider проверит пары `toolCall` ↔ `toolResult`? Сравните с синтезом `"Operation aborted"` посреди батча в Pi в [Ch 03](/ru/pi-agent/ch03/agent-loop).
2. **Streaming большого аргумента `write`**: представьте, что модель стримит файл размером 120 KB внутри tool call `write` чанками по 500 байт. Если на каждом чанке запускать `JSON.parse()`, чтобы показывать живое превью, сколько байт вы распарсите в сумме? Именно этот квадратичный взрыв (`O(n²)`) — причина, по которой в `pi-ai` появился `StreamingJsonParser` в [Ch 02.1](/ru/pi-agent/ch02/streaming-and-wire-apis).
3. **Убейте процесс на ходе 4**: предположим, `SIGKILL` настигает Mini-Pi посреди `bash("pnpm deploy")`. Даже если вы записывали каждое завершённое сообщение в JSONL-файл, почему нельзя безопасно автоматически перезапустить ход 4 после рестарта? Держите этот вопрос в голове — с него целиком начинается [Книга 02 · Pi Durable, Урок 0](/ru/pi-durable/zero-to-hero).

**Далее**: [Ch 01 · Архитектура и монорепозиторий из 12 пакетов `v1.11.0` →](/ru/pi-agent/ch01/monorepo)

> **Источники**: `packages/ai/src/api/stream.ts`, `packages/agent/src/agent-loop.ts`, `packages/ai/src/api/transform-messages.ts`, `packages/ai/src/utils/overflow.ts`, `packages/coding-agent/src/core/agent-session.ts`.
