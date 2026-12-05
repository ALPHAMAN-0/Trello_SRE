# ADR-0003: Trello as the schedule store

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The README says the course requires the schedule to live in a real project management tool, not only in Word or Excel. The Gantt task table exists in code and in a CSV. The phase board is titled as day-to-day tracking. The team needs one shared view that members can move cards on.

## Decision
We keep the project schedule as Trello cards. The scripts create and read those cards through the Trello REST API. The CSV file stays as a manual import fallback for Trello's built-in import.

## Alternatives Considered
### Alternative 1: Word or Excel Gantt chart only
- **Pros**: Familiar. Works offline.
- **Cons**: The README says the course requires a real project management tool, so this does not meet the rule.
- **Why not**: The README says the schedule must live in a real project management tool.

### Alternative 2: Create the cards by hand in Trello
- **Pros**: No code to maintain.
- **Cons**: Slow to repeat. Easy to make mistakes across 28 or more cards.
- **Why not**: Not stated in the repo. (inferred: the scripts exist to avoid this)

### Alternative 3: A different project tool, such as Jira
- **Pros**: Built for software projects.
- **Cons**: Unknown setup cost for the team.
- **Why not**: Not mentioned in the repo. (inferred)

## Consequences
### Positive
- The schedule is visible to the team and the course project manager in one place.
- The chart script turns the live board into a printable Gantt chart.

### Negative
- The schedule depends on Trello being available.
- The task table is also copied into the CSV file and the phase script.

### Risks
- Trello API changes can break the scripts. The scripts have no tests to catch this.
- Copies of the schedule drift apart. See [R-02 and R-03 in the risks chapter](../architecture/11-risks-and-technical-debt.md).
