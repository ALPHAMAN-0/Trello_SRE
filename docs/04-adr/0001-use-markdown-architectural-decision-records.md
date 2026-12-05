---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. The root notes (README, ARCHITECTURE.md, CLAUDE.md) and the
module docstrings explain some choices, but none of them records the options, the reasons and
the date in one place. How should decisions be recorded so they stay next to the code and are
easy to review?

## Decision Drivers

* Decisions must sit next to the code and be versioned with it.
* Each record needs a status and a date, and must show the options that were considered.
* The format must be plain text that renders on GitHub.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed in the same commit (or pull request) as the code change, and has a
well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A code change that changes the architecture includes a new ADR, and the [ADR index](README.md)
lists every record. The ADR index has one row per file in this folder.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`.
The decision itself has no earlier git evidence, so its date is the date it was first recorded.
Decisions made before this ADR were backfilled on 2026-12-05 from the code and converted to MADR on
2026-12-06. Evidence: `README.md`, `ARCHITECTURE.md`, `CLAUDE.md`, module docstrings in the Python
scripts. MADR: https://adr.github.io/madr/
