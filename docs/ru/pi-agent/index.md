---
title: "Pi Agent · Zero to Hero"
outline: false
---

<div class="section-kicker">PI TECHNICAL SERIES · BOOK 01 · v1.11.0</div>

# Pi Agent: Zero to Hero

<div class="book-lede">Соберите production coding agent с нуля, от первых принципов: от streaming-вызова в 15 строк до runtime агента с ветвлением, compaction, без eval и с изоляцией в micro-VM.</div>

Материал на 100% синхронизирован с **Pi Monorepo `v1.11.0`** (commit `a6f957f279`). Вместо того чтобы сразу бросать вас в 265 427 строк TypeScript и Rust, каждая глава следует **прогрессии Zero-to-Hero**:

1. **Watch It Break (смотрим, как ломается)** — запускаем реальный prompt для coding agent (`"Add tests to src/utils.ts and deploy"`) и наблюдаем, как наивная реализация падает под конкретной production-нагрузкой.
2. **Минимальное исправление по исходникам** — изучаем точную структуру данных, константу и путь к исходнику в `packages/*` версии `v1.11.0`, которые чисто устраняют проблему.
3. **Интерактивная лаборатория** — меняем инвариант вживую прямо в браузере с помощью симуляторов `<LiveLab>` и `<ManualFigure>`.
4. **Try Breaking This (попробуйте сломать)** — проверяем граничные случаи, прежде чем переходить к следующему слою.

> **Ключевой инвариант**
> Каждый слой Pi Agent существует потому, что предыдущая, более простая версия сломалась на реальном инварианте coding agent: `toolUse` требует цикла, вмешательства пользователя посреди запуска требуют очередей Steering/Follow-up, истории в 80 ходов требуют безопасных точек разреза при compaction, передача сессии между provider-ами требует двухпроходного `transformMessages()`, а edge/CSP-среды требуют замыканий `pi-schema` без eval.

## Дорожная карта Zero-to-Hero

| Урок | Тема | Какой production-сбой решает | Интерактивные лаборатории |
| --- | --- | --- | --- |
| [Урок 0: Zero to Hero](/ru/pi-agent/zero-to-hero) | Собираем Mini-Pi в 60 строк с нуля | Одиночный `stream()` умирает на `toolUse`; наивный цикл `while` ломается на steering, переполнении и смене модели | `LAB Z.0` |
| [Ch 01 · Архитектура и монорепозиторий](/ru/pi-agent/ch01/monorepo) | Монорепозиторий из 12 пакетов `v1.11.0` и жизненный цикл | Распутываем 265 427 LOC в 4 слоях зависимостей — от prompt до `agent_settled` | — |
| [Ch 02.1 · Streaming и Wire API](/ru/pi-agent/ch02/streaming-and-wire-apis) | 11 Chat API, JSON за `O(n)` и handoff | Зависания на partial-JSON за `O(n²)`, чужие блоки `thinking`, осиротевшие ID `toolCall` | `LAB 2.3`, `LAB 2.5` |
| [Ch 02.2 · Auth, стоимость, retry и каталог](/ru/pi-agent/ch02/auth-cost-retries) | Многоуровневые цены, 10 OAuth-потоков и переполнение | Throttling Bedrock, ошибочно принятый за переполнение, ценовые обрывы тарифов, молчаливое усечение | `PiOverflowCostLab` |
| [Ch 03 · `runLoop`, очереди и инструменты](/ru/pi-agent/ch03/agent-loop) | Вложенные циклы, параллельные батчи и `agent_settled` | Прерывания посреди батча, оставляющие висящие `toolCall`, UI, сообщающий «готово» до завершения retry | `LAB 3.1`, `LAB 3.2`, `LAB 3.7`, `LAB 3.8` |
| [Ch 04 · Ядро coding agent](/ru/pi-agent/ch04/coding-agent-core) | Prompt из 10 секций, 8 инструментов, JSONL-дерево и compaction | Правки prompt, сбивающие кэш, перезапись файлов из-за нечётких дублей, compaction, разрывающий `toolResult` | `FIG 4.1`, `4.3`, `4.6`, `4.8` |
| [Ch 05 · Конфигурация, доверие, расширения и режимы](/ru/pi-agent/ch05/config-trust-extensions) | 5 схем, 6 ступеней доверия, API из 35 методов и 33 RPC-команды | Недоверенный репозиторий перехватывает hook-и `.pi/`, security hook-и с fail-open, зависания headless UI | `LAB 5.6`, `LAB 5.9` |
| [Ch 06 · MCP `2026-07-28`, Codemode и TUI](/ru/pi-agent/ch06/mcp-codemode-tui) | Stateless MCP, QuickJS `api()` и `pi-tui` | 50 MCP-схем, топящих контекст, медленная перерисовка терминала, MCP-обвязка через SSH | `LAB 6.4`, `LAB 6.6` |
| [Ch 07 · Безопасность, телеметрия и evals](/ru/pi-agent/ch07/security-telemetry) | Локальная граница доверия, `pi-telemetry` и 9 evals | Невидимая задержка provider-а, непроверенный дрейф документации, удалённая телеметрия установки | — |
| [Ch 08 · `pi-schema` и Gondolin](/ru/pi-agent/ch08/v111-pi-schema-gondolin) | Компилятор без eval и 4 паттерна изоляции | Падения из-за CSP/`--disallow-code-generation`, prompt injection, вырывающийся к FS/ключам хоста | — |

## С чего начать

- **Впервые видите Pi?** Начните с [Урока 0: собираем Mini-Pi в 60 строк с нуля](/ru/pi-agent/zero-to-hero) и проследите `"Add tests to src/utils.ts and deploy"` от начала до конца.
- **Готовы к устойчивости к сбоям (`SIGKILL`)?** Переходите к Книге 02: [Pi Durable](/ru/pi-durable/).
- **Готовы к архитектуре многопроцессной персональной ОС?** Переходите к Книге 03: [Pi Roam](/ru/pi-roam/).
- **Ищете энциклопедическое справочное издание на китайском?** Читайте полный справочник из 39 разделов: [Pi Agent Chinese Reference (`/zh-CN/pi-agent/`)](/zh-CN/pi-agent/).

> **Источники**: `packages/ai/`, `packages/agent/`, `packages/coding-agent/`, `packages/schema/`, `packages/mcp/`, `packages/codemode/`, `packages/tui/`, `packages/telemetry/`, `packages/evals/` в версии `v1.11.0` (`a6f957f279`). См. также [Changelog](/ru/changelog) и [Contributing](/ru/contributing).
