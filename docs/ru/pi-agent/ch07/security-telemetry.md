---
title: "Ch 07 · Границы безопасности, producer-ы pi-telemetry и evals"
---

<div class="section-kicker">PI AGENT · CH 07 · SECURITY, TELEMETRY & EVALS</div>

# Ch 07: Границы безопасности, producer-ы `pi-telemetry` и evals

## Смотрим, как ломается: три эксплуатационные слепые зоны

Как только Pi начинает работать в реальных процессах разработки и CI-pipeline, проявляются три неочевидных типа сбоев:

1. **Ошибочные предположения о доверии**: команда считает, что локальный процесс `coding-agent` в Pi не позволит команде `bash`, внедрённой через prompt injection, прочитать `~/.ssh` или `process.env.OPENAI_API_KEY`. Это не так — `pi` работает от имени вашего пользователя ОС!
2. **Непрозрачные задержки и тревога из-за скрытой телеметрии**: когда ход занимает 19 секунд, невозможно понять, ушло ли время на обновление OAuth-токена, 3 повтора запроса к provider, compaction или медленное сканирование `rg`, — и одновременно корпоративные пользователи отказываются от инструментов, которые «звонят домой» с аналитикой установок.
3. **Дрейф документации**: документация утверждает, что флаг CLI или hook extension работает определённым образом, код за 7 минорных релизов меняется, а агенты, читающие `docs/`, следуют устаревшим примерам и ломаются.

Pi `v1.11.0` решает все три проблемы с помощью явной локальной модели безопасности, local-first конвейера **`@earendil-works/pi-telemetry`** (после полного удаления телеметрии установок в `v1.7.0`) и **набора из 9 проверочных evals**, работающего в Docker.

---

## 1. Граница безопасности на уровне локального пользователя

Модель угроз Pi намеренно честная, а не показная:

- **Граница по умолчанию = локальный пользователь ОС**: когда вы доверяете проекту и запускаете `pi` нативно на своей рабочей станции, `bash`, `powershell`, `read`, `write`, `edit` и доверенные extensions проекта выполняются ровно с привилегиями и переменными окружения вашего пользователя ОС.
- **Что лестница доверия к проекту *действительно* защищает**: открытие *недоверенного* репозитория блокирует автоматическое выполнение `.pi/extensions/`, `.pi/packages/` и переопределений из проектного `.pi/settings.json`, пока вы явно это не одобрите ([Ch 05](/ru/pi-agent/ch05/config-trust-extensions)).
- **Когда нужна жёсткая изоляция**: не полагайтесь на самодельные denylist-ы команд на хосте. Изолируйте весь процесс или изолируйте инструменты в настоящем контейнере/VM — см. **4 официальных паттерна контейнеризации и Gondolin** в [Ch 08](/ru/pi-agent/ch08/v111-pi-schema-gondolin) — или используйте Server Secrets Vault в **Pi Roam** + изолированные session worker-ы по 55 МиБ ([Книга 03 · Pi Roam](/ru/pi-roam/)).

---

## 2. `ClientIdentity` + `PI_ATTRIBUTION` (телеметрия установок удалена в `v1.7.0`)

В **`v1.7.0`** Pi **полностью удалил телеметрию установок/обновлений с отправкой данных «домой»** — из кодовой базы исчезли и настройка `enableInstallTelemetry`, и переменная окружения `PI_TELEMETRY`.

Взамен идентификация исходящих HTTP-запросов и локальная наблюдаемость чётко разделены:

1. **Явная атрибуция запросов (`ClientIdentity` + `PI_ATTRIBUTION`)**:
   Определена в `packages/ai/src/utils/identity.ts`, значения по умолчанию заданы в `packages/agent/src/agent-loop.ts:40`:

<<< @/snippets/pi-agent/default-identity.ts

   Заменяет устаревший `getPiUserAgent()`. Вызывающий код и downstream-приложения переопределяют `ClientIdentity` поле за полем (`client`, `attribution`), так что provider-ы моделей получают чистые, явные заголовки `User-Agent` / атрибуции — никаких скрытых фоновых пингов.

