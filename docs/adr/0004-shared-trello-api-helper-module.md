# ADR-0004: One shared Trello API helper module

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
Five scripts call the Trello API. All of them need the same key and token, the same env-file loader, the same ISO date helper and the same 429 retry. The README and CLAUDE.md name `trello_gantt_board.py` as the file that holds these helpers.

## Decision
We keep the API helpers (`api`, `iso`, `pretty`) and the env loader in `trello_gantt_board.py`. The other scripts import them from that file.

## Alternatives Considered
### Alternative 1: Copy the helpers into each script
- **Pros**: Each script runs alone. No import between scripts.
- **Cons**: Five copies of the retry logic. A fix must be made five times.
- **Why not**: Not stated in the repo. (inferred: duplication was judged worse)

### Alternative 2: A separate helper module, such as trello_api.py
- **Pros**: The helper is named for what it does. The module has no board-specific code.
- **Cons**: One more file.
- **Why not**: Not stated in the repo. (inferred: the helpers grew in the first script and were reused)

## Consequences
### Positive
- One place for retry, error and credential handling.
- Every script gets the same behaviour.

### Negative
- The helper module is named for one board script, which is confusing.
- Importing the module reads the env file as a side effect.

### Risks
- A change to the helper affects all five scripts at once. There are no tests to catch a regression.
- See [R-08 in the risks chapter](../architecture/11-risks-and-technical-debt.md).
