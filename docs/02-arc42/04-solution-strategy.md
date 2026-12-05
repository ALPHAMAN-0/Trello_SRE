# 4. Solution strategy

The system is a set of small scripts. Each script does one job against Trello, and they share one
helper module. The table lists the main choices and links each one to its ADR.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| The course needs the schedule in a real project tool | Trello boards are where the schedule lives. The CSV is a manual fallback. | [ADR-0003](../04-adr/0003-trello-as-schedule-store.md) |
| Setup must need no install step | Python 3 with the standard library only | [ADR-0002](../04-adr/0002-python-standard-library-only.md) |
| Retry and credential handling in one place | One shared helper module, `trello_gantt_board.py`, holds the API client and env loader | [ADR-0004](../04-adr/0004-shared-trello-api-helper-module.md) |
| Avoid accidental overwrites | Builders are create-only, with `--dry-run`. Sync adds only missing keys. | [ADR-0005](../04-adr/0005-create-only-builders-with-dry-run.md) |
| A chart that never changes the board | Read-only GET calls, one JSON payload, and a static HTML file from a Python string template | [ADR-0006](../04-adr/0006-static-html-gantt-from-readonly-trello-data.md) |
| Credentials stay out of the code | Key and token come from a local env file or from environment variables | [ADR-0007](../04-adr/0007-read-trello-credentials-from-env-file-and-environment.md) |
| Decisions are recorded | MADR records in `docs/04-adr/` | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) |
| Layout | Flat repository: one folder, scripts in the root, no packages (inferred) | Not applicable: too small for an ADR |

## How the quality goals are met

- **Safe re-runs (priority 1):** dry-run before every write, a read-only chart script, and key-based
  duplicate checks in the sync script.
- **No install step (priority 2):** the standard library only, and no build step.
- **Credentials stay local (priority 3):** the loader reads a local file and environment variables.
  The `.gitignore` gap is recorded as R-01.
- **Readable output (priority 4):** the chart has a table view and A4 pages.

## Decomposition and deployment

The decomposition is flat: a shared helper, four builder or sync scripts, one chart script with two
templates. Each script runs from the repository root on a developer machine. See
[arc42 §7](07-deployment-view.md).

## Known weak points

The task data is copied between the Python tables and the CSV file, and the copies disagree on some
card keys. The strategy does not yet keep one source. See
[11. Risks and technical debt](11-risks-and-technical-debt.md), items R-02 and R-03.

**Evidence:** `trello_gantt_board.py`, `trello_sync_cards.py`, `trello_gantt_chart.py`, `README.md`,
`sre_tasks_trello.csv`.
