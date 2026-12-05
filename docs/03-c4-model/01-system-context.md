# C4 Level 1: System Context, Trello SRE Tools

This diagram shows the system as one box, the developer who runs it, and the external systems it
uses. It is for everyone, including people who have not read the code.

```mermaid
flowchart TB
    dev(["<b>Developer</b><br/>[Person]<br/>Runs the scripts and opens the chart"])
    sys["<b>Trello SRE Tools</b><br/>[Software System]<br/>Creates, syncs and reads Trello boards and renders a Gantt chart"]
    trello["<b>Trello REST API</b><br/>[External System]<br/>Stores boards, lists, labels, cards and checklists"]
    csvimp["<b>Trello CSV Import</b><br/>[External System]<br/>Built-in Trello import, used by hand as a fallback"]
    browser["<b>Web Browser</b><br/>[External System]<br/>Displays the generated chart"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves the font stylesheet for the chart"]

    dev -->|"Runs scripts from a terminal using<br/>[Python 3 CLI]"| sys
    dev -->|"Imports the CSV by hand using<br/>[Trello web UI]"| csvimp
    dev -->|"Opens the generated HTML in<br/>[local file]"| browser
    sys -->|"Creates and reads boards, cards and labels using<br/>[HTTPS, JSON REST, API v1]"| trello
    browser -->|"Requests the font stylesheet using<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class dev c4person
    class sys c4system
    class trello,csvimp,browser,fonts c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer | Person | Terminal | Runs the scripts, checks dry-run output and opens the chart |
| Trello SRE Tools | Software system | Python 3, standard library only | Builds Trello boards from the task table, syncs the CSV rows, and renders the Gantt chart |
| Trello REST API | External system | HTTPS, JSON, API v1 | Source and store of all board data |
| Trello CSV Import | External system | Trello web UI | Manual fallback for loading the CSV rows into a board |
| Web Browser | External system | Any modern browser (inferred) | Shows the generated chart HTML file |
| Google Fonts | External system | HTTPS stylesheet | Font files that the generated chart asks the browser to load |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Developer | Trello SRE Tools | Runs the scripts | Python 3 command line |
| Developer | Trello CSV Import | Imports the CSV by hand | Trello web UI |
| Developer | Web Browser | Opens the chart | Local file |
| Trello SRE Tools | Trello REST API | Creates and reads boards, lists, labels, cards and checklists | HTTPS, JSON, query-string key and token |
| Web Browser | Google Fonts | Loads fonts for the chart | HTTPS |

**Evidence:** `trello_gantt_board.py` (`API`, `api`), `trello_gantt_chart_template.py` (lines 20 to 22),
`trello_gantt_chart_a4_template.py` (lines 25 to 27), `README.md` (Usage, Visualize the roadmap),
`sre_tasks_trello.csv`.
