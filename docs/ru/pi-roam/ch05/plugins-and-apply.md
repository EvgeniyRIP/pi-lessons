---
title: "Архитектура plugin-ов, защита RootSet от перехвата и цикл Apply"
---

<div class="section-kicker">PI ROAM / CH 05 · PLUGINS & APPLY LOOP</div>

# Архитектура plugin-ов, защита `RootSet` от перехвата и цикл Apply

---

Pi Roam держит базовое ядро (`apps/roam/src/`) строго минимальным — начальная загрузка, связующий код хоста Chord, Things/World и управление plugin-ами, — а каждую продуктовую функцию поставляет в виде **44 встроенных plugin-ов с горячей перезагрузкой** (`apps/roam/plugins/`) наряду с plugin-ами, написанными пользователем, и сторонними plugin-ами.

## 1. Три фасета, контракты с границей копирования и 6 plugin-ов `BASE_REQUIRED`

В отличие от `p2`, `KINDS` в Pi Roam (**`apps/roam/src/app.ts:36-61`**) определяет ровно **три фасета**: **`server`**, **`worker`** и **`web`**. Разделение упаковки SDK позволяет выполнять горячую перезагрузку контрактов plugin-ов без перезапуска Server-а:

| Точка входа импорта | Стратегия сборки | Инженерное обоснование |
| --- | --- | --- |
| `@earendil-works/pi-roam/v1`<br>`/v1/server` · `/v1/worker` · `/v1/web` · `/v1/web/kit`<br>`react` / `react-dom` / `@earendil-works/elanor-*` / `@base-ui/react` / `marked` (только `web`) | **Singleton процесса (External)** | Общее дерево контекста React, API хоста Chord и идентичность базовых типов; правка базового кода требует перезапуска Server-а |
| `@earendil-works/pi-roam/v1/<plugin>`<br>`/v1/<facet>/<plugin>` | **Отслеживаемая копия, встраиваемая в импортирующий модуль (`PLUGIN_API_FILES`, `src/install.ts:144-148`)** | **Ключ к горячей перезагрузке**: правка публичного контракта встроенного plugin-а заставляет esbuild пересобрать каждый импортирующий модуль и горячо перезагрузить его — **перезапуск Server-а не нужен** |
| `@earendil-works/pi-roam/v1/testing*` | **Никогда не копируется; запрещён в runtime-фасетах** | Утилиты тестирования (`testing`, `testing/component`, `testing/register`) устанавливают hook-и на весь процесс и доступны только test runner-ам |
| Сторонние npm-зависимости | Встраиваются из ближайшего `package.json` | Изолирует версии зависимостей (кроме нативных модулей `chord.external`) |

Поскольку скопированные контракты не разделяют идентичность JS-модулей между бандлами, браузерные plugin-ы разделяют идентичность через **`namedContext`** (React Context со строковым ключом), токены **`Components`** и **имя + версию контракта Chord**.

### Шесть plugin-ов `BASE_REQUIRED` и `readSelectionStore` до загрузки

Пользователи могут отключить почти любой встроенный plugin, кроме **6 обязательных базовых plugin-ов** (`apps/roam/src/required-plugins.ts:27-34`), их транзитивного замыкания `requires` и блокировок Device Policy:
- `pi.sign-in` (`server`), `pi.chrome` (`web`), `pi.things` (`web`), `pi.host-bridge` (`server`, `web`), `pi.control` (`server`) и `pi.runner` (`server`, `worker`).

Чтобы разорвать замкнутый круг загрузки «курица и яйцо» — таблицы включённых plugin-ов и источников (`pi.plugin-state.store`) живут внутри `server/store.sqlite`, но Chord нужен список plugin-ов *до* запуска хоста, — **`readSelectionStore`** (`apps/roam/src/selection-store.ts`) выполняет сырой SQL прямо по `server/store.sqlite` до загрузки хоста, проверяет `fingerprint`-ы схемы в `chord_tables`, строит начальный `RootSet` и затем передаёт владение обратно Chord.

## 2. `RootSet`: порядок обнаружения и правила защиты от перехвата (это не лестница переопределений!)

Критически важное свойство безопасности в **`apps/roam/src/root-set.ts`** состоит в том, что 5 корней plugin-ов Pi Roam задают **порядок обнаружения — а НЕ глобальную лестницу переопределений по принципу «последний корень побеждает»**:

