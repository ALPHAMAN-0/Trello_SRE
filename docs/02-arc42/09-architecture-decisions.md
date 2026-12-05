# 9. Architecture decisions

Each decision is an ADR in [../04-adr/](../04-adr/README.md). Accepted ADRs are not rewritten. A
changed decision gets a new ADR that supersedes the old one.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-python-standard-library-only.md) | Python standard library only | accepted | 2026-08-29 |
| [0003](../04-adr/0003-trello-as-schedule-store.md) | Trello as the schedule store | accepted | 2026-08-29 |
| [0004](../04-adr/0004-shared-trello-api-helper-module.md) | One shared Trello API helper module | accepted | 2026-08-29 |
| [0005](../04-adr/0005-create-only-builders-with-dry-run.md) | Create-only builders with dry-run | accepted | 2026-08-29 |
| [0006](../04-adr/0006-static-html-gantt-from-readonly-trello-data.md) | Static HTML Gantt from read-only Trello data | accepted | 2026-09-13 |
| [0007](../04-adr/0007-read-trello-credentials-from-env-file-and-environment.md) | Read Trello credentials from a local env file and environment variables | accepted | 2026-08-29 |

The dates are the earliest git evidence for each decision (the first commit that added the code
the decision shapes). ADR-0001 has no earlier evidence, so its date is the day it was first recorded.

**Evidence:** `docs/04-adr/` (the records above), `git log` for the first commits that add each file.
