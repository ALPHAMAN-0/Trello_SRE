# ADR-0005: Create-only builders with dry-run

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The builder scripts create a whole board from a task table. The code has no update or delete path. The README warns that a re-run builds a second board. The sync script is different: it skips any card whose key is already on the board, so it can run again safely.

## Decision
The builder scripts only create new boards. Each one has a `--dry-run` flag that prints the plan with no API calls. The sync script adds only rows whose key is missing from the board.

## Alternatives Considered
### Alternative 1: Idempotent builder that finds the board by name and updates it
- **Pros**: Re-runs do not make duplicates. Edits in the table reach Trello.
- **Cons**: More code. Matching cards and fields is harder.
- **Why not**: Not stated in the repo. (inferred: the one-off nature of the course build made it unnecessary)

### Alternative 2: Delete and rebuild the board on each run
- **Pros**: Always matches the table.
- **Cons**: Loses any card edits and comments made in Trello.
- **Why not**: Not stated in the repo. (inferred)

## Consequences
### Positive
- An accidental run does not change an existing board.
- The dry-run gives a clear preview before any write.

### Negative
- A re-run of a builder creates a duplicate board.
- Edits to the task table do not reach Trello. Cards must be fixed by hand.

### Risks
- The team runs a builder by mistake and creates a second board that people open. The README says to close the older boards.
