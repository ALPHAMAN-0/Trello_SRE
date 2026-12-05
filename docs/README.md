# Trello_SRE: documentation

Trello_SRE is a set of Python 3 command-line scripts (standard library only) that create,
sync and read Trello boards for the Software Requirement Engineering course project,
Shasroy Bazaar. The scripts talk to the Trello REST API, read a hand-maintained task table
and CSV file, and write a Gantt chart as a self-contained HTML file.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running the scripts | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files sit outside `docs/` and were not changed by this documentation set:

- [README.md](../README.md): project overview, setup, usage and known gaps (the main user guide).
- [ARCHITECTURE.md](../ARCHITECTURE.md): short architecture summary with a directory map.
- [CLAUDE.md](../CLAUDE.md): commands and rules for working in the repository.
- [Instruction.md](../Instruction.md): an earlier setup note for generating ARCHITECTURE.md and component notes. It is a repository file, not a page of this documentation set.
- [EnvConfig.md](../EnvConfig.md), [TaskCSVFallback.md](../TaskCSVFallback.md), [PhaseBoardScript.md](../PhaseBoardScript.md), [GanttBoardScript.md](../GanttBoardScript.md), [GanttChartScript.md](../GanttChartScript.md): short note files, one per script or file, used by the earlier architecture summary.
- `Project/`: Word and PDF reports, a UML model document, and screenshots of the Trello board. These were not parsed, so they add no requirement rows.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `8fb4327` | Whole repository. Migrated from the 2026-12-05 layout (`docs/architecture/`, `docs/adr/`, `docs/requirements/`) to the five pillars. |
