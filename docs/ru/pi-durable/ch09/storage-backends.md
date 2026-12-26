---
title: "Ch 09 · 5 storage-бэкендов, схема SQLite v3 и flushDir в JSONL"
---

<div class="section-kicker">PI DURABLE · CH 09 · STORAGE BACKENDS</div>

# Ch 09: 5 storage-бэкендов, схема SQLite v3 и `flushDir` в JSONL

## Смотрим, как ломается: усечение при потере питания и порча из-за одиночных суррогатов

Два неприятных реальных бага хранилища поджидают каждого, кто пишет устойчивую к крахам персистентность с нуля:

1. **Пропавшая запись каталога при потере питания**: ваш JSONL-бэкенд пишет совершенно новый sidecar-файл, вызывает `fsync(fd)` для файла и делает commit. Затем пропадает питание. На ext4/APFS `fsync(file)` сбрасывает данные файла, **но не inode родительского каталога** — после перезагрузки только что созданный файл полностью исчезает, либо оборванная последняя строка оставляет половину JSON-объекта!
2. **Индексные строки в JSON-кодировке и одиночные суррогаты**: хранение индексируемых столбцов SQLite (`tasks.kind`, `submissions.request_id`, `documents.kind`, `documents.key_value`) в виде строковых JSON-литералов (`'"pi.live"'`) усложняет запросы, однако их миграция в обычный текст UTF-8 через `json_extract(col, '$')` молча портит данные, если строка содержит экранированный одиночный суррогат UTF-16 (`\ud800`–`\udfff`) или NUL `\u0000`!

Pi Durable `v1.11.0` укрепляет хранилище во **всех 5 подключаемых бэкендах** — каждый проверяется одним и тем же набором тестов на соответствие (`packages/durable/src/testing/storage-conformance.ts`).

---

## 1. 5 storage-бэкендов (`v1.11.0`)

| Бэкенд | Subpath / исходники | Лучше всего подходит для | Ключевые улучшения `v1.11.0` |
| --- | --- | --- | --- |
| **`MemoryStorage`** | `@earendil-works/pi-durable/storage/memory` | Unit-тестов, эфемерных sandbox, быстрых проверок replay | Глубоко замораживает записи (`freezeJson`), чтобы ловить случайные мутации со стороны вызывающего кода |
| **`SqliteStorage`** | `@earendil-works/pi-durable/storage/sqlite` | Продакшен-серверов на Node и **Cloudflare Durable Objects** (`openDurableObjectSqliteStorage`) | **Схема v3** (см. ниже), таблицы `STRICT`, поддержка Group Commit, `next_id` хранится как `TEXT`, чтобы `node:sqlite` никогда не падал на целых больше 53 бит |
| **`JsonlStorage`** | `@earendil-works/pi-durable/storage/jsonl` | Человекочитаемых файловых журналов, локального CLI и офлайн-аудита | Sidecar + маркер commit, **`fsync` + `flushDir`** (`v1.8.0`), офлайн-режим инспекции **`{ readOnly: true }`** (`v1.5.1`) |
| **`IndexedDbStorage`** | `@earendil-works/pi-durable/storage/indexeddb` | Нативных для браузера офлайн-агентов (`v1.4.0+`) | Полный контракт Durable Storage в IndexedDB, сервер вообще не нужен |
| **`StoreStorage`** | `@earendil-works/pi-durable/storage/store` | **Pi Roam** и многообъектных приложений на Chord v2 (`v1.5.0+`) | Разделяет одну SQLite-базу `ChordStore` и Outbox через `ChordStore.commitSeries()` + `Storage.publishing()` (см. [Ch 11](/ru/pi-durable/ch11/chord-and-pi-env)) |

---

## 2. Эволюция схемы SQLite (`v1 → v2 → v3`) и Cloudflare DO

