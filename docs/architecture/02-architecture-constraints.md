# 2. Architecture constraints

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Python 3 only | No version is pinned. The `__pycache__` folder holds CPython 3.14 bytecode, so 3.14 was used (inferred). | [ARCHITECTURE.md](../../ARCHITECTURE.md) Stack |
| Standard library only | No package manifest and no requirements file exist. Imports are stdlib only. | [README.md](../../README.md) line 5, [CLAUDE.md](../../CLAUDE.md) Rules |
| Trello REST API | All board data goes through the Trello REST API, version 1, over HTTPS. | `trello_gantt_board.py` (API constant and api helper) |
| Trello rate limit | HTTP 429 is retried with back-off. The scripts also sleep 0.1 to 0.15 s between calls. | `trello_gantt_board.py`, `trello_phase_board.py` |
| Credentials | Key and token are needed for every API call. The chart script needs them too, for GET calls. | [README.md](../../README.md) Setup |
| Network | The four board scripts and the chart script need network access. The generated HTML loads a Google Fonts stylesheet when a browser opens it. | `trello_gantt_chart_template.py` lines 20 to 22 |
| No tests or CI | No test files, lint config or CI workflow exist in the repo. | Repo file listing |
| Working directory | Output files and the CSV path are relative to the current working directory. | `trello_sync_cards.py`, `trello_gantt_chart.py` |

## Organisational constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Course schedule | Coursework runs 19 Aug to 14 Sep 2026. Consultations are on fixed dates. | [README.md](../../README.md) Timeline |
| Schedule in a PM tool | The course requires the schedule in a real project management tool. | [README.md](../../README.md) introduction |
| Solo build roadmap | The DEV and BL rows in the CSV are owned by one developer, with a work-in-progress limit of one. | `sre_tasks_trello.csv` Owner column |
| Public board | The Shasroy Bazaar board is public by choice. | [README.md](../../README.md) Boards table |

## Conventions

- Card keys follow the form of a prefix (SRE, DEV or BL), a hyphen and a number. The
  scripts match the key with a regular expression at the start of the card name.
- Scripts are create-only. Re-running a builder makes a second board.
- Run `--dry-run` before a real run.
- Never commit the local env file. The README says it is git-ignored. See
  [11. Risks and technical debt](11-risks-and-technical-debt.md), item R-01, for the gap.
