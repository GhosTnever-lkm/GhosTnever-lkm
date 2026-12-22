<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="GhosTnever — Local-first AI tools, MCP bridges and Release QA" src="./assets/banner-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/GhosTnever-lkm/ncodex"><img src="https://img.shields.io/badge/⚡_Flagship-Ncodex_v2.2.0-4f8cff?style=for-the-badge" alt="Flagship: Ncodex v2.2.0"></a>
  <a href="https://ghostnever-lkm.github.io/"><img src="https://img.shields.io/badge/🌐_Portfolio-ghostnever--lkm.github.io-0d9488?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://github.com/GhosTnever-lkm?tab=repositories"><img src="https://img.shields.io/badge/Public_Repos-75-6366f1?style=for-the-badge" alt="75 public repos"></a>
</p>

<p align="center">
  <strong>Делаю практичные локальные инструменты без лишних зависимостей:</strong><br>
  MCP-мосты для ИИ-агентов, нативные утилиты на Rust/Python, QA-сканеры и проверки для GitHub Actions.
</p>

---

## ⚡ Главный проект · [Ncodex v2.2.0](https://github.com/GhosTnever-lkm/ncodex)

<p>
  <a href="https://github.com/GhosTnever-lkm/ncodex/releases/latest"><img src="https://img.shields.io/github/v/release/GhosTnever-lkm/ncodex?style=flat-square&label=release&color=34d399" alt="Ncodex Release"></a>
  <a href="https://github.com/GhosTnever-lkm/ncodex/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/GhosTnever-lkm/ncodex/ci.yml?style=flat-square&label=CI" alt="Ncodex CI"></a>
  <a href="https://github.com/GhosTnever-lkm/ncodex/blob/main/LICENSE"><img src="https://img.shields.io/github/license/GhosTnever-lkm/ncodex?style=flat-square&color=3b82f6" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux%20%7C%20macOS-6366f1?style=flat-square" alt="Platforms">
  <img src="https://img.shields.io/badge/i18n-12%20languages-f59e0b?style=flat-square" alt="12 languages">
</p>

Универсальный мост **Custom MCP**, который подключает **ChatGPT, Claude, Gemini, Notion AI и Cursor** напрямую к компьютеру. Ядро написано на чистой стандартной библиотеке **Python 3.10+** (`0` pip-пакетов), а для Windows собирается единый установщик (`14.67 МБ`) с встроенным Python 3.12, нативным окном **Rust/WebView2** (`600 КБ`, синхронизация темы DWM) и **Skydive Overlay 2.0** (`291 КБ`). Пресеты **Antigravity / Codex / Claude**, палитра `Ctrl+K` и офлайн-просмотрщик **Sculta 3D Studio** (`.stl`/`.obj`/`.glb`).

<table>
  <tr>
    <td width="50%"><strong>🐝 Рой 2.0 (Command Center)</strong><br>Командир, Исполнители и пул read-only суб-агентов, DAG-задачи, файловые замки и обход узлов связями.</td>
    <td width="50%"><strong>📉 До −70% токенов на шаг</strong><br>Профили инструментов MCP (<code>all</code>, <code>code</code>, <code>swarm</code>, <code>desktop</code>, <code>cad</code>) и умное сжатие логов.</td>
  </tr>
  <tr>
    <td width="50%"><strong>🌐 12 языков из коробки</strong><br>EN, RU, UK, DE, FR, ES, PT-BR, PL, TR, ZH-CN, JA, KO (+ Auto) в UI, Настройках, трее и установщике.</td>
    <td width="50%"><strong>🔒 5 режимов туннеля + приватность</strong><br><code>cloudflared</code>, <code>ngrok</code>, свой WSS <code>relay</code>, локальный режим. Панель строго на <code>127.0.0.1</code>, без телеметрии.</td>
  </tr>
</table>

