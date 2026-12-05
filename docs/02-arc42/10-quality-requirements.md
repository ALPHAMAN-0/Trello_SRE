# 10. Quality requirements

The quality goals from [§1](01-introduction-and-goals.md) are split here into scenarios. The
functional and non-functional IDs are in the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    q["Quality"] --> rel["Reliability"]
    q --> sec["Security"]
    q --> maint["Maintainability"]
    q --> use["Usability"]
    rel --> rel1["Safe re-runs (QS-01, QS-02)"]
    rel --> rel2["Rate limit recovery (QS-03)"]
    sec --> sec1["Credentials not committed (QS-04)"]
    sec --> sec2["Safe generated HTML (QS-05)"]
    maint --> maint1["One task table, no copies (QS-06)"]
    maint --> maint2["No install step"]
    use --> use1["Printable A4 pages (QS-07)"]
    use --> use2["Table view for screen readers (QS-08)"]
```

## Quality scenarios

No performance target exists in the repository, so performance is not listed. No measured values are
available. Every status below comes from reading the code. Nothing was run.

| ID | Quality | Scenario | Status |
|----|---------|----------|--------|
| QS-01 | Reliability | Given a CSV with rows already on the board, when sync runs twice, then the second run creates no cards for keys already present. | Designed in code (`trello_sync_cards.py`). Not run. [NFR-02](../05-rtm/README.md#non-functional-requirements) covers the retry. |
| QS-02 | Reliability | Given a builder run with `--dry-run`, when it finishes, then no POST or PUT request was sent. | Designed in code for the two builders (`trello_phase_board.py`, `trello_gantt_board.py`). Not run. The sync, reorg and chart scripts make GET calls in dry-run. |
| QS-03 | Reliability | Given Trello answers HTTP 429, when the helper retries, then it waits 2, 4, 6, 8 and 10 seconds and gives up after five attempts. | Designed in code (`trello_gantt_board.py`). Not run. [NFR-02](../05-rtm/README.md#non-functional-requirements). |
| QS-04 | Security | Given a local env file with a real key and token, when the developer runs `git status`, then the env file is not listed as a change. | Not met. The `.gitignore` has no entry for the env file. See R-01. [NFR-03](../05-rtm/README.md#non-functional-requirements). |
| QS-05 | Security | Given a card title that contains a closing script tag, when the chart is rendered, then the title cannot end the script block. | Designed in code (`trello_gantt_chart_template.py`, `trello_gantt_chart_a4_template.py`). Not run. [NFR-04](../05-rtm/README.md#non-functional-requirements). |
| QS-06 | Maintainability | Given a task changes, when the developer edits the task table, then every script and the CSV show the change. | Not met. The task data is in three places with different keys. See R-02 and R-03. |
| QS-07 | Usability | Given the A4 flag, when the developer prints the file, then each page is 297 by 209.5 mm, landscape. | Designed in code (`trello_gantt_chart_a4_template.py`). Not run. [FR-08](../05-rtm/README.md#functional-requirements). |
| QS-08 | Usability | Given a screen reader user, when the table view is turned on, then the same tasks appear in a table. | Designed in code (`trello_gantt_chart_template.py`). Not run. [FR-12](../05-rtm/README.md#functional-requirements). |

**Evidence:** `trello_gantt_board.py`, `trello_sync_cards.py`, `trello_phase_board.py`,
`trello_gantt_chart_template.py`, `trello_gantt_chart_a4_template.py`, `.gitignore`.
