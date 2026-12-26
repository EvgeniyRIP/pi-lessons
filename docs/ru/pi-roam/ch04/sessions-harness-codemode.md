---
title: "Сессии, Harness, Code Mode, Subagent-ы и поиск"
---

<div class="section-kicker">PI ROAM / CH 04 · SESSIONS, HARNESS & CODE MODE</div>

# Сессии, Harness, Code Mode, Subagent-ы и поиск

---

Pi Roam запускает по одному изолированному Worker-у на 55 MiB для каждой активной сессии и при этом позволяет мгновенно просматривать и искать сотни спящих сессий в боковой панели. Эта глава проходит путь от серверных метаданных Desired/Observed и проверки маршрутов вглубь Worker-а: Durable Harness с разделением Acting/Shaping, durable-парковка Code Mode на QuickJS с 64 MiB, subagent-ы в том же Worker-е, межсессионные сети Agent-to-Agent и производный FTS-поиск.

## 1. Разделение Desired/Observed, `admitRoute` и возврат в черновик

Создание workspace-а сессии (`pi.sessions.session`, `leaf: true`, `agent: true`) атомарно создаёт его фиксированный Thing **`AgentKind`** (`pi.sessions.agent`), назначая создателя `Admin`, а агента сессии — `Editor`. Принципиально важно, что **`AgentKind` живёт на Server-е, а не в Worker-е**:

| Плоскость | Кто пишет | Ключевые поля | Будит Worker? |
| --- | --- | --- | --- |
| **Desired (желаемое)** | Люди, UI настроек, авторизованные агенты | `model`, `location`, ID основной (`main`) беседы, `settings`, `subagents` | **Нет** (кэш в SQLite Server-а) |
| **Observed (наблюдаемое)** | Worker сессии через внутренний `OwnAgent { session }` | сводки `conversations`, `busy`, `active`, `wakeAt` | **Нет** (боковая панель и поиск читают Server) |

Каждый отчёт `OwnAgent` несёт монотонное ограждение **`(ctx.incarnation, seq)`**, поэтому медленно завершающийся старый Worker никогда не перезапишет наблюдения перезапущенного Worker-а.

### Проверка маршрутов на Server-е (`admitRoute` в `apps/roam/src/server.ts:1273-1284`)

Прежде чем ретранслировать любой hold в `Session({ session })`, Server применяет `admitRoute`:
- **Принципал Server**: всегда разрешено.
- **Любой другой Worker сессии**: **всегда запрещено** (`"a worker reaches no other session's worker"`) — никакого бокового перемещения между сессиями.
- **Вызывающий-человек**: реактивно наблюдаются `SessionAccess { session, callerKey }` и `WorkerRefusals[session]`. Отзыв доступа обрывает ретрансляцию на лету.

Внутри Worker-а `AgentConversation` (`plugins/sessions/agent-conversation.ts`) отображает доступ к сессии через `admitBySessionAccess` в четыре тика Chord: `read` (`view`, `entries`, `image`), `send` (`submit`, `withdraw`), `stop` (`abort`, `cancelCompaction`) и `configure` (`compact`). Внутренний контракт `SessionControl` позволяет серверным plugin-ам (HTML Widget `pi.send`, `agent-to-agent`, таймеры) безопасно внедрять сообщения.

Когда пользователь нажимает **Stop** (`plugins/sessions/stop.ts`), Worker увеличивает `StopsDoc`, прерывает Durable-запуск и записывает отозванные **человеческие** вводы в `ReturnsDoc`, чтобы они снова появились как редактируемые черновики во всех открытых вкладках этого пользователя, — при этом сообщения в очереди от plugin-ов, виджетов или subagent-ов с **`onAbort: "keep"`** остаются нетронутыми.

## 2. Acting (`thingTools`) против Shaping (`thingHarness`) и 12 `AgentTools`

Внутри каждого Worker-а **`plugins/harness/`** запускает `@earendil-works/pi-durable@1.11.0`. Поскольку Things workspace-а и гранты динамически меняются во время работы, возможности агента разделены на два примитива (`apps/roam/docs/harness.md`):

| Измерение | Acting (`thingTools`) | Shaping (`thingHarness`) |
| --- | --- | --- |
| **Применяется к** | Операбельным Kind-ам сущностей (документы, HTML-виджеты, workspace-ы, комментарии) | Kind-ам/Interface-ам, формирующим окружение (наборы инструментов, машины, provider-ы, prompt-ы, hook-и) |
| **Монтирование** | **Установлены всегда**; никогда не открывают конкретные Things заранее | **Реактивно пересчитываются** при каждом изменении Things или Grant-ов workspace-а |
| **Авторизация и готовность** | Вызывает `getThingWith(Kind, id, tick, ctx)` при каждом вызове инструмента | Реактивное ожидание `againWhen` и `ready()` (ограничено `READY_MS = 10s`) |
| **Шлюзы одобрения** | Полагается на `tx.check` нижележащего Thing-а | Регистрирует Durable-hook-и `beforeTool`, которые паркуют задачи на **`RequestSettled`** до одобрения человеком |

Все **12 встроенных наборов инструментов** реализуют интерфейс `AgentTools` как Global seed-ы с `override: true` (включаемые/выключаемые по отдельным инструментам или управляемые агентом через `manage`): `pi.tools.coding`, `pi.model-tools.tools`, `pi.subagents.tools`, **`pi.agent-to-agent.messages`**, `pi.harness.codemode`, `pi.context.tools`, `pi.harness.places`, `pi.docs.tools`, `pi.terminals.tools`, `pi.vcs.tools`, `pi.control.tools` и `pi.ports.forwards`.

