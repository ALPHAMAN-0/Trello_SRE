# 6. Runtime view

Four scenarios cover the main runtime paths. Each sequence follows the code order. The participant
names match the [C4 Level 2 and 3 diagrams](../03-c4-model/02-container.md).

## Scenario 1: create the phase board

The builder prints the plan first with `--dry-run` and makes no API call. Without the flag it
creates the board, then the six lists, then the eight labels. It looks up members only when a
username is set in `USERNAMES`, which is empty today. Then it creates each card with its checklist
and check items.

```mermaid
sequenceDiagram
    participant U as "Developer"
    participant P as "Phase Board Builder"
    participant A as "Trello API Client"
    participant T as "Trello REST API"
    U->>P: run with --dry-run
    P-->>U: print plan, no API calls
    U->>P: run without the flag
    P->>A: create board
    A->>T: POST board
    P->>A: create six lists and eight labels
    A->>T: POST lists and labels
    loop each of the 29 cards
        P->>A: create card, checklist "Steps" and check items
        A->>T: POST card, checklist and check items
    end
    P-->>U: print the short URL of the new board
```

Notes: a second run creates a second board (create-only, [ADR-0005](../04-adr/0005-create-only-builders-with-dry-run.md)).
Any failed card stops the run, and a partly built board is left behind.
Source: `trello_phase_board.py` (`main`, `dry_run`, `card`).

## Scenario 2: sync CSV rows onto an existing board

The sync script reads the board, then the CSV file, then matches keys. It creates only the labels
and cards that are missing. With `--dry-run` it still makes four GET calls and writes nothing.

```mermaid
sequenceDiagram
    participant U as "Developer"
    participant S as "CSV Sync"
    participant A as "Trello API Client"
    participant T as "Trello REST API"
    participant F as "Task CSV File"
    U->>S: run
    S->>A: read board, lists, labels and cards
    A->>T: GET board, lists, labels, cards
    S->>F: read rows
    S->>S: skip any row whose key is already on the board
    loop each missing label
        S->>A: create label
        A->>T: POST label
    end
    loop each new row
        S->>A: create card
        A->>T: POST card
    end
    S-->>U: print the count created and skipped
```

Matching uses the key only, so a row can be skipped when a card with the same key but a different
title exists. See R-02 in [§11](11-risks-and-technical-debt.md). Source: `trello_sync_cards.py`
(`fetch_existing`, `plan`, `dry_run`).

## Scenario 3: refresh the Gantt chart

The chart script only reads. It can run at any time to refresh the HTML file. Each run overwrites
the file. The file is listed in `.gitignore`.

```mermaid
sequenceDiagram
    participant U as "Developer"
    participant C as "Chart Generator"
    participant A as "Trello API Client"
    participant T as "Trello REST API"
    participant F as "Chart HTML File"
    participant B as "Web Browser"
    participant G as "Google Fonts"
    U->>C: run, optionally with --a4, --out or --board-id
    C->>A: GET board, lists and cards
    A->>T: GET (three calls)
    C->>C: build cards, categories and payload
    C->>F: write HTML with embedded JSON
    U->>B: open the HTML file
    B->>G: request the font stylesheet
```

Source: `trello_gantt_chart.py` (`fetch_board`, `build_cards`, `build_payload`, `main`).

## Scenario 4: Trello returns HTTP 429

The shared `api` helper retries up to five times. It waits 2, 4, 6, 8 and then 10 seconds, which is
30 seconds in total. Any other HTTP error stops the script with the status code, the method, the
path and the response text. The query string, which holds the key and token, is not printed. A
network error stops the script with a short message.

```mermaid
sequenceDiagram
    participant S as "Board Script or Chart Generator"
    participant A as "Trello API Client"
    participant T as "Trello REST API"
    S->>A: call api
    A->>T: request
    T-->>A: HTTP 429
    A->>A: sleep 2 s, then retry
    A->>T: request again
    T-->>A: HTTP 200 with JSON
    A-->>S: parsed JSON
```

Source: `trello_gantt_board.py` (`api`).

**Evidence:** `trello_phase_board.py`, `trello_sync_cards.py`, `trello_gantt_chart.py`,
`trello_gantt_board.py`, `.gitignore`.
