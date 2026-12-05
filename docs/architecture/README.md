# Architecture (arc42)

This folder holds the architecture of Trello_SRE in the arc42 template (https://arc42.org),
one file per section.

Trello_SRE is a small, flat set of Python 3 command-line scripts with no third-party
packages. Four scripts build or update Trello boards through the Trello REST API.
One script reads a board and writes a self-contained Gantt chart as HTML. A shared
helper module holds the API calls and the local env-file loader. A CSV file holds the
task list as a manual import fallback.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decision records are in [../adr/README.md](../adr/README.md). Requirements are in
[../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
