---
title: "Ch 08 · Компилятор pi-schema без eval и изоляция Gondolin"
---

<div class="section-kicker">PI AGENT · CH 08 · v1.11.0 SCHEMA & ISOLATION</div>

# Ch 08: Компилятор `pi-schema` без eval и изоляция Gondolin

## Смотрим, как ломается: две production-стены, вынудившие переписать код в `v1.5.0`–`v1.11.0`

Две совершенно разные стены сломали Pi `v1.0.4` в реальных production-развёртываниях:

1. **Стена `eval()` / CSP**: традиционные валидаторы JSON Schema (Ajv, TypeBox `TypeCompiler`) компилируют схемы через `new Function(...)`. Разверните Pi в Cloudflare Workers, в браузерном расширении со строгим CSP или в Node с `--disallow-code-generation-from-strings` — и запуск сразу падает с `EvalError: Code generation from strings disallowed for this context`. Хуже того, недоверенный MCP-сервер, присылающий висячий `$ref`, напрочь ронял регистрацию инструментов.
2. **Иллюзия песочницы на уровне ОС хоста**: Pi `v1.0.4` поставлялся с `examples/extensions/sandbox/` на основе sandbox-механизмов ОС хоста (Seatbelt / Bubblewrap). На практике специфичные для ОС профили политик регулярно ломались в разных дистрибутивах Linux и при обновлениях macOS — и, что хуже, внушали пользователям уверенность, будто их API-ключи в shell защищены, хотя это было не так.

В `v1.5.0`–`v1.11.0` Pi заменил и то и другое на **`@earendil-works/pi-schema`** и **4 чётко разграниченных паттерна изоляции на основе контейнеров/micro-VM** (включая **Gondolin `0.14.0`**).

---

## 1. `@earendil-works/pi-schema`: компилятор в замыкания без зависимостей и без eval

`packages/schema/` (`4,307` строк кода) компилирует JSON Schema Draft 2020-12 и Draft 7 во **вложенные замыкания на чистом JavaScript** — ноль `eval`, ноль `new Function`, **ноль runtime-зависимостей** и всего **8,5 КБ в gzip**.

### Ключевые показатели и соответствие стандарту (`v1.11.0`)

| Метрика | Проверенное значение | Инженерные детали |
| --- | --- | --- |
| Размер бандла и зависимости | **8,5 КБ gzip · 0 runtime-зависимостей** | Нативно работает в Node, браузерах, QuickJS и Cloudflare Workers |
| JSON-Schema-Test-Suite | **2 222 / 2 223** базовых тестов | Draft 2020-12: `1,297/1,298`; Draft 7: `925/925`; Formats (subpath `/formats`): `895/895` |
| Задержка валидации | **`31 ns`** (инструмент `read`) · **`411 ns`** (вложенное размеченное объединение) | Объединения объектов, размеченные через `lit()`, компилируются в диспетчеризацию по тегу за `O(1)`; ноль аллокаций на быстром пути для валидных данных |
| Диагностика | Ленивая компиляция JSON Pointer | `check(v)` выполняет быстрое булево замыкание; `errors(v)` компилирует диагностические обходчики *только* после первой ошибки; `validate(v)` возвращает `{ ok, value \| errors }` без приведения типов |

### Трёхпроходное приведение типов (`compile(schema, { coerce: true })`)
Tool call от LLM часто содержат `"42"` вместо `42` или `null` для опущенных необязательных свойств. `parse(v)` / `coerce(v)` (`packages/schema/src/coerce.ts`) выполняет детерминированное **трёхпроходное приведение со structural sharing**:
1. **Проход 1**: удалить значения `null` у необязательных свойств.
2. **Проход 2**: применить правила совместимости `Value.Convert` из TypeBox `1.3.27`.
3. **Проход 3**: применить приведение примитивов в стиле Ajv по `type` из JSON Schema.

### Защита от некорректных схем внешних MCP
Внешние MCP-серверы регулярно присылают сломанные `$ref` или устаревшие определения Draft 7:
- **`draft: "2020-12" | "7"`**: поддерживаются как современные, так и устаревшие схемы инструментов.
- **`unresolvedRefs: "reject"`** (вместо `"throw"`): компилирует любой висячий `$ref` в замыкание, которое просто возвращает `false`, вместо того чтобы обрушить регистрацию extension/MCP для всей сессии!
- **Совместимость с TypeBox `Static<T>` и `equal(a, b)`**: `packages/schema/src/typebox-static.ts` выводит типы TypeScript для существующих схем TypeBox 1.x без установки `typebox` в runtime, а `equal(a, b)` заменяет `typebox/value` во всём monorepo. При этом виртуальный модуль `pi-ai-extension-view.ts` в `coding-agent` обеспечивает бесшовную работу устаревших сторонних extensions, импортирующих `Type` (обратите внимание: нестандартные runtime-hook-и TypeBox, такие как `Type.Refine`, `Type.Codec` и `Format.Set`, при валидации через `pi-schema` больше не выполняются).

