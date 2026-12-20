<p align="center">
  <a href="https://ghostnever-lkm.github.io/">🌐 Портфолио</a> ·
  <a href="https://github.com/GhosTnever-lkm/ncodex">⚡ Ncodex</a> ·
  <a href="https://github.com/GhosTnever-lkm?tab=repositories">Все репозитории</a>
</p>

<h1 align="center">Привет, я GhosTnever 👋</h1>

<p align="center"><strong>Создаю локальные AI-инструменты, MCP-мосты и QA-утилиты для разработчиков и авторов модов.</strong></p>

<p align="center">Мой главный проект — <strong>Ncodex</strong>: универсальный MCP-мост, который подключает любой ИИ-клиент (ChatGPT, Claude, Gemini, Notion AI, Cursor) к компьютеру, с панелью на 12 языках, командным центром Роя агентов и единым Windows-установщиком.</p>

<p align="center">
  <a href="https://github.com/GhosTnever-lkm/ncodex/releases/latest"><img src="https://img.shields.io/github/v/release/GhosTnever-lkm/ncodex?label=Ncodex" alt="Последний релиз Ncodex"></a>
  <a href="https://github.com/GhosTnever-lkm/ncodex/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/GhosTnever-lkm/ncodex/ci.yml?label=CI" alt="Статус CI Ncodex"></a>
  <a href="https://github.com/GhosTnever-lkm/ncodex/blob/main/LICENSE"><img src="https://img.shields.io/github/license/GhosTnever-lkm/ncodex" alt="Лицензия Ncodex"></a>
</p>

## Главный проект · Ncodex v2.0.0

Универсальный мост **Custom MCP** между облачными или локальными ИИ-клиентами и твоим ПК (Windows, Linux, macOS). Ядро работает на чистой стандартной библиотеке Python 3.10+, без лишних `pip`-зависимостей, а на Windows поставляется единым `.exe` (`13.32 МБ`) с встроенным Python 3.12, нативным приложением Rust/WebView2 и оверлеем Skydive Overlay 2.0.

- **Рой 2.0 (Command Center)**: координация нескольких моделей ИИ одновременно (Командир + Исполнители + пул read-only суб-агентов), DAG-задачи, файловые замки и обход узлов пунктирными связями.
- **До 70% экономии токенов**: переключаемые профили инструментов MCP (`all`, `code`, `swarm`, `desktop`, `cad`).
- **12 языков интерфейса**: EN, RU, UK, DE, FR, ES, PT-BR, PL, TR, ZH-CN, JA, KO (+ автовыбор по системе) в панели, трее и установщике.
- **5 режимов туннеля**: `cloudflared`, `ngrok`, свой WebSocket `relay` (Render/Docker/VPS), именованный Cloudflare Tunnel и локальный режим.

