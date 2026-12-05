# 1. Introduction and goals

Trello_SRE builds, syncs and reads Trello boards for the Software Requirement Engineering course
project, Shasroy Bazaar. The course requires the schedule to live in a real project management
tool, not only in Word or Excel. The scripts push the Gantt chart into Trello and render a visual
copy of the board.

## Requirements overview

The scripts do five things. Full list with IDs: [RTM](../05-rtm/README.md).

- Create a 3-list Gantt mirror board with 28 cards, labels and owners (`trello_gantt_board.py`). [FR-01](../05-rtm/README.md#functional-requirements)
- Create a 6-list phase board with category labels, a checklist on each card and due dates (`trello_phase_board.py`). [FR-02](../05-rtm/README.md#functional-requirements)
- Add CSV rows that are missing from an existing board, skipping keys already present (`trello_sync_cards.py`). [FR-05](../05-rtm/README.md#functional-requirements)
- Copy every card of the phase source board into a new board grouped by eight SDLC phases (`trello_phase_reorg_board.py`). [FR-06](../05-rtm/README.md#functional-requirements)
- Render the Shasroy Bazaar board as a Gantt chart in HTML, on screen or as A4 landscape pages for printing (`trello_gantt_chart.py`). [FR-07](../05-rtm/README.md#functional-requirements), [FR-08](../05-rtm/README.md#functional-requirements)

Sources: [README.md](../../README.md) (introduction, Files table), [ARCHITECTURE.md](../../ARCHITECTURE.md).

Timeline in the repo: the coursework runs from 19 Aug 2026 to 14 Sep 2026. The build roadmap in
the task data runs to v1.0 (19 Dec 2026). Both come from the task data in the repo.

## Quality goals

| Priority | Quality goal | Motivation | Evidence |
|----------|--------------|------------|----------|
| 1 | Reliability (safe re-runs) | Dry-run first, the chart script is read-only, the sync never duplicates a key. NFR-02 covers rate limits. [RTM](../05-rtm/README.md#non-functional-requirements) | `README.md` (Usage, Visualize the roadmap) |
| 2 | Maintainability (no install step) | "Stdlib only, no pip install needed." NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) | `README.md` line 5 |
| 3 | Security (credentials stay local) | Keys are read from a local env file or from environment variables. NFR-03 is partial: the env file is not in `.gitignore`. | `README.md` (Setup), `.gitignore` |
| 4 | Usability (readable schedule output) | The chart has a table view and an A4 print layout. FR-08 and FR-12 ([RTM](../05-rtm/README.md#functional-requirements)) | `README.md` (Visualize the roadmap) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Course team (product owner, developer, QA) | Keeps the schedule and cards current in Trello. Role names come from the README team table. |
| Course project manager | Reviews drafts and consultations. Reads the board and the chart. |
| Developer who runs the scripts | Maintains the scripts and runs them with a personal Trello key and token (inferred). |
| Public reader | Views the public Shasroy Bazaar board. The README says the board is public. |

**Evidence:** `README.md` (Boards, Team, Timeline), `ARCHITECTURE.md`, `trello_gantt_board.py`,
`trello_gantt_chart.py`, `sre_tasks_trello.csv`.
