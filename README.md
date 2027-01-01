# AI-Council

[Русская документация](#русская-документация) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Release readiness](docs/RELEASE_READINESS.md)

AI-Council is an experimental engineering toolkit for maintaining Android and Flutter projects with coding agents and reproducible quality checks. It is intended for independent developers who need small, reviewable changes and evidence rather than unverified claims about builds or agent output.

## What works today

| Component | Purpose | Current boundary |
| --- | --- | --- |
| Agent skills and router | Select recon, design, test and diff workflows in supported hosts | Instructions, not a running service |
| Reference QA CLI | Compare same-size PNG screenshots against approved references; produce JSON, overlay and diff | Does not capture screenshots or run an Android app |
| Programmer, arabist and tester profiles | Define explicit handoff and review responsibilities | Profiles do not create independent processes |
| Review-only cloud pilot | Process owner-authored issues and produce drafts with human review | Disabled by default; enabling it incurs separate API usage |

The tool is under development. It does not automatically ship APKs, measure device FPS, launch Codex tasks or merge code. Experimental pull requests are not available in the default branch until reviewed and merged.

## Quick start (local, no API key)

Requirements: Python 3.11, Git, and the dependencies listed in the requirements file.

```bash
git clone https://github.com/Xalidmuslim/AI-Council.git
cd AI-Council
python3 -m pip install -r requirements-visual-qa.txt
python3 -m unittest discover -s tests -v
```

The Python tests cover local helpers and configuration contracts. No billable model API calls are needed.

### Check a screenshot

Provide two same-resolution PNGs from the same screen state: an approved reference and a real screenshot. Run:

```bash
python3 tools/reference_qa.py reference.png actual.png --out-dir visual-qa-report
```

Inspect `report.json`, `summary.md`, `diff.png` and `overlay.png`. Exit code 0 means the configured pixel threshold was met, 1 means differences exceeded it, and 2 means invalid inputs or an input dimension mismatch. See [visual QA details](VISUAL_QA.md) for tolerances, masks and device capture constraints.

### Use the agent instructions

Open this repository in a host that supports project-local agent skills. Read [AGENTS.md](AGENTS.md), then copy only the needed instructions and skills to the authorized target repository, retaining third-party license notices. Codex and Claude Code use separate skill directories. Always read the target project's own instructions before changing code.

For a real maintenance task, record the target repo, exact source commit, permitted paths, actual test commands and results. Submit a draft PR for human review. See the [Android playbook](ANDROID_PLAYBOOK.md) and [agent protocol](docs/AGENT_PROTOCOL.md).

## Licensing and status

Original AI-Council contributions are licensed under the [MIT License](LICENSE). Imported Replica Skill material retains its own MIT license and original attribution in [LICENSE-REPLICA-SKILL](LICENSE-REPLICA-SKILL) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Retain the applicable copyright and permission notices when redistributing either component. Third-party dependencies retain their respective licenses.

No stable release is claimed. See the [release checklist](docs/RELEASE_READINESS.md) for the current gate.

---

## Русская документация

### AI-Council — автоматический выбор навыков

В этом репозитории установлены 11 навыков **Replica Skill** и `ai-council-router`: автономного ввода команд `/replica-*` больше не требуется **в поддерживаемой среде агента, открывшего этот проект**.

- В Codex: инструкции `AGENTS.md` и навыки в `.agents/skills/`.
- В Claude Code: инструкции `CLAUDE.md` и навыки в `.claude/skills/`.
- При исправлении ошибки выбираются recon, test, targeted build и diff; при редизайне — recon/design/diff; при лаге — анализ и измерение реальных кадров на Android.
- `ANDROID_PLAYBOOK.md` запрещает без причины менять Kotlin/Jetpack Compose или Flutter, удалять данные, книги, перевод, ранее принятый дизайн и оптимизации.
- Навыки автоматически подбираются **только в средах, способных читать файлы этого проекта**. Они не устанавливаются в ChatGPT и другие репозитории автоматически.

## Список 11 навыков

`replica-recon`, `replica-architect`, `replica-design`, `replica-build`, `replica-backend`, `replica-test`, `replica-diff`, `replica-entrepreneur`, `replica-brand`, `replica-launch`, `replica-deploy`.

## Проверка

```bash
python3 -m unittest discover -s tests -v
```

Результаты CI проверяют инструкции/утилиты. Они не доказывают производительность реального Android-приложения.

## Лицензия и источник

Собственные разработки AI-Council распространяются под [лицензией MIT](LICENSE). Лицензии сторонних компонентов и уведомления об авторстве сохраняются отдельно.

Набор адаптирован из [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill), коммит `77c9436fb3d18c3d58169efb8caf4fe906b0dc51`, лицензия MIT. См. `THIRD_PARTY_NOTICES.md` и `LICENSE-REPLICA-SKILL`.

Для других приложений на GitHub навыки надо импортировать в каждый репозиторий или установить глобально в локальной среде агента: файлы AI-Council не включают себя во всех других проектах.

## Три роли: программист, арабист, тестировщик

Подготовлены профили в [.github/agents](.github/agents), единый
[протокол передачи задач](docs/AGENT_PROTOCOL.md) и
[инструкция запуска в ChatGPT Work](docs/CHATGPT_WORK_START.md).

Это конфигурация, **не** три уже работающих автономных процесса.
Поддерживаемые GitHub Copilot custom agents могут использовать профили
`.agent.md`; для ChatGPT Work надо явно открыть инструкции и
уполномоченные репозитории. Для разработки/запуска команд применяйте Codex.
Изменения делаются в отдельных ветках и проходят review, без auto-merge.

## Cloud agent (пилот, по умолчанию выключен)

Подготовлен [ежедневный исполнитель GitHub Actions](.github/workflows/cloud-agent.yml),
[инструкция подключения с телефона](docs/CLOUD_AUTOMATION.md) и
[тестовая задача №4](https://github.com/Xalidmuslim/AI-Council/issues/4).
Пилот формирует черновики и независимую проверку, не изменяет код и
не расходует API без явного включения. Полный автономный выпуск APK,
массовые переводы и генерация изображений пока не подключены.
