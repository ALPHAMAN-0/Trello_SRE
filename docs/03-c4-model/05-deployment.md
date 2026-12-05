# C4 deployment diagram: where the scripts run

This supplementary diagram shows where the scripts run and which services they reach. The
repository has no server, container image, hosting target or CI deploy job. The only evidence is
the README setup steps, so the diagram shows a run on a developer machine.

```mermaid
flowchart TB
    subgraph devbox ["Developer machine [Deployment node: Python 3 terminal]"]
        scripts["<b>Board Scripts</b><br/>[Container: Python 3 CLI]<br/>Run from the repo root"]
        chart["<b>Chart Generator</b><br/>[Container: Python 3 CLI]<br/>Run from the repo root"]
        envf[("<b>Env File</b><br/>[Container: dotenv file]<br/>Not in the repo")]
        html[("<b>Chart HTML File</b><br/>[Container: static HTML]<br/>Written to the working directory")]
        browser["<b>Web Browser</b><br/>[External System]<br/>Opens the chart file"]
    end
    subgraph trellocloud ["Trello cloud [Deployment node: SaaS]"]
        trello["<b>Trello REST API</b><br/>[External System]"]
    end
    fonts["<b>Google Fonts</b><br/>[External System]"]

    scripts -->|"Reads KEY and TOKEN from<br/>[file read]"| envf
    chart -->|"Reads KEY and TOKEN from<br/>[file read]"| envf
    scripts -->|"Calls<br/>[HTTPS, JSON]"| trello
    chart -->|"Calls GET<br/>[HTTPS, JSON]"| trello
    chart -->|"Writes<br/>[file write]"| html
    browser -->|"Loads fonts<br/>[HTTPS]"| fonts

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class scripts,chart,envf,html c4container
    class browser,trello,fonts c4external
    style devbox fill:none,stroke:#444444
    style trellocloud fill:none,stroke:#444444
```

The working directory matters: `CSV_PATH` in `trello_sync_cards.py` and the default output paths
are relative to the folder the script is run from (inferred from the code). Production hosting is
unknown: the repo shows no hosting target.
