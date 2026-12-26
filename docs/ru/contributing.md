---
title: Участие в проекте и переводы
---

<div class="section-kicker">PI TECHNICAL LIBRARY · CONTRIBUTING</div>

# Участие в проекте и добавление языков

Техническая библиотека Pi — проект с открытым исходным кодом под [лицензией MIT](https://github.com/CaiZongyuan/pi-lessons/blob/main/LICENSE). Мы искренне приветствуем вклад, который повышает **точность соответствия исходникам**, **ясность Zero-to-Hero**, улучшает **интерактивные лаборатории** или добавляет **переводы на новые языки**.

## Добавление нового языка (4 шага)

1. **Переведите строки интерфейса** в `docs/.vitepress/theme/lib/i18n.ts` (добавьте ключ своей локали в `SiteLocale`, `normalizeLocale()` и `MESSAGES`), а также, по желанию, записи в `glossary.ts` и `ZeroToHeroEvolutionLab.vue`.
2. **Зарегистрируйте локаль** в `docs/.vitepress/config.mts` в разделе `locales` с локализованными `nav`, `sidebar`, `outline` и `docFooter`.
3. **Создайте локализованные Markdown-страницы** в `docs/<locale>/`:
   - `index.md` (`<BookLibrary />`), `changelog.md`, `contributing.md`
   - `pi-agent/{index,zero-to-hero}.md`, `pi-durable/{index,zero-to-hero}.md`, `pi-roam/{index,zero-to-hero}.md` (плюс любые более глубокие главы!)
4. **Добавьте `README.<locale>.md`** в корень репозитория и включите его в верхнюю панель переключения языков во всех `README*.md`.

> **Правила перевода**
> Оставляйте идентификаторы кода, пути файлов, флаги CLI и константы протоколов на английском (`runLoop`, `SIGKILL`, `tx.check`, `Rule (c)`, `pi-env hold`). Сохраняйте реальные ссылки на upstream-исходники (`packages/...`, `apps/roam/...`) и ритм «проблема → поломка → минимальное исправление → лаборатория».

## Локальная проверка перед открытием PR

```sh
pnpm install --frozen-lockfile
pnpm prepare:figures
pnpm check:assets
pnpm typecheck
pnpm test
PI_PAGES_BASE=/pi-lessons/ pnpm build
PI_PAGES_BASE=/pi-lessons/ pnpm test:e2e
```

## Соглашения о коммитах

Используйте **английские Conventional Commits** для всех коммитов и заголовков PR (например, `feat(i18n): add Spanish Zero-to-Hero edition`, `docs(pi-agent): sync Ch 03 with Pi v1.12.0`, `feat(lab): add Chord Delta visualizer`) и фиксируйте изменения, заметные пользователям, в `CHANGELOG.md` и `docs/changelog.md`.

Полные правила репозитория: [`CONTRIBUTING.md`](https://github.com/CaiZongyuan/pi-lessons/blob/main/CONTRIBUTING.md).
