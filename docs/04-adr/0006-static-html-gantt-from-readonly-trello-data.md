---
status: accepted
date: 2026-09-13
decision-makers: project maintainers
---

# Static HTML Gantt from read-only Trello data

## Context and Problem Statement

The team needs a visual Gantt chart of the live board, and a print-ready version for the course.
The chart must never change the board, so the script may only read. How should the chart be
produced and shown?

## Decision Drivers

* The chart must never write to Trello.
* The file must open directly in a browser, offline apart from fonts.
* The chart must be re-runnable at any time, and it must print as fixed-size pages.

## Considered Options

* A Python script that makes GET calls only and writes one self-contained HTML file
* A hosted page or a Trello Power-Up
* A static site generator or a JavaScript framework
* Export the board by hand after each change

## Decision Outcome

Chosen option: "A Python script that makes GET calls only and writes one self-contained HTML file",
because it reads the board with GET calls only, needs no server, and stays within the stdlib-only
rule in [ADR-0002](0002-python-standard-library-only.md).

### Consequences

* Good, because the chart script cannot change the board.
* Good, because the output works offline, apart from the font request.
* Good, because the A4 file prints as fixed-size pages.
* Bad, because each template is a large Python string of about 750 to 830 lines.
* Bad, because the project title and copy are fixed in the templates.
* Bad, because the page loads a Google Fonts stylesheet when it is opened.

### Confirmation

`trello_gantt_chart.py` calls `api("GET", ...)` only (`fetch_board`). The HTML is built by
`render` and `render_a4`, and the JSON is escaped (`</` becomes `<\/`) before it is inserted.

## Pros and Cons of the Options

### A hosted page or a Trello Power-Up

* Good, because it is always current, with no re-run needed (inferred).
* Bad, because it needs a server or hosting and a Power-Up setup (inferred).

### A static site generator or a JavaScript framework

* Good, because templates and components are easier to write (inferred).
* Bad, because it needs a build step and dependencies, which conflicts with [ADR-0002](0002-python-standard-library-only.md).

### Export the board by hand

* Good, because it needs no code.
* Bad, because a new export is needed after each change (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`trello_gantt_chart.py`, `trello_gantt_chart_template.py`, `trello_gantt_chart_a4_template.py`,
`README.md` (Visualize the roadmap, Print on A4). The chart script was first added on 2026-09-13.
The original reasoning is partly stated in the README; points marked (inferred) are reconstructed.
Risks R-13 and R-15 in arc42 §11 cover the template copy and the font request.
