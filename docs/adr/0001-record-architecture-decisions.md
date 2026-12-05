# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is when this record was written, because no earlier file in the repo records the decision to keep ADRs.

## Context
The repo explains its choices in several places: the README, the root ARCHITECTURE.md and CLAUDE.md, and the module docstrings. None of them records the reasons in one place, or says when a choice was made. Future changes, such as switching the helper module or adding a dependency, need the old reasons to be easy to find.

## Decision
We record each architecture decision as a numbered ADR in the docs/adr folder, using the Nygard format with the sections Context, Decision, Alternatives and Consequences.

## Alternatives Considered
### Alternative 1: Keep decisions only in the README
- **Pros**: One file for newcomers. No extra folder.
- **Cons**: The README also covers setup and usage, so the reasons get buried. There is no status or date per decision.
- **Why not**: The README does not hold status or history. (inferred)

### Alternative 2: Keep decisions in the root ARCHITECTURE.md
- **Pros**: Already exists and is linked from CLAUDE.md.
- **Cons**: It is a short summary of structure, with no rationale or alternatives.
- **Why not**: Its format does not fit decisions with alternatives. (inferred)

## Consequences
### Positive
- Each decision has one place, a status and a date.
- Superseding a decision leaves an audit trail.

### Negative
- Writing ADRs adds work to each change.

### Risks
- Records go stale if the code changes and the ADR does not. The docs-as-code rules in docs/README.md ask for the ADR to change in the same pull request.
