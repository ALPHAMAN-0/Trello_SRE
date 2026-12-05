# ADR-0002: Python standard library only

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The scripts run on the team's own machines for a course project. The README says "Stdlib only, no pip install needed." The CLAUDE.md file tells agents not to add third-party dependencies without checking. The repo has no package manifest and no requirements file.

## Decision
We write every script with the Python standard library only. HTTP calls use urllib, and JSON, CSV and argument parsing use the json, csv and argparse modules.

## Alternatives Considered
### Alternative 1: A third-party HTTP client such as requests
- **Pros**: Shorter code. Retry and session handling are built in.
- **Cons**: Needs a pip install step on every machine. Adds a version to track.
- **Why not**: The README makes "no install" a stated goal. (inferred: the reason is setup simplicity)

### Alternative 2: A Trello client library
- **Pros**: Wrappers for endpoints. Less code to write.
- **Cons**: Another dependency. The library can fall behind the API.
- **Why not**: Not stated in the repo. (inferred: same setup goal)

## Consequences
### Positive
- Only Python 3 is needed to run anything.
- No dependency to audit or update.

### Negative
- Retry, JSON and error handling are written by hand in one helper.
- The minimum Python version is not pinned.

### Risks
- A future contributor adds a library without checking CLAUDE.md. The rule is a text note only, and no lint check enforces it.
