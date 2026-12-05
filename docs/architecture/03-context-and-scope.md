# 3. Context and scope

## Business context

| Actor | What they do with the system |
|-------|------------------------------|
| Team developer | Runs the scripts to create boards, sync CSV rows and render the chart. |
| Course team | Works from the Trello boards day to day and moves cards between lists. |
| Course project manager | Reads the boards and the chart. Reviews drafts. |
| Public reader | Opens the public Shasroy Bazaar board in Trello. |

Inputs are task data typed into the scripts (`TASKS` and `CARDS` tables) and the
CSV file. Outputs are Trello boards and two generated HTML files.

## Technical context

```mermaid
flowchart LR
    dev["Developer at a terminal"] -->|"runs Python scripts"| scripts["Trello_SRE scripts"]
    csv["sre_tasks_trello.csv"] -->|"read by sync script"| scripts
    envf["Local env file with key and token"] -->|"read at start"| scripts
    scripts -->|"HTTPS REST calls"| trello["Trello REST API"]
    trello -->|"board, list, label, card data"| scripts
    scripts -->|"writes HTML file"| html["Generated Gantt HTML"]
    html -->|"opened in browser"| browser["Web browser"]
    browser -->|"font requests"| fonts["Google Fonts"]
    csvimp["Trello CSV import"] -.->|"manual fallback"| trello
    csv -.->|"manual import"| csvimp
```

| Channel | Partner | Protocol | Data |
|---------|---------|----------|------|
| REST calls | Trello REST API, version 1 | HTTPS, JSON, key and token in the query string | Boards, lists, labels, cards, checklists, members |
| Generated HTML | Web browser | Local file | Card keys, titles, dates, labels, Trello links |
| Font loading | Google Fonts | HTTPS | Font files only, requested by the generated HTML |
| Manual CSV import | Trello built-in CSV import | Trello UI | CSV rows, a fallback if the API route fails |

## Scope

In scope:

- The seven Python scripts in the repo root.
- The CSV task list.
- The generated chart HTML and its templates.

Out of scope:

- The Shasroy Bazaar product itself. The CSV describes a planned app (DEV-01 to DEV-66,
  BL-01 to BL-05, with a Spring Boot and Angular stack). That app is not in this repo.
  Its tasks exist only as Trello cards and CSV rows.
- The project documents in the Project folder (Word, PDF and photos). They were not parsed.
