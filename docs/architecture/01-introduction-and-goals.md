# 1. Introduction and goals

## Purpose

Trello_SRE builds and maintains Trello boards for the Software Requirement Engineering
course project, Shasroy Bazaar. The course requires the schedule to live in a real
project management tool, not only in Word or Excel. The scripts push the Gantt chart
into Trello and keep a visual copy of the board.

Sources: [README.md](../../README.md) (introduction, Files table), [ARCHITECTURE.md](../../ARCHITECTURE.md).

Timeline in the repo: the coursework runs from 19 Aug 2026 to 14 Sep 2026. The build
roadmap that follows runs to v1.0 (DEV-66, 19 Dec 2026). Both come from the task data in
the repo.

## Key features

- Create a 3-list Gantt mirror board with 28 cards, labels and owners
  (`trello_gantt_board.py`).
- Create a 6-list phase board with category labels, a checklist on each card and due dates
  (`trello_phase_board.py`).
- Add CSV rows that are missing from an existing board, skipping keys already present
  (`trello_sync_cards.py`).
- Copy every card of the Shasroy Bazaar board into a new board grouped by eight SDLC
  phases (`trello_phase_reorg_board.py`).
- Render the Shasroy Bazaar board as a Gantt chart in HTML, on screen or as A4 landscape
  pages for printing (`trello_gantt_chart.py`).

## Top quality goals

| Priority | Goal | Why, from the repo |
|----------|------|--------------------|
| 1 | Safe re-runs | Dry-run first, the chart script is read-only, sync never duplicates a key. See [README.md](../../README.md) Usage and Visualize. |
| 2 | No install step | "Stdlib only, no pip install needed." See [README.md](../../README.md) line 5. |
| 3 | Credentials stay local | Keys are read from a local env file or from environment variables. See [README.md](../../README.md) Setup. |
| 4 | Readable schedule output | The chart has a table view for accessibility and an A4 print layout. See [README.md](../../README.md) Visualize. |

## Stakeholders

| Role | Interest |
|------|----------|
| Course team (product owner, developer, QA) | Keep the schedule and cards current in Trello. Roles from the README Team table. |
| Course project manager | Reviews and consultations. Reads the board. |
| Developer who runs the scripts | Maintains the scripts and runs them with a personal Trello key and token. (inferred) |
| Public readers of the Shasroy Bazaar board | The board is public, per the README. |