## 3. Code Mode: поток QuickJS на 64 MiB и durable-парковка до одобрения

Code Mode (`plugins/harness/codemode.ts`, `src/codemode-worker.ts` и **`codemodeWorker`** в **`apps/roam/src/worker.ts:193-204`**) выполняет многошаговые скрипты агента внутри `@earendil-works/pi-codemode@1.11.0`:

1. **Глобальный объект `tools` и биективное именование**: внутри скриптов Code Mode прямые инструменты для кодинга находятся в `tools` (`tools.read`, `tools.write`, `tools.edit`, `tools.bash`) — наряду как с плоскими именами (`tools.pi__markdown_documents__document__edit(...)`), так и с вызовами через точку по пространствам имён (`tools.pi.markdown_documents.document.edit(...)`). Ленивые пространства имён загружаются по требованию через `api(...)`, не раздувая каждый prompt.
2. **Ленивый поток QuickJS WASI на 64 MiB**: Node-worker `worker_threads` порождается только при первом запуске скрипта с **`CODEMODE_HEAP_BYTES = 64 MiB`** и начальной загрузкой через compile-cache (холодный старт ~40 мс → ~20 мс).
3. **Сон в ожидании одобрения человеком без затрат RAM + детерминированный replay**: скрипты выполняются под детерминированными виртуальными часами/PRNG `sandbox.start()`; каждый вложенный tool call выполняется как Durable-подзадача `pi.tool`. Когда скрипт упирается в шлюз одобрения `beforeTool`, ожидающие вызовы переходят в Durable-состояние `sleeping` — **поток QuickJS на 64 MiB немедленно завершается, и весь Worker сессии может уйти в сон по простою**. Спустя часы одобрение человеком вызывает **`RequestSettled`**, который будит Worker и детерминированно воспроизводит скрипт: завершённые вызовы `tools.read` воспроизводятся из durable-журнала без повторного выполнения, и работа чисто продолжается с одобренной строки.

<LiveLab id="R.4" />

## 4. Subagent-ы в том же Worker-е и межсессионный Agent-to-Agent

- **Subagent-ы (`plugins/subagents`)**: вспомогательные беседы выполняются **внутри того же самого Worker-а сессии на 55 MiB** (метаданные хранятся в `pi.sessions.agent`) и доступны в Code Mode через `pi__subagents__tools`. Только основной агент получает `spawn`/`update`/`stop` (`scope: "main"`, что блокирует рекурсивное порождение); `context: "fork"` ответвляет историю беседы **на checkpoint-е входа в ход** (а `"fresh"` начинает с чистого листа) с отдельными для каждого subagent-а `model`, `location` и allowlist-ом `tools`.
- **Agent-to-Agent (`plugins/agent-to-agent`)**: управляется **`pi.agent-to-agent.messages`** с `override: true` — каждый активный Thing задаёт изолированную сеть агентов (переопределение в проекте создаёт огороженную сеть; скрытие отключает сетевое взаимодействие). Inbox каждой сессии находится в режиме `open` или `replies` (автоматически ужесточаясь до `replies`, когда сессия `Private`). Каждое инициированное сообщение выдаёт адресату **одноразовый `reply`** (один раз `send` обратно — без `answer` или `stop`), маршрутизируемый через серверный `SessionControl`, так что Worker-ы никогда не соединяются напрямую.

## 5. Виртуализированный transcript и производный поиск без пробуждения Worker-ов

- **Transcript (`plugins/transcript/`)**: использует оконные Durable-представления (`ConversationWindow` + `ConversationTranscript`) плюс нативные CSS `content-visibility: auto` и `contain-intrinsic-block-size: auto 0px` (`KEEP_ROWS = 30`, `STEP_ROWS = 10`, `TRIM_PAST = 100`), с привязкой прокрутки через reverse-flex для Safari `< 27`, 4 уровнями `DetailLevel`, сглаживанием Elanor `Ticker`/`TextReveal` и ленивыми движками Shiki/KaTeX/Pele с **оконной подсветкой синтаксиса по 64 строки (`BLOCK_LINES = 64` в `apps/roam/src/api/v1/web/code-colors.ts:50`)**.
- **Производный поиск (`plugins/search/`)**: открытые Worker-ы пакетно отправляют зафиксированные сообщения в **`<data>/server/search.sqlite`** (намеренно исключён из `pi.backup`, поскольку его можно перестроить). `SessionSearch` выполняет FTS прямо на Server-е и фильтрует результаты через `SessionAccess` в памяти — пробуждая **0 Worker-ов** и без утечек информации о существовании.

> **Далее:** [Глава 5: Архитектура plugin-ов, защита RootSet от перехвата и цикл Apply →](/ru/pi-roam/ch05/plugins-and-apply)

> **Источники:** `apps/roam/src/server.ts`, `worker.ts`, `codemode-worker.ts`, `src/api/v1/web/code-colors.ts`, `apps/roam/docs/harness.md`, `plugins/sessions/`, `plugins/harness/`, `plugins/subagents/README.md`, `plugins/agent-to-agent/README.md`, `plugins/transcript/`, `plugins/search/`