---

## 2. Четыре официальных паттерна контейнеризации и изоляции (`v1.11.0`)

В `v1.5.0` Pi удалил `examples/extensions/sandbox/` и описал **4 честные архитектуры изоляции** в `packages/coding-agent/docs/containerization.md`:

| # | Паттерн | Гранулярность изоляции | Реальная граница для учётных данных | Точка входа / реализация |
| --- | --- | --- | --- | --- |
| **1** | **Plain Docker** | Весь процесс `pi` внутри контейнера | Отдельный именованный том `pi-agent-home` (**никогда** не делайте bind-mount хостового `~/.pi/agent`!) | `Dockerfile.pi` на `node:24-bookworm-slim` + `npm install -g --ignore-scripts @earendil-works/pi-coding-agent` |
| **2** | **Docker Sandboxes** | Контейнерный sandbox + прокси секретов на хосте | **Сильная изоляция ключей**: настоящие API-ключи остаются в прокси на хосте и подставляются в исходящие HTTP-запросы через `sbx secret set` / `sbx secret set-custom` — контейнер агента никогда не видит сырых ключей | `sbx run --kit "docker.io/sbx/pi-kit:latest" pi` |
| **3** | **NVIDIA OpenShell** | Sandbox под управлением политик (ФС, процессы, исходящий сетевой трафик, учётные данные) | Шлюз под управлением политик; файлы попадают внутрь и наружу явно через `upload` / `download` | `openshell sandbox create --name pi-sandbox --from pi -- pi` |
| **4** | **Gondolin `0.14.0` Micro-VM** | **На уровне инструментов**: `pi` остаётся на хосте, 7 встроенных инструментов выполняются внутри локальной Linux micro-VM на QEMU | **НЕ является границей для учётных данных в переменных окружения!** VM наследует переменные окружения хоста; изолирует ядро, процессы и ФС (`/workspace` ← `cwd`) | `packages/coding-agent/examples/extensions/gondolin/` (`@earendil-works/gondolin@0.14.0`, Node `>= 23.6` + QEMU) |

### Gondolin `0.14.0`: точная граница между VM и хостом

| Выполняется ВНУТРИ micro-VM Gondolin на QEMU (`cwd` → `/workspace`) | Остаётся НА ХОСТЕ |
| --- | --- |
| Встроенные `read`, `write`, `edit`, `bash`, `grep`, `find`, `ls` + интерактивные shell-команды `!` | Node-процесс `pi`, терминальный UI `pi-tui`, исходящие HTTP-вызовы к LLM и **все инструменты сторонних extensions** (они не направляются в VM автоматически!) |

> **Подводный камень**
> Никогда не рассматривайте Gondolin сам по себе как firewall от prompt injection для `ANTHROPIC_API_KEY` или `OPENAI_API_KEY` — Gondolin изолирует файловую систему и ядро хоста, но **не** унаследованные секреты из окружения и не произвольные инструменты сторонних extensions. Если ваша модель угроз требует скрыть API-ключи от недоверенного выполнения инструментов, используйте **Docker Sandboxes** (подстановка секретов через прокси на хосте), **NVIDIA OpenShell** или Server Secrets Vault в **Pi Roam** + изолированные worker-ы ([Книга 03 · Pi Roam](/ru/pi-roam/)).

---

## Попробуйте сломать

1. **Проверьте `unresolvedRefs: "reject"` против `"throw"`**: передайте `{ "$ref": "#/$defs/Missing" }` в `compile(schema, { unresolvedRefs: "reject" })`. Убедитесь, что компиляция проходит успешно, а `validator.check(anything)` аккуратно возвращает `false`.
2. **Выберите правильную границу изоляции**: коллега хочет интерактивный TUI на хосте + тему + пользовательские шрифты, хочет держать недоверенные скрипты `npm test` подальше от файловой системы своего macOS-хоста И хочет не дать `bash` вывести `OPENAI_API_KEY`. Почему Gondolin *одного* недостаточно и какой паттерн удовлетворяет всем требованиям?
3. **Упритесь в последнюю стену однопроцессного Pi Agent**: даже с `pi-schema` и Gondolin, что произойдёт, если `SIGKILL` или закрытие крышки ноутбука убьёт ваш Node-процесс посреди `bash("pnpm deploy")`? Именно этот сбой открывает **[Книга 02 · Pi Durable (Урок 0: собираем устойчивый к сбоям Mini-Durable с нуля) →](/ru/pi-durable/zero-to-hero)**.

> **Источники**: `packages/schema/src/{compiler,checks,validator,coerce,builders,typebox-static}.ts`, `packages/coding-agent/docs/containerization.md`, `packages/coding-agent/examples/extensions/gondolin/`, `packages/coding-agent/src/core/extensions/virtual-modules.ts`.
