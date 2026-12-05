# 4. Solution strategy

The system is a set of small scripts. Each script does one job against Trello. They share
one helper module. The strategy below lists the main choices and links each to its ADR.

| Area | Choice | Why | ADR |
|------|--------|-----|-----|
| Language and libraries | Python 3, standard library only | No install step for the team | [ADR-0002](../adr/0002-python-standard-library-only.md) |
| Schedule store | Trello boards are the place where the schedule lives. The CSV is a manual fallback. | The course requires a real project tool | [ADR-0003](../adr/0003-trello-as-schedule-store.md) |
| Shared API layer | One helper module (`trello_gantt_board.py`) holds the API calls and env loader. Every other script imports it. | One place for retry and credentials | [ADR-0004](../adr/0004-shared-trello-api-helper-module.md) |
| Write behaviour | Builders are create-only with a dry-run. Sync adds only missing keys. | Avoids overwrites and accidental edits | [ADR-0005](../adr/0005-create-only-builders-with-dry-run.md) |
| Visualisation | Read-only GET calls, one JSON payload, and a static HTML file built from a Python string template | Opens in a browser with no server | [ADR-0006](../adr/0006-static-html-gantt-from-readonly-trello-data.md) |
| Layout | Flat repo: one folder, scripts in the root, no packages (inferred) | Only seven small files | Not applicable: too small for an ADR |

## Quality approach

- Safety comes first: dry-run, read-only chart, and key-based duplicate checks.
- Keep the code simple: one shared module, no framework, no build step.
- Keep the data in one place per script. The data is still copied between scripts
  and the CSV. See [11. Risks and technical debt](11-risks-and-technical-debt.md), item R-02.