`packages/durable/src/storage/sqlite/migrations.ts` применяет строго атомарные версионированные миграции:
- **Схема v1**: создаёт `durableMetadata`, `recordIds`, `conversations`, `entries`, `tasks` (5 статусов), `submissions`, `documents` и `documentRevisions` — каждая таблица объявлена как **`STRICT`** с `CHECK (json_valid(record))`.
- **Схема v2**: перестраивает `tasks` (поскольку SQLite не умеет изменять ограничение `CHECK` на месте), чтобы добавить 6-й статус задачи **`'sleeping'`** (`CHECK (status IN ('pending', 'running', 'waiting', 'sleeping', 'completing', 'terminal'))`).
- **Схема v3 (индексируемые строки как обычный текст)**:
  - Преобразует `tasks.kind`, `submissions.request_id`, `documents.kind` и `documents.key_value` из строковых JSON-литералов в обычный текст через `json_extract(col, '$')`.
  - **Предварительная защитная проверка**: прежде чем выполнить любой `UPDATE`, v3 делает вставку во временную таблицу с `CHECK`, которая явно отказывается выполнять миграцию с сообщением `"an indexed string holds a lone surrogate or NUL, which plain text cannot keep"`, если какой-либо столбец совпадает с `*\\ud[89a-f]*` или `*\\u0000*`, — это делает молчаливую порчу данных невозможной!
- **Cloudflare Durable Objects**: построено поверх `@earendil-works/chord/sqlite/cloudflare` (`openDurableObjectSqliteStorage`) и выполняет ту же самую схему SQLite и те же миграции внутри синхронного SQLite-движка Cloudflare DO!

---

## 3. Sidecar + маркер commit в JSONL, `fsync` / `flushDir` и `{ readOnly: true }`

Как `JsonlStorage` добивается атомарности для нескольких записей на обычной файловой системе без SQLite?
1. **Дисциплина маркеров commit**: каждый атомарный commit дописывает все свои записи, а за ними — завершающую **строку-маркер commit** с `seq`.
2. **Долговечность sidecar и каталогов (`fsync` + `flushDir`)**: в `v1.8.0` `FileSystem.flushDir(path, context)` стал **обязательным** методом контракта (`packages/durable/src/env/index.ts:316`). При создании или атомарном переименовании JSONL/sidecar-файлов сбрасываются и байты файла (`fsync`), *и* родительский каталог (`flushDir`), поэтому внезапная потеря питания никогда не теряет записи каталога.
3. **Восстановление после усечения при крахе и обнаружение порчи**:
   - **Незавершённый хвост** (записи после последнего валидного маркера commit или неполная последняя строка, оборванная посреди записи) безопасно откатывается/усекается при повторном открытии — точная атомарность состояния до краха восстанавливается!
   - Порча данных на диске (bit-rot) или некорректный JSON *до* уже зафиксированного маркера выбрасывает **`JsonlCorruptionError`**, а не молча отбрасывает зафиксированную историю!
4. **Офлайн-инспекция только для чтения (`{ readOnly: true }`, `v1.5.1`)**: открывает JSONL-сессию без захвата блокировок записи и без усечения файлов — CLI-инструменты и дашборды могут безопасно изучать живые или архивные журналы.

---

## 4. Интерактивная лаборатория: симулятор sidecar в JSONL, `fsync` / `flushDir` и усечения при крахе (`LAB D.9.5`)

Отключите питание посреди commit до маркера commit, испортите ранее зафиксированную строку или пропустите `flushDir`, чтобы увидеть точную границу между безопасным восстановлением хвоста и `JsonlCorruptionError`:

<LiveLab id="D.9.5" />

---

## Попробуйте сломать

1. **Усечение хвоста против порчи посреди журнала**: в `LAB D.9.5` вызовите крах на середине записи батча №4 (до его маркера commit), а затем испортите 1 байт внутри зафиксированного батча №2. Почему в первом случае Pi Durable молча восстанавливается, а во втором выбрасывает `JsonlCorruptionError`?
2. **Проверьте защиту схемы v3 от одиночных суррогатов**: почему `migrations.ts:127` удаляет экранированные обратные слэши (`replace(column, '\\\\', '')`) перед проверкой `GLOB '*\\ud[89a-f]*'`? (Подсказка: подумайте о буквальной двухсимвольной строке `\\ud800` в сравнении с JSON-экранированием `\ud800`!)
3. **Выбор бэкенда**: вам нужны офлайн-режим в браузере, возможность инспекции через локальный CLI и многопроцессная синхронизация Pi Roam. Сопоставьте каждое требование с конкретным бэкендом из таблицы 5 бэкендов выше.

**Далее**: [Ch 11 · Интеграция с Chord v2 и Rust-демон `@earendil-works/pi-env` →](/ru/pi-durable/ch11/chord-and-pi-env)

> **Источники**: `packages/durable/src/storage/{memory,sqlite,jsonl,indexeddb,store}/`, `packages/durable/src/storage/sqlite/migrations.ts`, `packages/durable/src/env/index.ts`, `packages/durable/src/testing/storage-conformance.ts`.
