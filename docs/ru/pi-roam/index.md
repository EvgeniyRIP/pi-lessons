---
title: Pi Roam
outline: false
---

<div class="section-kicker">PI / TECHNICAL SERIES · 03 · v1.11.0</div>

# Pi Roam

<div class="book-lede">Один Pi на человека: от runtime живых объектов Chord до многопроцессной персональной агентной ОС с горячей перезагрузкой.</div>

Книга написана непосредственно по Pi Monorepo `v1.11.0` (commit `a6f957f279`). Это издание Zero-to-Hero начинается с наивного 80-строчного сервера и проходит через четыре реальные поломки в продакшене, каждая из которых делает необходимой одну из подсистем Pi Roam; за ними следуют шесть сжатых архитектурных глав, полный справочник по CLI/SDK/бюджетам и четыре интерактивные лаборатории механизмов.

[Урок 0: Zero to Hero — от 80-строчного сервера к одному Pi на человека →](/ru/pi-roam/zero-to-hero) · [Полное издание на китайском →](/zh-CN/pi-roam/)

> **Границы версий и зависимостей**
> Всё в этой книге напрямую соответствует `@earendil-works/pi-roam@1.11.0` и `@earendil-works/chord@1.11.0` (требуются Node.js `>= 26.15.1` и современный браузер с поддержкой Navigation API). Pi Roam заменяет устаревший прототип `apps/p2` и **не зависит от `pi-coding-agent`** — его рабочее пространство для кода, инструменты, transcript и сессии построены как plugin-ы с горячей перезагрузкой непосредственно поверх `chord`, `pi-durable`, `pi-ai`, `pi-env`, `pi-codemode`, `pi-mcp` и `pi-schema`.

<div class="chapter-title"><span>00</span><h2>Zero to Hero</h2></div>

<div class="chapter-contents">
<a href="/ru/pi-roam/zero-to-hero"><span>0.1</span><strong>От 80-строчного сервера к одному Pi на человека (4 реальные поломки)</strong><small>LAB R.1 · R.2</small><b>→</b></a>
</div>

<div class="chapter-title"><span>01</span><h2>Основа: runtime Chord</h2></div>

<div class="chapter-contents">
<a href="/ru/pi-roam/ch01/chord-runtime"><span>1.1</span><strong>Ядро Chord v2, 7 операций Delta, SQLite tx.check, Wire v5 K=2 и 4-фазная горячая перезагрузка</strong><small>LAB R.1</small><b>→</b></a>
</div>

<div class="chapter-title"><span>02</span><h2>Топология, безопасность и Radius</h2></div>

<div class="chapter-contents">
<a href="/ru/pi-roam/ch02/topology-security-radius"><span>2.1</span><strong>Supervisor, Worker-ы на 55 MiB, аутентификация без cookie, Secrets, Device Policy и Radius v6</strong><small>apps/roam/src</small><b>→</b></a>
</div>

<div class="chapter-title"><span>03</span><h2>Things и движок World</h2></div>

<div class="chapter-contents">
<a href="/ru/pi-roam/ch03/things-and-world"><span>3.1</span><strong>Дерево рабочих пространств, наследование/переопределение, Rule (c) против here: true и World без SQL</strong><small>LAB R.2</small><b>→</b></a>
</div>

<div class="chapter-title"><span>04</span><h2>Сессии, harness и Code Mode</h2></div>

<div class="chapter-contents">
<a href="/ru/pi-roam/ch04/sessions-harness-codemode"><span>4.1</span><strong>Желаемые/наблюдаемые сессии, Acting/Shaping, парковка QuickJS на 64 MiB, subagent-ы и поиск</strong><small>LAB R.4</small><b>→</b></a>
</div>

<div class="chapter-title"><span>05</span><h2>Plugin-ы и цикл Apply</h2></div>

<div class="chapter-contents">
<a href="/ru/pi-roam/ch05/plugins-and-apply"><span>5.1</span><strong>3 фасета, контракты с границей копирования, защита RootSet от перехвата, PluginChanges и перемонтирование</strong><small>v1 SDK · apply</small><b>→</b></a>
</div>

<div class="chapter-title"><span>06</span><h2>Приложения, виджеты и постоянные терминалы</h2></div>

<div class="chapter-contents">
<a href="/ru/pi-roam/ch06/apps-widgets-terminals"><span>6.1</span><strong>Page Host, HeldStore, 7 представлений keepMounted, нативные приложения, изолированные виджеты и PTY в pi-env</strong><small>LAB R.3</small><b>→</b></a>
</div>

<div class="chapter-title"><span>R</span><h2>Справочник</h2></div>

<div class="chapter-contents">
<a href="/ru/pi-roam/reference/cli-plugins-budgets"><span>R.1</span><strong>Команды CLI, пути macOS/Linux/Windows, 44 встроенных plugin-а, SDK и бюджеты</strong><small>reference</small><b>→</b></a>
</div>

---

[Назад в Техническую библиотеку →](/ru/)