2. **Настоящие producer-ы `pi-telemetry` (`@earendil-works/pi-telemetry`, 1 473 строки кода)**:
   - В отличие от ранней `v1.0.4`, где у `pi-telemetry` были в основном пустые контракты, `v1.11.0` поставляет действующие типизированные по схеме producer-ы и в `pi-ai`, и в `pi-durable`:
     - **`AI_TELEMETRY_SCHEMA`** (`packages/ai`): span-ы и метрики для запросов к provider, попыток повтора (`onResponse`), TTFT/длительности streaming (`durationMs`), расхода токенов и атрибуции стоимости.
     - **`DURABLE_TELEMETRY_SCHEMA`** (`packages/durable/src/harness/telemetry.ts`): span-ы для атомарных commit, пакетов group-commit, переходов между фазами задач, пробуждений из sleeping/по signal и гонок compaction.
   - **Распространение контекста, Span Links, `TelemetryStore` и `renderTrace()`**:
     - Переносит `TelemetryCarrier` через асинхронные границы и переходы между процессами (и даже через перезапуски durable-задач!).
     - **`TelemetryStore`** буферизует span-ы/метрики локально (в Chord/Roam — на основе `@earendil-works/chord/telemetry-sqlite` с `maxQueuedSpans = 10_000`), а **`renderTrace()`** (`@earendil-works/pi-telemetry/render`) рисует водопадные flamegraph прямо в терминале или диагностике, не требуя внешнего SaaS-коллектора.

> **DOC ≠ CODE: заметка (проверено в `v1.11.0`)**
> `packages/telemetry/README.md` обновили, добавив описание `AI_TELEMETRY_SCHEMA` и `DURABLE_TELEMETRY_SCHEMA`, но в тексте README осталось случайное упоминание несуществующей константы `AGENT_TELEMETRY_SCHEMAS`. Всегда импортируйте `AI_TELEMETRY_SCHEMA` из `@earendil-works/pi-ai`, а `DURABLE_TELEMETRY_SCHEMA` — из `@earendil-works/pi-durable`.

---

## 3. `@earendil-works/pi-evals`: 3 host-evals + 6 docs-evals

Pi тестирует сам себя, запуская **настоящих агентов Pi в изолированных Docker-контейнерах** (`packages/evals/docker/Dockerfile`) против детерминированных локальных mock-серверов (`acme-server.ts`) и автоматически оценивая результаты:

| Категория | Конкретные наборы evals (`packages/evals/evals/`) | Что они проверяют |
| --- | --- | --- |
| **3 host-evals** | `smoke.eval.ts`, `codemode-tools.eval.ts`, `documentation-audit.eval.ts` | Сквозное выполнение цикла инструментов, обнаружение через `api()` в Codemode и точность скриптов QuickJS на 30+ fixture-каталогах (`lab/catalog/*.json` и `lab/scenarios/*.ts`), а также автоматический аудит соответствия документации коду |
| **6 docs-evals** | `custom-provider.docs.eval.ts`, `extensions.docs.eval.ts`, `models.docs.eval.ts`, `openai-provider.docs.eval.ts`, `prompt-templates.docs.eval.ts`, `tui.docs.eval.ts` | Даёт свежему агенту Pi *только* официальное руководство `docs/*.md` и просит собрать работающий пользовательский provider, extension, конфигурацию модели, адаптер совместимости с OpenAI, шаблон prompt или компонент TUI — eval проваливается, если в документации пропущен обязательный импорт или нюанс API! |

> **Ключевой инвариант**
> Docs-eval рассматривает документацию как исполняемую спецификацию: если агент, читающий `docs/extensions.md`, не может с первой попытки в чистом контейнере собрать extension, который компилируется и проходит проверки, — это баг в документации.

---

## Попробуйте сломать

1. **Локально оттрассируйте медленный ход**: подключите `TelemetryStore` + `renderTrace()` к сессии, которая получает retry после 429 и проходит compaction. Какие span links связывают повторный запрос `pi-ai` с родительским ходом `AgentSession`?
2. **Проведите аудит своей модели угроз**: допустим, вы запускаете `pi` в репозитории с недоверенным кодом, а в вашем shell экспортирован `ANTHROPIC_API_KEY`. Если вы доверяете проекту, чтобы тесты могли запускаться через `bash`, может ли вредоносный тест прочитать `process.env.ANTHROPIC_API_KEY`? (Если ваш ответ «да, и я хочу это заблокировать», переходите сразу к [Ch 08](/ru/pi-agent/ch08/v111-pi-schema-gondolin)!)
3. **Зачем держать evals для `docs/` внутри Docker?**: подумайте, что произойдёт, если прогон `tui.docs.eval.ts` случайно прочитает `~/.pi/agent/settings.json` с вашего хоста или закэшированные `node_modules` вместо чистого образа контейнера.

**Далее**: [Ch 08 · Компилятор `pi-schema` без eval и изоляция Gondolin →](/ru/pi-agent/ch08/v111-pi-schema-gondolin)

> **Источники**: `packages/ai/src/utils/identity.ts`, `packages/telemetry/src/`, `packages/durable/src/harness/telemetry.ts`, `packages/evals/evals/`, `packages/coding-agent/CHANGELOG.md` (v1.7.0).
