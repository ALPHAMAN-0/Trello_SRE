# 5. Building block view

## Level 1: whole system

The system is a set of Python scripts in the repository root, one helper module and one data file.
The [C4 Level 2 container diagram](../03-c4-model/02-container.md) shows the same blocks with their
technology, and the [C4 Level 3 component diagram](../03-c4-model/03-component.md) shows the parts
inside each container.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Shared helper module (Trello API Client, Env Loader, Gantt Mirror Builder) | Trello API call with HTTP 429 retry, env-file loader, date helpers, and the Gantt-mirror task table. Imported by four other scripts. | `trello_gantt_board.py` |
| Phase Board Builder | Creates the 6-list phase board with labels, checklists and due dates. | `trello_phase_board.py` |
| CSV Sync | Adds CSV rows missing from an existing board, matched by key. | `trello_sync_cards.py` |
| Phase Reorg Builder | Clones cards from the phase source board into an 8-phase board. Read-only on the source. | `trello_phase_reorg_board.py` |
| Board Reader and chart generator | Reads a board, builds one JSON payload, and writes the chart HTML. Read-only. | `trello_gantt_chart.py` |
| Screen Template | HTML, CSS and JavaScript for the on-screen chart. | `trello_gantt_chart_template.py` |
| A4 Template | HTML, CSS and JavaScript for the paginated A4 print layout. | `trello_gantt_chart_a4_template.py` |
| Task CSV File | The task table as CSV for Trello's built-in import. Hand-maintained. | `sre_tasks_trello.csv` |
| Env File | Holds the Trello key and token. Not in the repository. | (not in repository) |
| Trello REST API | External service: boards, lists, labels, cards, checklists and members. | (external) |

The phase board script does not read the CSV file. The CSV is a manual fallback only.

## Level 2: inside the important blocks

### Board scripts

The [C4 Level 3 Board Scripts section](../03-c4-model/03-component.md#board-scripts) lists the
components. The builders and the sync script import `api`, `iso` and `pretty` from the helper
module. The reorg script imports `api` and `iso`.

### Chart generator

The chart script runs in four steps:

| Step | Function | Responsibility |
|------|----------|----------------|
| 1 | `fetch_board` | GET the board, its lists and its cards from Trello. |
| 2 | `build_cards` | Parse keys, sprints, dates, milestone and high-risk flags, and the category bucket. Cards without a key are skipped and listed. |
| 3 | `build_payload` | Group the cards into tracks and sprints, with totals and date spans. |
| 4 | `render` or `render_a4` | Insert the JSON into the screen or the A4 template and return the HTML. |

The [C4 Level 3 Chart Generator section](../03-c4-model/03-component.md#chart-generator) shows the
templates. Source: `trello_gantt_chart.py`, `trello_gantt_chart_template.py`,
`trello_gantt_chart_a4_template.py`.

## Important interfaces

- **Helper API:** `api(method, path, **params)`, `iso(date, hour)`, `pretty(date)` in
  `trello_gantt_board.py`. Every script that calls Trello uses `api`.
- **Chart payload:** one JSON object, embedded in the HTML inside a script block.
- **CSV columns:** `Card Name`, `List`, `Description`, `Labels`, `Start Date`, `Due Date`, `Members`.

**Evidence:** `trello_gantt_board.py`, `trello_phase_board.py`, `trello_sync_cards.py`,
`trello_phase_reorg_board.py`, `trello_gantt_chart.py`, `trello_gantt_chart_template.py`,
`trello_gantt_chart_a4_template.py`, `sre_tasks_trello.csv`.
