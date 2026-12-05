---
status: accepted
date: 2026-08-29
decision-makers: project maintainers
---

# Python standard library only

## Context and Problem Statement

The scripts run on the team's own machines for a course project. Each script calls the Trello
REST API and writes a file. Should the project add third-party packages, or use only the Python
standard library?

## Decision Drivers

* Setup must need nothing beyond Python 3 (the README states this as a goal).
* The HTTP calls and JSON handling must be simple enough to read in one file.

## Considered Options

* Python standard library only
* A third-party HTTP client such as `requests`
* A Trello client library

## Decision Outcome

Chosen option: "Python standard library only", because the README makes "no install step" a
stated goal, and the standard library covers HTTP (`urllib`), JSON, CSV and argument parsing.

### Consequences

* Good, because only Python 3 is needed to run any script.
* Good, because there is no dependency to audit or update.
* Bad, because retry, JSON and error handling are written by hand in one helper.
* Bad, because the minimum Python version is not pinned.

### Confirmation

There is no package manifest and no requirements file in the repository. Every import in the
seven Python files is from the standard library (`argparse`, `csv`, `datetime`, `json`, `os`,
`re`, `sys`, `time`, `urllib`). The `CLAUDE.md` rule asks agents to check before they add a
dependency. Nothing enforces the rule automatically.

## Pros and Cons of the Options

### A third-party HTTP client such as requests

* Good, because the code is shorter, and retries and sessions are built in (inferred).
* Bad, because every team machine needs a `pip install` step.
* Bad, because the version has to be tracked (inferred).

### A Trello client library

* Good, because it wraps the endpoints, so less code is written (inferred).
* Bad, because it is one more dependency that can fall behind the API (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`README.md` (line 5), `CLAUDE.md` (Rules), `trello_gantt_board.py` (imports), `trello_phase_board.py`
(imports). The original decision date is the first commit that added the scripts, 2026-08-29.
Points marked (inferred) are reconstructed.
