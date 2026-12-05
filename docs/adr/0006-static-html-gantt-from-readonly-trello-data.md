# ADR-0006: Static HTML Gantt from read-only Trello data

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The team needs a visual Gantt chart of the live board, and a print-ready version for the course. The README says the HTML file opens directly in a browser, and that the chart can be re-run at any time. The chart must never change the board, so it must only read.

## Decision
`trello_gantt_chart.py` reads the board with GET calls only. It builds one JSON payload and writes a self-contained HTML file. The page is built from a Python string template in `trello_gantt_chart_template.py`, or in `trello_gantt_chart_a4_template.py` for the A4 layout.

## Alternatives Considered
### Alternative 1: A hosted page or a Trello Power-Up
- **Pros**: Always up to date. No re-run needed.
- **Cons**: Needs a server or hosting and a Power-Up setup.
- **Why not**: Not stated in the repo. (inferred: the course needs a local, printable file)

### Alternative 2: A static site generator or a JavaScript framework
- **Pros**: Easier templates and components.
- **Cons**: A build step and dependencies. This conflicts with the stdlib-only choice in ADR-0002.
- **Why not**: (inferred) The stdlib-only choice in [ADR-0002](0002-python-standard-library-only.md) rules out a build step.

### Alternative 3: Export the board manually
- **Pros**: No code.
- **Cons**: Manual, and a new export is needed after each change.
- **Why not**: Not stated in the repo. (inferred)

## Consequences
### Positive
- Works offline once generated, apart from the font request.
- The chart script cannot change the board.
- The A4 file prints as fixed-size pages.

### Negative
- Each template is a large Python string of about 800 lines.
- The project title and copy are fixed in the templates.
- The page loads a Google Fonts stylesheet.

### Risks
- A change to the Trello data shape breaks the chart. No test checks the payload.
- See [R-13 and R-15 in the risks chapter](../architecture/11-risks-and-technical-debt.md).
