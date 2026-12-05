---
status: accepted
date: 2026-08-29
decision-makers: project maintainers
---

# Create-only builders with dry-run

## Context and Problem Statement

The builder scripts create a whole board from a task table in one run. The code has no update or
delete path. A second run would therefore create a second board. How should the builders protect
against accidental writes, and should they update existing boards?

## Decision Drivers

* An accidental run must not change a board people are already using.
* The operator must see the plan before anything is written.

## Considered Options

* Create-only builders, each with a `--dry-run` flag that prints the plan
* An idempotent builder that finds the board by name and updates it
* Delete and rebuild the board on each run

## Decision Outcome

Chosen option: "Create-only builders, each with a `--dry-run` flag that prints the plan", because
the course build is a one-off, and a dry-run gives a clear preview before any write. The sync
script is the exception in one way: it skips any row whose key is already on the board, so it
can run again safely.

### Consequences

* Good, because an accidental run does not change an existing board.
* Good, because the dry-run shows the full plan before any write.
* Bad, because a re-run of a builder creates a duplicate board. The README suggests closing the older boards.
* Bad, because edits to the task table do not reach Trello. Cards must be fixed by hand.

### Confirmation

`trello_gantt_board.py` (`dry_run`) and `trello_phase_board.py` (`dry_run`) return before any API
call when `--dry-run` is set. The sync script skips existing keys (`plan`, `existing_keys`). The
chart script is read-only (ADR-0006). The rule is in `CLAUDE.md` and `README.md`.

## Pros and Cons of the Options

### An idempotent builder that finds the board by name and updates it

* Good, because re-runs do not make duplicates, and edits in the table reach Trello.
* Bad, because it needs more code to match cards and fields.
* Neutral, because the reason it was not chosen is not stated in the repo (inferred: the one-off build made it unnecessary).

### Delete and rebuild the board on each run

* Good, because the board always matches the table.
* Bad, because card edits and comments made in Trello are lost (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`trello_phase_board.py` (`dry_run`, `--dry-run` in the header, first added 2026-08-29),
`trello_gantt_board.py` (`dry_run`), `trello_sync_cards.py` (`plan`, `existing_keys`), `README.md`
(Usage). The original reasoning was not recorded; points marked (inferred) are reconstructed. The
dry-run does not make zero API calls in every script: see RTM FR-03 and arc42 §11, R-05.
