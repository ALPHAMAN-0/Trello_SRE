# 6. Runtime view

Four scenarios cover the main runtime paths. Each step matches the code order.

## Scenario 1: create the phase board

The builder checks its plan first, then creates the board in this order: board, six lists,
labels, the member lookup (only if usernames are set), then each card with its checklist,
check items and optional member.

```mermaid
sequenceDiagram
    participant U as "Developer"
    participant P as "trello_phase_board.py"
    participant T as "Trello REST API"
    U->>P: run with dry-run flag
    P-->>U: print plan, no API calls
    U->>P: run without flag
    P->>T: POST board
    P->>T: POST six lists
    P->>T: POST eight labels
    P->>T: GET member for each configured username
    loop each of 29 cards
        P->>T: POST card
        P->>T: POST checklist named Steps
        P->>T: POST check item for each step
        P->>T: POST member on card when owner is known
    end
    P-->>U: print short URL of the new board
```

## Scenario 2: sync CSV rows onto an existing board

The sync script reads the board first, then the CSV, then matches keys. It creates
only the labels and cards that are missing.

```mermaid
sequenceDiagram
    participant U as "Developer"
    participant S as "trello_sync_cards.py"
    participant T as "Trello REST API"
    U->>S: run
    S->>T: GET board id
    S->>T: GET lists, labels and cards
    S->>S: read CSV and skip rows whose key already exists
    loop each missing label
        S->>T: POST label
    end
    loop each new row
        S->>T: POST card
    end
    S-->>U: print count created and skipped
```

Note: with `--dry-run`, the script still makes the four GET calls (board, lists, labels, cards). It does not write.

## Scenario 3: refresh the Gantt chart

The chart script only reads. It can be run any time to refresh the HTML file.

```mermaid
sequenceDiagram
    participant U as "Developer"
    participant C as "trello_gantt_chart.py"
    participant T as "Trello REST API"
    participant F as "Generated HTML file"
    participant B as "Web browser"
    participant G as "Google Fonts"
    U->>C: run, optionally with the A4 flag
    C->>T: GET board
    C->>T: GET lists
    C->>T: GET cards
    C->>C: build cards, categories and payload
    C->>F: write HTML with embedded JSON
    U->>B: open the HTML file
    B->>G: request the font stylesheet
```

## Scenario 4: Trello returns HTTP 429

The shared `api` helper retries up to five times. It waits 2, 4, 6, 8 and then 10 seconds
(30 seconds in total). Any other HTTP error stops the script with the status code and
the response text. A network error stops the script with a short message.

```mermaid
sequenceDiagram
    participant S as "Any board script"
    participant A as "api helper"
    participant T as "Trello REST API"
    S->>A: call api
    A->>T: request
    T-->>A: HTTP 429
    A->>A: sleep, then retry
    A->>T: request again
    T-->>A: HTTP 200 with JSON
    A-->>S: parsed JSON
```
