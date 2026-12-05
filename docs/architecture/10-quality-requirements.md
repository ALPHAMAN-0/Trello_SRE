# 10. Quality requirements

## Quality tree

```mermaid
flowchart LR
    q["Quality"] --> rel["Reliability"]
    q --> sec["Security"]
    q --> maint["Maintainability"]
    q --> use["Usability"]
    rel --> rel1["Safe re-runs"]
    rel --> rel2["Rate limit recovery"]
    sec --> sec1["Credentials not committed"]
    sec --> sec2["Safe generated HTML"]
    maint --> maint1["One task table per script"]
    maint --> maint2["No install step"]
    use --> use1["Printable A4 pages"]
    use --> use2["Table view for screen readers"]
```

## Quality scenarios

No performance target exists in the repo, so performance is not listed. Measured values
are not available; every status below is from reading the code.

| ID | Quality | Scenario | Status |
|----|---------|----------|--------|
| QS-01 | Reliability | Given a CSV with rows already on the board, when sync runs twice, then the second run creates no cards for keys already present. | Designed in code (`trello_sync_cards.py`). Not run. |
| QS-02 | Reliability | Given a builder run with `--dry-run`, when it finishes, then no POST or PUT request was sent. | Designed in code (`trello_phase_board.py`, `trello_gantt_board.py`). Not run. |
| QS-03 | Reliability | Given Trello answers HTTP 429, when the helper retries, then it waits 2, 4, 6, 8 and 10 seconds and gives up after five attempts. | Designed in code (`trello_gantt_board.py`). Not run. |
| QS-04 | Security | Given a local env file with a real key and token, when the developer runs git status, then the env file is not listed as a change. | Not met. The repo .gitignore does not list the env file. See R-01. |
| QS-05 | Security | Given a card title that contains a closing script tag, when the chart is rendered, then the title cannot end the script block. | Designed in code (`trello_gantt_chart_template.py`, `trello_gantt_chart_a4_template.py`). Not run. |
| QS-06 | Maintainability | Given a task changes, when the developer edits the task table, then every script and the CSV show the change. | Not met. Task data is in three places with different keys. See R-02 and R-03. |
| QS-07 | Usability | Given the A4 flag, when the developer prints the file, then each page is 297 by 209.5 mm, landscape. | Designed in code (`trello_gantt_chart_a4_template.py`). Not run. |
| QS-08 | Usability | Given a screen reader user, when the table view is turned on, then the same tasks appear in a table. | Designed in code (`trello_gantt_chart_template.py`). Not run. |