<p align="center">
  <a href="https://github.com/GhosTnever-lkm/ncodex"><img src="https://raw.githubusercontent.com/GhosTnever-lkm/ncodex/main/docs/images/ncodex-demo.gif" alt="Ncodex v2.2.0 — Live Demo (Swarm 2.0, Settings, 3D Web)" width="780"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/GhosTnever-lkm/ncodex/main/docs/images/settings-connect.png" alt="Ncodex Settings and 12-language selector" width="384">
  <img src="https://raw.githubusercontent.com/GhosTnever-lkm/ncodex/main/docs/images/web3d.png" alt="Ncodex 3D Tool Web" width="384">
</p>

<p align="center">
  <a href="https://github.com/GhosTnever-lkm/ncodex/releases/download/v2.2.0/Ncodex-Setup-2.2.0-x64.exe"><img src="https://img.shields.io/badge/⬇_Windows_EXE-14.67_MB-2563eb?style=for-the-badge" alt="Download Windows EXE"></a>
  <a href="https://github.com/GhosTnever-lkm/ncodex/releases/download/v2.2.0/ncodex-2.2.0-linux.tar.gz"><img src="https://img.shields.io/badge/⬇_Linux-tar.gz-0f766e?style=for-the-badge" alt="Download Linux"></a>
  <a href="https://github.com/GhosTnever-lkm/ncodex/releases/download/v2.2.0/ncodex-2.2.0-macos.tar.gz"><img src="https://img.shields.io/badge/⬇_macOS-tar.gz-334155?style=for-the-badge" alt="Download macOS"></a>
  <a href="https://github.com/GhosTnever-lkm/ncodex/releases/download/v2.2.0/SHA256SUMS.txt"><img src="https://img.shields.io/badge/SHA--256-checksums-475569?style=for-the-badge" alt="SHA-256"></a>
</p>

---

## 🗂 Направления и избранные проекты

