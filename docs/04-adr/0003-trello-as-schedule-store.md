---
status: accepted
date: 2026-08-29
decision-makers: project maintainers
---

# Trello as the schedule store

## Context and Problem Statement

The course requires the project schedule to live in a real project management tool, not only in
Word or Excel. The team needs one shared view that members can move cards on, and the same tasks
exist in several places (a Python task table, a CSV file). Where should the schedule live?

## Decision Drivers

* The course requires a real project management tool.
* The whole team, and the course project manager, need one shared view.
* Cards must be creatable from the task data without repeated manual typing.

## Considered Options

* Trello boards, created and read through the Trello REST API
* A Word or Excel Gantt chart only
* Cards created by hand in Trello
* A different project tool, such as Jira

## Decision Outcome

Chosen option: "Trello boards, created and read through the Trello REST API", because the course
requires a real project management tool, and the scripts remove the need to type 28 or more cards
by hand. The CSV file stays as a manual import fallback for Trello's built-in import.

### Consequences

* Good, because the schedule is visible to the team and the project manager in one place.
* Good, because the chart script turns the live board into a printable Gantt chart.
* Bad, because the schedule depends on Trello being available.
* Bad, because the task data is copied into the CSV file and into the phase script (see RTM and arc42 §11, R-02 and R-03).

### Confirmation

`README.md` states the course rule. The builders and the sync script use only the Trello REST API
(`trello_gantt_board.py`, `trello_phase_board.py`, `trello_sync_cards.py`). The CSV file
`sre_tasks_trello.csv` is the fallback, and nothing else imports it.

## Pros and Cons of the Options

### Word or Excel Gantt chart only

* Good, because it is familiar and works offline.
* Bad, because the course rule requires a real project management tool.

### Cards created by hand in Trello

* Good, because there is no code to maintain.
* Bad, because it is slow to repeat and easy to get wrong across 28 or more cards (inferred).

### A different project tool, such as Jira

* Good, because it is built for software projects (inferred).
* Bad, because the setup cost for the team is unknown (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md`
(introduction), `trello_gantt_board.py` (`TASKS`), `trello_phase_board.py`, `sre_tasks_trello.csv`.
The first commit with these files is 2026-08-29. Points marked (inferred) are reconstructed.