**Попробовать:** [исходный код](https://github.com/GhosTnever-lkm/ncodex) · [релиз v2.0.0](https://github.com/GhosTnever-lkm/ncodex/releases/tag/v2.0.0) · [скачать Windows `.exe`](https://github.com/GhosTnever-lkm/ncodex/releases/download/v2.0.0/Ncodex-Setup-2.0.0-x64.exe) · [Linux `.tar.gz`](https://github.com/GhosTnever-lkm/ncodex/releases/download/v2.0.0/ncodex-2.0.0-linux.tar.gz) · [macOS `.tar.gz`](https://github.com/GhosTnever-lkm/ncodex/releases/download/v2.0.0/ncodex-2.0.0-macos.tar.gz) · [SHA-256](https://github.com/GhosTnever-lkm/ncodex/releases/download/v2.0.0/SHA256SUMS.txt)

<p align="center">
  <a href="https://github.com/GhosTnever-lkm/ncodex"><img src="https://raw.githubusercontent.com/GhosTnever-lkm/ncodex/main/docs/images/swarm-ru.png" alt="Командный центр Роя Ncodex v2.0.0" width="760"></a>
</p>

---

## Другие проекты · ModRelease Studio и QA для модов Paradox

Проверь папку или ZIP мода до публикации. Сканер **ModRelease Studio** выявляет проблемы упаковки, метаданных, локализации и известные шаблоны секретов; сравнивает сборки и формирует отчёт для исправления находок.

**Попробовать:** [страница проекта](https://ghostnever-lkm.github.io/modrelease-studio/) · [исходный код](https://github.com/GhosTnever-lkm/modrelease-studio) · [релиз v0.3.92](https://github.com/GhosTnever-lkm/modrelease-studio/releases/tag/v0.3.92) · [скачать ZIP](https://github.com/GhosTnever-lkm/modrelease-studio/releases/download/v0.3.92/ModRelease-Studio-v0.3.92.zip) · [SHA-256](https://github.com/GhosTnever-lkm/modrelease-studio/releases/download/v0.3.92/ModRelease-Studio-v0.3.92.zip.sha256)

<p align="center">
  <a href="https://ghostnever-lkm.github.io/modrelease-studio/"><img src="https://raw.githubusercontent.com/GhosTnever-lkm/modrelease-studio/v0.3.92/docs/demo.png" alt="Пример отчёта ModRelease Studio с результатами проверки мода" width="760"></a>
</p>

### Быстрый старт (ModRelease Studio)

```bash
python -m pip install "modrelease-studio @ git+https://github.com/GhosTnever-lkm/modrelease-studio.git@v0.3.92"
modrelease scan ./my-mod --md-out report.md --json-out report.json
```

## Связанные инструменты

| Инструмент | Для чего нужен | Код и версия |
|:--|:--|:--|
| **ModRelease Gate** | Запускает проверку в GitHub Actions, показывает находки в журнале и сохраняет отчёты как артефакты workflow. | [Код](https://github.com/GhosTnever-lkm/modrelease-studio-action) · [v1.0.73](https://github.com/GhosTnever-lkm/modrelease-studio-action/releases/tag/v1.0.73) |
| **Paradox Mod Quality Gate** | Объединяет проверки ModRelease Studio и Paradox Mod Workbench в единый preflight для модов Paradox. | [Код](https://github.com/GhosTnever-lkm/paradox-mod-quality-gate) · [v1.0.79](https://github.com/GhosTnever-lkm/paradox-mod-quality-gate/releases/tag/v1.0.79) |
| **Paradox Mod Workbench** | Локально исследует конфликты и зависимости модпака, таблицы локализации и Clausewitz-скрипты; экспортирует текстовые, JSON и SARIF-отчёты. | [Код](https://github.com/GhosTnever-lkm/paradox-mod-workbench) · [v0.2.14](https://github.com/GhosTnever-lkm/paradox-mod-workbench/releases/tag/v0.2.14) |

## Как связаны QA-проекты

```text
ModRelease Studio → ModRelease Gate в GitHub Actions
        └──────────→ Paradox Mod Quality Gate
                         └── ModRelease Studio + Paradox Mod Workbench
```

## Проверка изменений (CI)

- [CI Ncodex](https://github.com/GhosTnever-lkm/ncodex/actions/workflows/ci.yml)
- [CI ModRelease Studio](https://github.com/GhosTnever-lkm/modrelease-studio/actions/workflows/preflight.yml)
- [CI ModRelease Gate](https://github.com/GhosTnever-lkm/modrelease-studio-action/actions/workflows/ci.yml)
- [CI Paradox Mod Quality Gate](https://github.com/GhosTnever-lkm/paradox-mod-quality-gate/actions/workflows/ci.yml)
- [CI Paradox Mod Workbench](https://github.com/GhosTnever-lkm/paradox-mod-workbench/actions/workflows/ci.yml)

Больше моих работ — в [репозиториях GitHub](https://github.com/GhosTnever-lkm?tab=repositories) и на [сайте-портфолио](https://ghostnever-lkm.github.io/).
