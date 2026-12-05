---
status: accepted
date: 2026-08-29
decision-makers: project maintainers
---

# One shared Trello API helper module

## Context and Problem Statement

Five scripts call the Trello API. All of them need the same key and token, the same env-file
loader, the same ISO date helper and the same HTTP 429 retry. Where should that shared code live?

## Decision Drivers

* Retry and credential handling must be in one place.
* Every script must behave the same way on errors and rate limits.

## Considered Options

* One shared helper module, `trello_gantt_board.py`, imported by the other scripts
* Copy the helpers into each script
* A separate helper module, such as `trello_api.py`

## Decision Outcome

Chosen option: "One shared helper module, `trello_gantt_board.py`", because it gives one place for
retry, error and credential handling, and every other script gets the same behaviour. The module
is named for the first script, which is a known weakness (see Consequences).

### Consequences

* Good, because a fix to retry or error handling reaches all scripts at once.
* Good, because there is one loader for the credentials.
* Bad, because the helper module is named for one board script, which is confusing.
* Bad, because importing the module reads the env file as a side effect, and runs the loader for every script.

### Confirmation

Four scripts import `api`, `iso` or `pretty` from `trello_gantt_board.py`: `trello_phase_board.py`,
`trello_sync_cards.py`, `trello_phase_reorg_board.py` and `trello_gantt_chart.py`. There are no
tests that would catch a regression in the shared helper.

## Pros and Cons of the Options

### Copy the helpers into each script

* Good, because each script runs on its own, with no import between scripts.
* Bad, because the retry logic exists in five copies, and each fix must be made five times.

### A separate helper module, such as trello_api.py

* Good, because the module is named for what it does, and it has no board-specific code.
* Bad, because it adds one more file (inferred: the helpers first grew inside the first script and were reused).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`trello_gantt_board.py` (`api`, `iso`, `pretty`, `load_env`), `trello_phase_board.py` (imports, first
added 2026-08-29), `trello_sync_cards.py`, `trello_phase_reorg_board.py`, `trello_gantt_chart.py`.
The original reasoning was not recorded; points marked (inferred) are reconstructed. Risk R-08 in
arc42 §11 covers the side effect on import.
