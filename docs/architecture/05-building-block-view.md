# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    phase["Phase board builder"] -->|"imports api iso pretty"| helper["Shared helper module"]
    sync["CSV sync script"] -->|"imports api iso"| helper
    reorg["Phase reorg script"] -->|"imports api iso"| helper
    chart["Gantt chart script"] -->|"imports api"| helper
    chart -->|"renders with"| tplscreen["Screen chart template"]
    chart -->|"renders with"| tplA4["A4 chart template"]
    sync -->|"reads rows"| csv["Task CSV file"]
    helper -->|"loads key and token"| envfile["Local env file"]
    helper -->|"HTTPS calls"| api["Trello REST API"]
```

Note: the phase board script does not read the CSV. The CSV is a manual fallback only.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Shared helper module | Trello API call with 429 retry, env-file loader, date and label helpers, and the Gantt-mirror task table. Imported by four scripts. | `trello_gantt_board.py` |
| Phase board builder | Creates the 6-list phase board with labels, checklists and due dates. | `trello_phase_board.py` |
| CSV sync script | Adds CSV rows missing from an existing board, matched by key. | `trello_sync_cards.py` |
| Phase reorg script | Clones cards from the Shasroy Bazaar source board into an 8-phase board. Read-only on the source. | `trello_phase_reorg_board.py` |
| Gantt chart script | Reads a board, builds one JSON payload, writes the chart HTML. Read-only. | `trello_gantt_chart.py` |
| Screen chart template | HTML, CSS and JavaScript for the on-screen chart. | `trello_gantt_chart_template.py` |
| A4 chart template | HTML, CSS and JavaScript for the paginated A4 print layout. | `trello_gantt_chart_a4_template.py` |
| Task CSV file | The task table as a CSV for Trello's built-in import. Hand-maintained. | `sre_tasks_trello.csv` |
| Local env file | Holds the Trello key and token. Not in the repo. | (not in repo) |
| Trello REST API | External service. Boards, lists, labels, cards, checklists, members. | (external) |

## Level 2: Gantt chart script

The chart script has the largest data pipeline. Its functions run in this order.

```mermaid
flowchart LR
    fetch["fetch_board"] --> shape["build_cards"]
    shape --> payload["build_payload"]
    payload --> render["render or render_a4"]
    render --> out["Output HTML file"]
```

| Step | Function | Responsibility |
|------|----------|----------------|
| 1 | `fetch_board` | GET board, lists and cards from Trello. |
| 2 | `build_cards` | Parse KEY-NN keys, tracks, sprints, dates, milestone and high-risk flags, and category bucket. Cards with no key are skipped and listed. |
| 3 | `build_payload` | Group the cards into the course and build tracks, with totals and date spans. |
| 4 | `render` and `render_a4` | Put the JSON into the template string and return the HTML. |

Source: `trello_gantt_chart.py`, `trello_gantt_chart_template.py`, `trello_gantt_chart_a4_template.py`.