### 1. AI, MCP и разработка
| Проект | Описание |
|:--|:--|
| **[ncodex](https://github.com/GhosTnever-lkm/ncodex)** | Флагманский MCP-мост (Windows/Linux/macOS), Рой 2.0, 12 языков, Rust-оболочка и оверлей |
| **[release-checklist](https://github.com/GhosTnever-lkm/release-checklist)** | Проверки готовности к релизу с опорой на доказательства |
| **[ci-failure-guide](https://github.com/GhosTnever-lkm/ci-failure-guide)** | Разбор падений CI/сборок/тестов с практическими шагами исправления |
| **[repo-onboarding](https://github.com/GhosTnever-lkm/repo-onboarding)** | Архитектурные обзоры незнакомых репозиториев |

### 2. QA-экосистема для игровых модов
| Проект | Описание |
|:--|:--|
| **[modrelease-studio](https://github.com/GhosTnever-lkm/modrelease-studio)** | Локальный preflight-сканер модов и ZIP-архивов перед публикацией |
| **[modrelease-studio-action](https://github.com/GhosTnever-lkm/modrelease-studio-action)** | GitHub Action для автоматической проверки модов в CI |
| **[paradox-mod-quality-gate](https://github.com/GhosTnever-lkm/paradox-mod-quality-gate)** | Единый quality gate для модов Paradox (`ModRelease Studio` + `Workbench`) |
| **[paradox-mod-workbench](https://github.com/GhosTnever-lkm/paradox-mod-workbench)** | Анализ конфликтов, зависимостей, локализации и Clausewitz-скриптов (JSON/SARIF) |
| **[mod-threat-lens](https://github.com/GhosTnever-lkm/mod-threat-lens)** | Локальный эвристический анализ безопасности игровых модов и архивов |
| **[bugbundle](https://github.com/GhosTnever-lkm/bugbundle)** | Генератор баг-репортов в браузере с автоочисткой секретов и путей |
| **[clausewitz-loc-guard](https://github.com/GhosTnever-lkm/clausewitz-loc-guard)** | Проверка локализации модов Clausewitz (ключи, дубли, `§Y/§!`, BOM) |

### 3. Офлайн-утилиты безопасности, Git и Windows
| Проект | Описание |
|:--|:--|
| **[aegisscan-av](https://github.com/GhosTnever-lkm/aegisscan-av)** | Локальный triage-сканер файлов и ZIP-архивов |
| **[workflowguard](https://github.com/GhosTnever-lkm/workflowguard)** | Офлайн-аудит безопасности GitHub Actions workflows |
| **[dockerfile-lint](https://github.com/GhosTnever-lkm/dockerfile-lint)** · **[dotenv-check](https://github.com/GhosTnever-lkm/dotenv-check)** | Проверки гигиены `Dockerfile` и `.env` (без вывода секретов, Python stdlib) |
| **[todo-scan](https://github.com/GhosTnever-lkm/todo-scan)** · **[commitcraft](https://github.com/GhosTnever-lkm/commitcraft)** | Контроль `TODO/FIXME` в CI и генерация читаемых changelog из Git |
| **[csv-merge-review](https://github.com/GhosTnever-lkm/csv-merge-review)** · **[sqlite-schema-lens](https://github.com/GhosTnever-lkm/sqlite-schema-lens)** | Трёхсторонний merge CSV и сравнение схем SQLite |
| **[frameforge](https://github.com/GhosTnever-lkm/frameforge)** | Откатываемые настройки Windows-игр с бенчмарками времени кадра |

---

## 🛠 Стек

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
</p>

## ✅ Живой статус CI

| Репозиторий | CI | Последний релиз |
|:--|:--|:--|
| **[ncodex](https://github.com/GhosTnever-lkm/ncodex)** | [![CI](https://img.shields.io/github/actions/workflow/status/GhosTnever-lkm/ncodex/ci.yml?style=flat-square&label=CI)](https://github.com/GhosTnever-lkm/ncodex/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/GhosTnever-lkm/ncodex?style=flat-square&label=release)](https://github.com/GhosTnever-lkm/ncodex/releases/latest) |
| **[modrelease-studio](https://github.com/GhosTnever-lkm/modrelease-studio)** | [![CI](https://img.shields.io/github/actions/workflow/status/GhosTnever-lkm/modrelease-studio/preflight.yml?style=flat-square&label=CI)](https://github.com/GhosTnever-lkm/modrelease-studio/actions/workflows/preflight.yml) | [![Release](https://img.shields.io/github/v/release/GhosTnever-lkm/modrelease-studio?style=flat-square&label=release)](https://github.com/GhosTnever-lkm/modrelease-studio/releases/latest) |
| **[modrelease-studio-action](https://github.com/GhosTnever-lkm/modrelease-studio-action)** | [![CI](https://img.shields.io/github/actions/workflow/status/GhosTnever-lkm/modrelease-studio-action/ci.yml?style=flat-square&label=CI)](https://github.com/GhosTnever-lkm/modrelease-studio-action/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/GhosTnever-lkm/modrelease-studio-action?style=flat-square&label=release)](https://github.com/GhosTnever-lkm/modrelease-studio-action/releases/latest) |
| **[paradox-mod-quality-gate](https://github.com/GhosTnever-lkm/paradox-mod-quality-gate)** | [![CI](https://img.shields.io/github/actions/workflow/status/GhosTnever-lkm/paradox-mod-quality-gate/ci.yml?style=flat-square&label=CI)](https://github.com/GhosTnever-lkm/paradox-mod-quality-gate/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/GhosTnever-lkm/paradox-mod-quality-gate?style=flat-square&label=release)](https://github.com/GhosTnever-lkm/paradox-mod-quality-gate/releases/latest) |
| **[paradox-mod-workbench](https://github.com/GhosTnever-lkm/paradox-mod-workbench)** | [![CI](https://img.shields.io/github/actions/workflow/status/GhosTnever-lkm/paradox-mod-workbench/ci.yml?style=flat-square&label=CI)](https://github.com/GhosTnever-lkm/paradox-mod-workbench/actions/workflows/ci.yml) | [![Release](https://img.shields.io/github/v/release/GhosTnever-lkm/paradox-mod-workbench?style=flat-square&label=release)](https://github.com/GhosTnever-lkm/paradox-mod-workbench/releases/latest) |

<p align="center">
  <sub>Больше проектов — на <a href="https://ghostnever-lkm.github.io/">сайте-портфолио</a> и в списке <a href="https://github.com/GhosTnever-lkm?tab=repositories">всех 75 репозиториев</a>.</sub>
</p>
