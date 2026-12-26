---
title: "Pi Durable · Zero to Hero"
outline: false
---

<div class="section-kicker">PI TECHNICAL SERIES · BOOK 02 · v1.11.0</div>

# Pi Durable: Zero to Hero

<div class="book-lede">Переживите любой `SIGKILL`, сон ноутбука или обрыв сети: превратите coding-цикл, живущий в памяти, в устойчивый к сбоям durable-движок агента с group commit и парковкой на signal-ах.</div>

Полностью синхронизировано с **Pi Monorepo `v1.11.0`** (`packages/durable` — 35 426 строк TypeScript + спецификация на 7 744 строки — и `packages/env` — 3 591 строка TypeScript + 18 480 строк Rust, коммит `a6f957f279`).

Каждая глава следует **прогрессии Zero-to-Hero**: внедряем в предыдущую архитектуру настоящий `SIGKILL`, сбой хранилища или гонку compaction, прослеживаем, почему она ломается на диске, разбираем точный инвариант `v1.11.0`, который устраняет проблему, и проверяем его вживую во встроенной интерактивной лаборатории.

> **Ключевой инвариант**
> **Главное правило**: каждое изменение durable-состояния проходит через единый атомарный шлюз коммита (`Storage.commit`), а каждый внешний побочный эффект (вызов LLM, shell-команда, HTTP-запрос) выполняется **строго вне** любой транзакции хранилища — внутри **«сэндвича побочного эффекта»** (Side-Effect Sandwich: `intent checkpoint → внешний вызов → коммит результата`).

## Дорожная карта обучения Zero-to-Hero

| Урок | Тема | Какой production-сбой решает | Интерактивные лаборатории |
| --- | --- | --- | --- |
| [Урок 0: Zero to Hero](/ru/pi-durable/zero-to-hero) | Строим устойчивый к сбоям Mini-Durable с нуля | `SIGKILL` на шаге 6/10 в `deploy()` оставляет JSONL в неведении, сработали ли побочные эффекты | — |
| [Ch 01 · Атомарный шлюз коммита](/ru/pi-durable/ch01/atomic-commit-gate) | Главное правило, пересмотренные инварианты и ход из 17 коммитов | Рваные записи между transcript/документами/задачами, узкое место fsync (`persistWithinMs = 1000`), бесконечные повторы после сбоев | `LAB D.1.4` |
| [Ch 02 · Очередь мутаций и сбои](/ru/pi-durable/ch02/mutation-queue-failures) | Записи, Group Commit и `SessionFailed` | Split-brain записи после неудачных коммитов, задержка диска 4 мс, ограничивающая пропускную способность ~5 runs/s | `LAB D.2.4` |
| [Ch 03 · Диалоги и контекст](/ru/pi-durable/ch03/conversations-context) | Entries, 10 правил контекста и `control.handoff` | Сброс кэша из-за не-ведущих system prompt-ов, осиротевшие tool call-ы на форках, гонки между ветками | `LAB D.3.2` |
| [Ch 04 · Документы и ревизии](/ru/pi-durable/ch04/documents-revisions) | Типизированные документы, обязательный `checkpointWhen` и `LiveDoc` v4 | Неограниченные цепочки дельт, потеря «путешествий во времени» при форке, потеря `runFailure` в режиме простоя | `LAB D.4.5` |
| [Ch 05 · Задачи, `sleeping` и signal-ы](/ru/pi-durable/ch05/tasks-sleeping-signals) | Задачи с 6 состояниями, `defineSignal`, сэндвич и конкурентность | Зависшие процессы во время подтверждения человеком, двойной запуск небезопасных побочных эффектов, бесконечные циклы сбоев | `LAB D.5.2`, `D.5.3`, `D.5.7` |
| [Ch 06 · Runs, replay и compaction](/ru/pi-durable/ch06/runs-replay-compaction) | Inbox, `pi.live`, двойное `replay: "safe"` и гонки compaction | Застрявшие входы в очереди, автоматический replay разрушительных tool-ов, устаревшие параллельные compaction | `LAB D.6.2`, `D.6.5`, `D.6.6` |
| [Ch 07 · Extensions, агенты и subagent-ы](/ru/pi-durable/ch07/extensions-agents-subagents) | 10 hook-ов, tools на `pi-schema`, горячая перезагрузка и припаркованные subagent-ы | Циклы опроса subagent-ов, впустую тратящие CPU/worker-ы, обновления plugin-ов посреди run, ломающие задачи | `LAB D.7.3` |
| [Ch 08 · Наблюдение и transcript](/ru/pi-durable/ch08/observation-transcript) | Оконный `watch()`, `ConversationTranscript` и слияние 10 000 операций | Медленные вкладки браузера, доводящие сервер до OOM, двойная буферизация потоков событий (`watchEvents()` удалён в `v1.5.0`) | `LAB D.8.4` |
| [Ch 09 · 5 бэкендов хранилища](/ru/pi-durable/ch09/storage-backends) | `Memory`, `Sqlite` v3, `Jsonl` `flushDir`, `IndexedDb` и `StoreStorage` | Обрезанные хвосты JSONL при отключении питания, порча SQLite одиночными суррогатами, персистентность на edge/в браузере | `LAB D.9.5` |
| [Ch 11 · Chord v2 и Rust `pi-env`](/ru/pi-durable/ch11/chord-and-pi-env) | `StoreStorage`, `registryReader` и Rust-демон на 18,5 тыс. строк | Оборванные SSH-терминалы, осиротевшие внуки-процессы в Windows, машины за NAT без открытых портов | — |

## С чего начать

- **Пришли из Книги 01 (`Pi Agent`)?** Переходите сразу к [Уроку 0: строим устойчивый к сбоям Mini-Durable с нуля](/ru/pi-durable/zero-to-hero) и посмотрите, как `SIGKILL` бьёт по `deploy()` на шаге 6/10.
- **Готовы к полноценной многопроцессной персональной ОС на базе Pi Durable + Chord v2?** Продолжайте с [Книгой 03 · Pi Roam](/ru/pi-roam/).
- **Ищете энциклопедическое справочное издание на китайском из 50 разделов?** Читайте [китайский справочник по Pi Durable (`/zh-CN/pi-durable/`)](/zh-CN/pi-durable/).

> **Источники**: `packages/durable/docs/spec.md` (7 744 строки), `packages/durable/docs/group-commit.md`, `packages/durable/src/`, `packages/env/docs/`, `packages/env/daemon/src/` на `v1.11.0` (`a6f957f279`). См. также [Changelog](/ru/changelog) и [Участие в проекте](/ru/contributing).
