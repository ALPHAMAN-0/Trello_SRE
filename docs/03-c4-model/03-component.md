# C4 Level 3: Component, the two command-line containers

This page zooms into the two Python containers from [Level 2](02-container.md). Both containers
have meaningful internal structure, so each has its own section. The task tables and card logic
are inside the scripts, not in separate modules.

## Board Scripts

The Gantt mirror builder is in `trello_gantt_board.py`. It holds the shared API client and the env
loader, and four other scripts import them. Importing that file runs the env loader.

```mermaid
flowchart TB
    subgraph boardBoundary ["Board Scripts [Container: Python 3 CLI]"]
        api["<b>Trello API Client</b><br/>[Component: Python functions api, iso, pretty]<br/>Calls Trello with retry on HTTP 429"]
        envl["<b>Env Loader</b><br/>[Component: load_env]<br/>Reads NAME = value lines; real variables win"]
        gantt["<b>Gantt Mirror Builder</b><br/>[Component: Python]<br/>Creates the 3-list board from the TASKS table"]
        phase["<b>Phase Board Builder</b><br/>[Component: Python]<br/>Creates the 6-list phase board with checklists"]
        sync["<b>CSV Sync</b><br/>[Component: Python]<br/>Adds CSV rows whose key is not on the board"]
        reorg["<b>Phase Reorg Builder</b><br/>[Component: Python]<br/>Clones cards into an 8-phase board"]
    end
    envf[("<b>Env File</b><br/>[Container: dotenv file]")]
    csv[("<b>Task CSV File</b><br/>[Container: CSV file]")]
    trello["<b>Trello REST API</b><br/>[External System]"]

    gantt -->|"Calls through"| api
    phase -->|"Calls through"| api
    sync -->|"Calls through"| api
    reorg -->|"Calls through"| api
    envl -->|"Reads NAME = value lines from"| envf
    api -->|"Reads KEY and TOKEN set by"| envl
    sync -->|"Reads rows from"| csv
    api -->|"HTTPS, JSON"| trello

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class envf,csv c4container
    class api,envl,gantt,phase,sync,reorg c4component
    class trello c4external
    style boardBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Trello API Client | Component | Python `urllib` | Sends each request with the key and token in the query string. Retries HTTP 429 up to five times. Turns other errors into `SystemExit` messages. Also `iso` (date to ISO timestamp) and `pretty` (date to "15 Sep 2026") | `trello_gantt_board.py` |
| Env Loader | Component | Python `os` | Reads `.env` at import time, fills only unset variables with `setdefault` | `trello_gantt_board.py` |
| Gantt Mirror Builder | Component | Python | Creates the 3-list board (Planned, In Progress, Done), 6 labels and 28 cards. Supports `--dry-run` and `--name` | `trello_gantt_board.py` |
| Phase Board Builder | Component | Python | Creates the 6-list workflow board, 8 labels, 29 cards with checklists and due dates. Supports `--dry-run` and `--name` | `trello_phase_board.py` |
| CSV Sync | Component | Python `csv`, `re` | Reads the board, then the CSV. Creates missing labels and cards whose key is not on the board. Hard-codes the board ID | `trello_sync_cards.py` |
| Phase Reorg Builder | Component | Python `re` | Reads every card of the Shasroy Bazaar phase source board and creates a new board grouped into 8 SDLC phases. Source is read only | `trello_phase_reorg_board.py` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Gantt Mirror Builder | Trello API Client | Creates boards, lists, labels, cards and members | Function call |
| Phase Board Builder | Trello API Client | Creates boards, lists, labels, cards, checklists | Function call |
| CSV Sync | Trello API Client | Reads and creates labels and cards | Function call |
| Phase Reorg Builder | Trello API Client | Reads source cards and creates target cards | Function call |
| Trello API Client | Env Loader | Uses the `KEY` and `TOKEN` values set from the env file | Module import |
| Env Loader | Env File | Reads lines | File read |
| CSV Sync | Task CSV File | Reads rows | File read |
| Trello API Client | Trello REST API | Requests | HTTPS, JSON |

**Evidence:** `trello_gantt_board.py` (lines 110 to 160 for the loader and client, the `TASKS` table),
`trello_phase_board.py` (`card` helper, `LABELS`, `USERNAMES`), `trello_sync_cards.py` (`BOARD_ID`,
`CSV_PATH`, `dry_run`), `trello_phase_reorg_board.py` (`SOURCE_BOARD_ID`, `classify_phase`).

## Chart Generator

The chart script is `trello_gantt_chart.py`. It reads the board, shapes the cards into one JSON
payload, and passes the payload to one of two templates.

```mermaid
flowchart TB
    subgraph chartBoundary ["Chart Generator [Container: Python 3 CLI]"]
        reader["<b>Board Reader</b><br/>[Component: Python]<br/>GETs the board, lists and cards; builds cards and the payload"]
        screen["<b>Screen Template</b><br/>[Component: HTML, CSS, JavaScript]<br/>On-screen chart with table view"]
        a4["<b>A4 Template</b><br/>[Component: HTML, CSS, JavaScript]<br/>Paginated A4-landscape print layout"]
    end
    api["<b>Trello API Client</b><br/>[Component: in Board Scripts]<br/>Shared GET helper"]
    html[("<b>Chart HTML File</b><br/>[Container: static HTML]")]

    reader -->|"Calls GET through"| api
    reader -->|"Renders with the screen layout by default"| screen
    reader -->|"Renders with the A4 layout when --a4 is set"| a4
    reader -->|"Writes the page to"| html

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class html c4container
    class reader,screen,a4 c4component
    class api c4component
    style chartBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Board Reader | Component | Python | `fetch_board` runs three GETs (board, lists, cards). `build_cards` parses keys, sprints, dates, milestone and high-risk flags, and the category bucket. `build_payload` groups tracks and computes totals. Cards without a key are skipped and listed | `trello_gantt_chart.py` |
| Screen Template | Component | HTML, CSS, JavaScript in a Python string | On-screen chart with a table view toggle, tooltips and a legend | `trello_gantt_chart_template.py` |
| A4 Template | Component | HTML, CSS, JavaScript in a Python string | A4-landscape pages: an overview, the course sprint, the build roadmap and the backlog | `trello_gantt_chart_a4_template.py` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Board Reader | Trello API Client | Three GET calls | Function call |
| Board Reader | Screen Template | Inserts the JSON payload | Python function call |
| Board Reader | A4 Template | Inserts the JSON payload when `--a4` is set | Python function call |
| Board Reader | Chart HTML File | Writes one HTML page | File write |

**Evidence:** `trello_gantt_chart.py` (`fetch_board`, `build_cards`, `build_payload`, `CATEGORY_RULES`,
`--board-id`, `--out`, `--a4`), `trello_gantt_chart_template.py` (`render`, `%%DATA_JSON%%`),
`trello_gantt_chart_a4_template.py` (`render_a4`).
