---
status: accepted
date: 2026-08-29
decision-makers: project maintainers
---

# Read Trello credentials from a local env file and environment variables

## Context and Problem Statement

Every Trello API call needs a key and a token. The repository is public and the team runs the scripts
on their own machines. Where should the credentials come from, so that they are not stored in the
code?

## Decision Drivers

* Credentials must never be written into the code or the committed files.
* Setup must stay simple: one place to put the values.
* A value set in the shell must be able to override the file.

## Considered Options

* A local `.env` file at the repo root, read by the script, with real environment variables taking precedence
* Environment variables only
* Values written into the script

## Decision Outcome

Chosen option: "A local `.env` file at the repo root, read by the script, with real environment
variables taking precedence", because it gives one simple place for the values, keeps them out of
the code, and still lets a shell `export` override them.

### Consequences

* Good, because the code holds no credentials. It reads `TRELLO_KEY` and `TRELLO_TOKEN`.
* Good, because `export TRELLO_KEY=...` overrides the file.
* Bad, because the file is only safe if it is git-ignored. The `.gitignore` has no entry for it (see RTM NFR-03 and arc42 §11, R-01).
* Bad, because the token is sent in the query string of every request (arc42 §11, R-14).

### Confirmation

`load_env` in `trello_gantt_board.py` uses `os.environ.setdefault`, so a real variable wins. The
`api` helper reads `KEY` and `TOKEN` from the environment. No credential value is in the repo. The
`.gitignore` gap means the confirmation is not complete today.

## Pros and Cons of the Options

### Environment variables only

* Good, because nothing is stored on disk by the project (inferred).
* Bad, because every shell needs the values set before each run (inferred).

### Values written into the script

* Good, because no setup step is needed (inferred).
* Bad, because the credentials would be committed with the code. Not chosen.

## More Information

Backfilled on 2026-12-06 from the code. This decision was not in the earlier ADR set, so it is a new
record with the next number. Evidence: `trello_gantt_board.py` (`load_env`, `KEY`,
`TOKEN`, `api`), `README.md` (Setup), `.gitignore`. The first commit with the loader is 2026-08-29.
The original reasoning was not recorded; points marked (inferred) are reconstructed.
