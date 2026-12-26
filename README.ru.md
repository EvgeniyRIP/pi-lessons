<div align="center">

# Pi Technical Library

**Разберитесь в современных coding agents с первых принципов — от 15-строчного LLM stream до устойчивой к сбоям, поддерживающей hot reload персональной agentic OS.**

[![Deploy to GitHub Pages](https://github.com/CaiZongyuan/pi-lessons/actions/workflows/deploy-pages.yml/badge.svg)](https://github.com/CaiZongyuan/pi-lessons/actions/workflows/deploy-pages.yml)
[![Pi Monorepo](https://img.shields.io/badge/Pi%20Monorepo-v1.11.0%20(a6f957f)-24405e?style=flat-square)](https://github.com/earendil-works/pi)
[![Interactive Labs](https://img.shields.io/badge/Interactive%20Labs-28%20%40ui--sdk%2Fvue-2b6e6c?style=flat-square)](https://caizongyuan.github.io/pi-lessons/)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87%20%7C%20%E6%97%A5%E6%9C%AC%E8%AA%9E%20%7C%20%ED%95%9C%EA%B5%AD%EC%96%B4-5b4578?style=flat-square)](https://caizongyuan.github.io/pi-lessons/)
[![License: MIT](https://img.shields.io/badge/License-MIT-8c6428?style=flat-square)](LICENSE)

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md) · **Русский**

[**Читать онлайн (сайт) ↗**](https://evgeniyrip.github.io/pi-lessons/ru/) · [**Changelog**](CHANGELOG.md) · [**Участие и переводы**](CONTRIBUTING.md)

Оригинальный проект: [CaiZongyuan/pi-lessons](https://github.com/CaiZongyuan/pi-lessons) (сайт: [caizongyuan.github.io/pi-lessons](https://caizongyuan.github.io/pi-lessons/)).

</div>

---

## Учебный путь: Zero to Hero

**Pi Technical Library** с нуля обучает реальной системной инженерии, лежащей в основе [Pi](https://github.com/earendil-works/pi) (`v1.11.0`):

> **Начните с простейшего работающего прототипа → Спровоцируйте реальный production-сбой → Поймите, почему он ломается → Изучите конкретный механизм в исходниках Pi, который это исправляет → Проверьте инвариант в интерактивной лаборатории.**

```text
Stage 0–2 · Pi Agent             Stage 3–4 · Pi Durable + pi-env       Stage 5 · Pi Roam + Chord v2
─────────────────────────        ────────────────────────────────      ─────────────────────────────────
15-line stream()                 Atomic commit gate (17 commits)       "One Pi per person" personal OS
 └─▶ 60-line tool loop            └─▶ Side-effect sandwich              └─▶ Chord 4-phase hot reload
      └─▶ Steering/Follow-up           └─▶ 6-state sleeping + signals        └─▶ <= 55 MiB isolated Workers
           └─▶ JSONL branch tree            └─▶ Group + deferred commits          └─▶ Things/World Rule (c)
                └─▶ Compaction                   └─▶ Rust pi-env daemon                └─▶ Zero-cookie WS auth
                     └─▶ pi-schema / Gondolin         └─▶ Kept PTYs + PQ relay              └─▶ Opaque HTML Widgets
```

---

## Три полноценные книги (синхронизированы с Pi `v1.11.0` / `a6f957f`)

| # | Книга | Фокус и ключевые механизмы | Интерактивные лаборатории | Вход на сайт |
| :-: | --- | --- | :-: | --- |
| **01** | **Pi Agent** | Multi-provider streaming (`pi-ai`), очереди steering/follow-up в `runLoop`, system prompt из 10 секций, JSONL branch trees, точки разреза при compaction, компилятор `pi-schema` без eval, MCP `2026-07-28`, Codemode `api()`, diff-рендеринг TUI и изоляция в micro-VM Gondolin. | **11 лабораторий** + `LAB Z.0` | [`/pi-agent/`](https://caizongyuan.github.io/pi-lessons/pi-agent/) |
| **02** | **Pi Durable** | Atomic commit gate, `SessionFailed` против `StorageRequestError`, вывод контекста по 10 правилам, 6-статусный `sleeping` и типизированные signals (`defineSignal`), side-effect sandwich и двойной `replay: "safe"`, group/deferred commits, Chord `StoreStorage` и Rust-daemon `pi-env`. | **12 лабораторий** | [`/pi-durable/`](https://caizongyuan.github.io/pi-lessons/pi-durable/) |
| **03** | **Pi Roam** | Ядро живых объектов Chord v2, кэшированные таблицы `tx.check`, flow control `K=2` в Wire v5 и relay без парсинга, 4-фазный hot reload (drain через `old: true`), session workers на 55 MiB, zero-cookie auth и Radius `host.v6`, Things/World `Rule (c)`, HTML Widgets в sandbox и персистентные PTY. | **4 лаборатории** | [`/pi-roam/`](https://caizongyuan.github.io/pi-lessons/pi-roam/) |

---

## Ключевые особенности и интерактивная архитектура

- **28 обучающих интерактивных лабораторий (`@ui-sdk/vue` + `motion-v` + `gsap`)**: управляйте реальными инвариантами — посылайте `SIGKILL` посреди деплоя, проверяйте тики разрешений `Rule (c)` против `here: true`, наблюдайте, как Chord `K=2` обходит flush по принципу «state раньше result», или симулируйте durable-парковку approval в Code Mode.
- **Полноценное чтение и интерактив на 4 языках**: полные главы на **английском (`/`)**, **упрощённом китайском (`/zh-CN/`)**, **японском (`/ja/`)** и **корейском (`/ko/`)** — со всеми **28 интерактивными лабораториями**, диаграммами `ManualFigure`, общими импортами кода из `docs/snippets/`, не зависящими от языка семантическими контейнерами (`::: takeaway`, `::: footgun`, `::: rule`) и умным переключателем локалей, который ведёт прямо на соответствующую главу без единой 404.
- **Широкая вёрстка «слоновая бумага» и независимо сворачиваемые боковые панели**: независимо сворачивайте левое оглавление книги (`Hide Menu`) и правую панель структуры (`Hide Outline`) с сохранением в `localStorage`, адаптивные таблицы без полос прокрутки (`ResizeObserver`) и свёрнутые по умолчанию ссылки на источники.
- **Готовность к WebMCP-агентам**: предоставляет структурированные tools `snapshot` / `query` / `act` через `document.modelContext`, а также встроенную выдвижную панель-инспектор **Agent View** и командный поиск по всем книгам по `Ctrl/⌘ + K`.
- **Лёгкий ленивый векторный pipeline**: векторные иллюстрации разбиты на отдельные лениво загружаемые JSON payload для каждой фигуры (`docs/public/figure-data/`), без раздувания устаревшими растровыми сканами.

---

## Локальная разработка и проверка

Требуются **Node.js >= 20.19** (рекомендуется 22/24) и **pnpm 11+** (`corepack enable`).

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Запуск полного набора CI-проверок локально:

```sh
pnpm prepare:figures                    # Split lazy figure JSONs & build 4-locale search index
pnpm check:assets                       # Verify lazy vector payloads & clean public assets
pnpm typecheck                          # vue-tsc --noEmit
pnpm test                               # Vitest SSR + WebMCP agent compliance tests
PI_PAGES_BASE=/pi-lessons/ pnpm build   # Production VitePress static build
PI_PAGES_BASE=/pi-lessons/ pnpm test:e2e # Playwright Chromium E2E & contrast audit
```

---

## Changelog и участие в проекте

- Полную историю релизов и соответствие upstream-коммитам Pi смотрите в **[CHANGELOG.md](CHANGELOG.md)**.
- Хотите **добавить ещё один язык**, перевести углублённые главы или предложить новую интерактивную лабораторию? Прочитайте **[CONTRIBUTING.md](CONTRIBUTING.md)** — PR очень приветствуются!

---

## Происхождение, благодарности и лицензия

Изначально этот проект появился как китайские веб-издания для чтения двух публично выпущенных PDF-руководств по экосистеме Pi, а затем вырос в многоязычную интерактивную инженерную библиотеку, сверенную с исходным кодом и охватывающую **Pi Agent**, **Pi Durable** и **Pi Roam** (`v1.11.0`).

Искренняя благодарность авторам, чья работа сделала эту библиотеку возможной:

- **[Pi Monorepo](https://github.com/earendil-works/pi)** — создан **Earendil** (Mario Zechner и команда Earendil); upstream open-source кодовая база для `pi-ai`, `pi-agent-core`, `pi-coding-agent`, `pi-durable`, `pi-env`, `chord`, `pi-schema` и `pi-roam`.
- **Pi Technical Manual** — написан и публично опубликован **Caleb Fahlgren** ([оригинальный анонс ↗](https://x.com/calebfahlgren/status/2107199330926899652)); исходная основа Книги 01 (**Pi Agent**).
- **Pi Durable Technical Manual** — написан и публично опубликован **Lucataco** ([оригинальный анонс ↗](https://x.com/lucataco/status/2107230736403013653)); исходная основа Книги 02 (**Pi Durable**).

Код сайта, интерактивные лаборатории, инструменты сборки и оригинальные материалы Zero-to-Hero / Pi Roam / `v1.11.0` в этом репозитории распространяются под **[лицензией MIT](LICENSE)**. Авторские права на оригинальные руководства остаются за их авторами.
