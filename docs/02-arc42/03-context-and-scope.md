# 3. Context and scope

This section shows who uses the system and what crosses its boundary. The diagram is in
[C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

| Actor | What they do with the system |
|-------|------------------------------|
| Developer | Runs the scripts to create boards, sync CSV rows and render the chart. The Developer role is the only one that runs code. |
| Course team | Works from the Trello boards day to day and moves cards between lists. Uses Trello directly. |
| Course project manager | Reads the boards and the chart, and reviews drafts. Uses Trello directly. |
| Public reader | Opens the public Shasroy Bazaar board in Trello. |

Inputs are the task data typed into the scripts (the `TASKS` and `CARDS` tables), the CSV file and
the env file. Outputs are Trello boards and one generated HTML file for the chart.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Trello REST API, version 1 | HTTPS, JSON. Key and token in the query string | Outbound HTTPS from the scripts |
| Env file | `NAME = value` lines. Names: `TRELLO_KEY`, `TRELLO_SECRET`, `TRELLO_TOKEN` | Local file read at import |
| Task CSV file | CSV with the header `Card Name, List, Description, Labels, Start Date, Due Date, Members` | Local file read by the sync script |
| Generated chart HTML | Self-contained HTML with embedded JSON | Local file, opened in a browser |
| Google Fonts | HTTPS stylesheet | Requested by the browser when the chart opens |
| Trello CSV import | Trello built-in import of the CSV file | Manual step in the Trello web UI, a fallback if the API route fails |

The `TRELLO_SECRET` variable is loaded with the others but no code reads it.

## Scope

In scope:

- The seven Python scripts in the repository root (`trello_gantt_board.py`, `trello_phase_board.py`,
  `trello_sync_cards.py`, `trello_phase_reorg_board.py`, `trello_gantt_chart.py`, and the two
  chart templates).
- The CSV task list and the generated chart HTML.

Out of scope:

- The Shasroy Bazaar product itself. The CSV describes a planned app (DEV-01 to DEV-66 and BL-01
  to BL-05, with a Spring Boot and Angular stack). That app is not in this repository. Its tasks
  exist only as Trello cards and CSV rows.
- The project documents in the `Project/` folder (Word, PDF and photos). They were not parsed.

**Evidence:** `trello_gantt_board.py` (`API`, `load_env`), `trello_sync_cards.py` (`CSV_PATH`),
`sre_tasks_trello.csv` (header), `README.md` (Files, Visualize), `trello_gantt_chart_template.py`.
