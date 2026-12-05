# Architecture Decision Records

This folder records the significant technical decisions of Trello_SRE in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-python-standard-library-only.md) | Python standard library only | accepted | 2026-08-29 |
| [0003](0003-trello-as-schedule-store.md) | Trello as the schedule store | accepted | 2026-08-29 |
| [0004](0004-shared-trello-api-helper-module.md) | One shared Trello API helper module | accepted | 2026-08-29 |
| [0005](0005-create-only-builders-with-dry-run.md) | Create-only builders with dry-run | accepted | 2026-08-29 |
| [0006](0006-static-html-gantt-from-readonly-trello-data.md) | Static HTML Gantt from read-only Trello data | accepted | 2026-09-13 |
| [0007](0007-read-trello-credentials-from-env-file-and-environment.md) | Read Trello credentials from a local env file and environment variables | accepted | 2026-08-29 |

The dates are the earliest git evidence for each decision. ADR-0001 has no earlier evidence, so
its date is the day it was first recorded. [template.md](template.md) is the blank MADR 4.0
template.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change lands on `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
