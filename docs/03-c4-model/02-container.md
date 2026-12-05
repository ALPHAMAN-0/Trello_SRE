# C4 Level 2: Container, Trello SRE Tools

This diagram zooms into the system box. It shows the two command-line containers, the data files
they read and write, and the external systems they reach. It is for technical readers.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]"])
    subgraph boundary ["Trello SRE Tools [Software System]"]
        boards["<b>Board Scripts</b><br/>[Container: Python 3 CLI]<br/>Create the Gantt mirror and phase boards, sync CSV rows, clone cards into SDLC phases"]
        chart["<b>Chart Generator</b><br/>[Container: Python 3 CLI]<br/>Reads a board and writes the Gantt chart HTML"]
        csv[("<b>Task CSV File</b><br/>[Container: CSV file]<br/>Task rows for the sync script and the manual import")]
        env[("<b>Env File</b><br/>[Container: dotenv file]<br/>Holds the Trello key and token (not in the repo)")]
        html[("<b>Chart HTML File</b><br/>[Container: static HTML]<br/>Self-contained Gantt chart with embedded JSON")]
    end
    trello["<b>Trello REST API</b><br/>[External System]<br/>Board data store"]
    csvimp["<b>Trello CSV Import</b><br/>[External System]<br/>Manual import fallback"]
    browser["<b>Web Browser</b><br/>[External System]"]
    fonts["<b>Google Fonts</b><br/>[External System]"]

    dev -->|"Runs with or without --dry-run<br/>[CLI]"| boards
    dev -->|"Runs to refresh the chart<br/>[CLI]"| chart
    dev -->|"Imports by hand<br/>[Trello web UI]"| csvimp
    dev -->|"Opens<br/>[file]"| html
    boards -->|"Creates boards, lists, labels, cards and checklists; GETs for sync and reorg<br/>[HTTPS, JSON]"| trello
    boards -->|"Reads KEY and TOKEN from<br/>[file read]"| env
    boards -->|"Reads task rows for sync from<br/>[CSV]"| csv
    chart -->|"GETs board, lists and cards<br/>[HTTPS, JSON]"| trello
    chart -->|"Reads KEY and TOKEN from<br/>[file read]"| env
    chart -->|"Writes the page to<br/>[file write]"| html
    browser -->|"Requests font stylesheet<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class boards,chart,csv,env,html c4container
    class trello,csvimp,browser,fonts c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Board Scripts | Container | Python 3, stdlib (`urllib`, `json`, `csv`, `argparse`) | Three scripts (phase board builder, CSV sync, phase reorg) plus the Gantt mirror builder, which also holds the shared API client and env loader |
| Chart Generator | Container | Python 3, stdlib | Reads the Shasroy Bazaar board and writes one HTML page, screen or A4 layout |
| Task CSV File | Container (data) | CSV, hand-maintained | The same tasks as the Python task tables, for Trello's CSV import and the sync script |
| Env File | Container (data) | `NAME = value` text file at the repo root | Trello key and token. The README says it is git-ignored, but `.gitignore` has no entry for it (see RTM NFR-03) |
| Chart HTML File | Container (data) | Static HTML with inline CSS and JavaScript | The chart. Re-created on each run |
| Trello REST API | External system | HTTPS, JSON, API v1 | Stores all board data |
| Trello CSV Import | External system | Trello web UI | Manual route for the CSV file |
| Web Browser | External system | Any modern browser (inferred) | Shows the chart |
| Google Fonts | External system | HTTPS | Font files for the chart |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Board Scripts | Runs the builders, the sync and the reorg | CLI |
| Developer | Chart Generator | Refreshes the chart | CLI |
| Board Scripts | Trello REST API | Writes boards, lists, labels, cards and checklists. Sync and reorg also read | HTTPS, JSON |
| Board Scripts | Env File | Reads the key and token | File read |
| Board Scripts | Task CSV File | Reads rows for the sync script | File read |
| Chart Generator | Trello REST API | Reads board, lists and cards, GET only | HTTPS, JSON |
| Chart Generator | Env File | Reads the key and token through the shared helper | File read |
| Chart Generator | Chart HTML File | Writes one page | File write |
| Web Browser | Google Fonts | Loads fonts | HTTPS |

**Evidence:** `trello_phase_board.py`, `trello_gantt_board.py`, `trello_sync_cards.py`,
`trello_phase_reorg_board.py`, `trello_gantt_chart.py`, `trello_gantt_chart_template.py`,
`trello_gantt_chart_a4_template.py`, `sre_tasks_trello.csv`, `.gitignore`.
