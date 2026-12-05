# 2. Architecture constraints

Constraints the repository sets on the design. They are fixed by the README, the code or the course.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Python 3 only | No version is pinned. The tracked `__pycache__` files hold CPython 3.14 bytecode, so 3.14 was used (inferred). `ARCHITECTURE.md` (Stack) |
| Standard library only | No package manifest and no requirements file exist. Every import is from the standard library. `README.md` line 5, `CLAUDE.md` (Rules), [ADR-0002](../04-adr/0002-python-standard-library-only.md) |
| Trello REST API, version 1, over HTTPS | All board data goes through `API = "https://api.trello.com/1"` in `trello_gantt_board.py`. |
| Trello rate limit | HTTP 429 is retried up to five times with waits of 2, 4, 6, 8 and 10 seconds. The scripts also sleep 0.1 to 0.15 s between calls. `trello_gantt_board.py` (`api`), `trello_phase_board.py`, `trello_phase_reorg_board.py` |
| Credentials | A key and a token are needed for every API call, including the chart's GET calls. `README.md` (Setup), [ADR-0007](../04-adr/0007-read-trello-credentials-from-env-file-and-environment.md) |
| Network | The board scripts and the chart script need network access. The generated HTML asks the browser to load a Google Fonts stylesheet. `trello_gantt_chart_template.py` lines 20 to 22 |
| No tests, lint or CI | No test files, lint configuration or workflow files exist in the repository. Repository file listing |
| Working directory | Output files and the CSV path are relative to the current working directory. `trello_sync_cards.py` (`CSV_PATH`), `trello_gantt_chart.py` (`--out`) |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Course schedule | Coursework runs 19 Aug to 14 Sep 2026. Consultations are on fixed dates. `README.md` (Timeline) |
| Schedule in a project management tool | The course requires the schedule in a real project management tool. `README.md` (introduction) |
| Solo build roadmap | The DEV and BL rows in the CSV are planned for one developer, with a work-in-progress limit of one. `sre_tasks_trello.csv` (Members column) |
| Public board | The Shasroy Bazaar board is public by choice. `README.md` (Boards) |

## Conventions

- Card keys have the form of a prefix (SRE, DEV or BL), a hyphen and a number, at the start of the
  card name. The scripts match the key with the regular expression `^([A-Za-z]+-\d+)`.
- Builders are create-only. Re-running a builder makes a second board.
- Run `--dry-run` before a real run.
- Scripts print progress to standard output. They do not use a logging library.
- The local env file is never committed. The README says it is git-ignored. See
  [11. Risks and technical debt](11-risks-and-technical-debt.md), item R-01, for the gap.

**Evidence:** `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, `trello_gantt_board.py`, `.gitignore`,
`sre_tasks_trello.csv`, the file listing (`git ls-files`).