1. **Поставляемые встроенные plugin-ы**: 44 plugin-а, распространяемые вместе с `@earendil-works/pi-roam` (`origin: "earendil"`).
2. **Админские репозитории Device Policy**: каталоги plugin-ов организации, обязательные по админской политике (`required: true`).
3. **Управляемые источники plugin-ов (`<data>/plugin-sources`)**: сторонние источники npm / Git / папки, установленные через `pi-roam plugin install`, сначала подготавливаемые в `<data>/plugin-copies/` (маркер `.pi-roam-copy`) и проверяемые перед созданием symlink-а в `<data>/plugin-sources/`.
4. **Тестовые корни**: только `testServer({ plugins })`.
5. **Стек plugin-ов владельца (`stack: "owner"`)**: `<config>/plugins/` конкретного Pi и общий `~/.config/pi/plugins/`.

Обнаружение во всех этих корнях подчиняется четырём строгим инвариантам защиты от перехвата:
- **Затенение происходит ТОЛЬКО внутри стека владельца**: внутри `stack: "owner"` каталог `<config>/plugins/` конкретного Pi затеняет общий `~/.config/pi/plugins/` для plugin-а с тем же именем.
- **Отказ для зарезервированных пространств имён**: любой непоставляемый plugin, претендующий на имя `pi.*` или `earendil.*`, сразу отвергается — сторонние папки или папки владельца никогда не смогут выдать себя за core-plugin-ы.
- **Отказ для дубликатов между корнями (отвергаются обе стороны)**: если два разных корня определяют plugin с одним и тем же именем, **отвергаются оба дубликата**, вместо того чтобы молча переопределить админский или поставляемый plugin.
- **Device Policy и защита от symlink-ов**: установка `policy.ownFolder.on = false` полностью отключает папки plugin-ов владельца (`ownRootsOf` возвращает `[]`). `RootSet.resolve`/`judging` также разрешает realpath-ы при каждом сканировании, выбрасывая `UntrustedFolder`, если корень владельца через symlink указывает в корень другого класса, и `RootMoved`, если корень перемещается посреди обнаружения.

## 3. `PluginChanges`, `BaseRecords` и `RemountAtApplies`

Все мутации, меняющие работающий код (переключатели, установка/обновление источников, правки `pi.json`, `apply`), сериализуются через одну эксклюзивную очередь **`PluginChanges`** (`apps/roam/src/plugin-changes.ts`), которая поддерживает **`OwedState`** (неприменённые изменения) и точечные выкатки **`applyOnly`**. **`acceptInstalls`** (`src/accepted-installs.ts`) обнаруживает свежие запуски `npm install` путём сравнения lockfile-ов и автоматически помечает нативные `.node`-пакеты `chord.external` как требующие перезапуска.

Тем временем **`BaseRecords`** (`apps/roam/src/base-code.ts`) отслеживает каждый загруженный базовый исходный файл в Server-е, Worker-е и Web:

| Область правки | Действие | Защита во время работы |
| --- | --- | --- |
| Код `server` / `worker` / `web` любого plugin-а или контракт `/v1/<plugin>` | **`pi-roam apply`** | 4-фазная горячая перезагрузка Chord (`Server → Workers → Browser`), без перезагрузки страницы |
| Базовые файлы в `apps/roam/src/` | **`pi-roam restart`** | `apply` выставляет **`restartNeeded`** и **придерживает публикацию Web-бандла**, чтобы новые клиенты никогда не общались со старой базой; `startCheck` ограждает перезапуск |
| Установка/обновление нативного пакета `chord.external` | **`pi-roam restart`** | `acceptInstalls` помечает необходимость перезапуска; отказывается загружать дублирующиеся нативные бинарники в процесс |

Когда в браузере применяются новые web-бандлы, **`RemountAtApplies`** (`apps/roam/src/api/v1/web/remount.ts`, `src/web/page.tsx`) чисто перемонтирует корень React **без `location.reload()`**, сохраняя текущий URL/историю, «тёплые» ссылки Chord в `HeldStore`, позиции прокрутки и неотправленные черновики, сохранённые в версионируемом браузерном хранилище `PageSlot` (LRU `evict: "last"`).

> **Далее:** [Глава 6: Хост страницы, приложения, нативные оболочки, непрозрачные виджеты и постоянные терминалы →](/ru/pi-roam/ch06/apps-widgets-terminals)

> **Источники:** `apps/roam/src/app.ts`, `install.ts`, `required-plugins.ts`, `selection-store.ts`, `root-set.ts`, `plugin-changes.ts`, `accepted-installs.ts`, `base-code.ts`, `src/api/v1/web/remount.ts`
