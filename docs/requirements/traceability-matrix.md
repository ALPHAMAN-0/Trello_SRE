# Requirements traceability matrix

## 1. Sources and status legend

**Sources.** No requirements document exists in the repo. The requirements below come from the
README (features, setup, usage and known gaps), from the root ARCHITECTURE.md and CLAUDE.md,
and from what the code does. Rows taken from code alone are marked `Inferred from code`.
The Project folder holds Word, PDF and photo files. They were not parsed, so they add no rows.

**Status legend.**

- `Implemented`: the code for the requirement is present, by static reading. Nothing was run,
  so live Trello behaviour is not confirmed.
- `Partial`: the requirement is partly in the code. A part is missing.
- `Not implemented`: the README or code describes it, but the code is missing.
- `Unverified`: the code cannot show whether it works from static reading alone.

## 2. Main table

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Create a 3-list Gantt mirror board with 28 task cards, labels, owners and dates | README.md (Boards, Files) | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-trello-as-schedule-store.md) | `trello_gantt_board.py` | None (no automated test) | Implemented |
| FR-02 | Create a 6-list phase board with category labels, a checklist on each card and due dates | README.md (Files, Board structure) | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-create-only-builders-with-dry-run.md) | `trello_phase_board.py` | None (no automated test) | Implemented |
| FR-03 | Print the creation plan with `--dry-run`, with no write calls | README.md (Usage) | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-create-only-builders-with-dry-run.md) | `trello_phase_board.py`, `trello_gantt_board.py` | None (no automated test) | Implemented |
| FR-04 | Read the Trello key and token from a local env file, with real environment variables taking precedence | README.md (Setup) | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-shared-trello-api-helper-module.md) | `trello_gantt_board.py` | None (no automated test) | Implemented |
| FR-05 | Add CSV rows that are not yet on the board as cards, skipping keys already present | README.md (Files) | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-create-only-builders-with-dry-run.md) | `trello_sync_cards.py`, `sre_tasks_trello.csv` | None (no automated test) | Implemented |
| FR-06 | Clone every card of the Shasroy Bazaar board into a new board grouped by eight SDLC phases, without changing the source | README.md (Files) | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `trello_phase_reorg_board.py` | None (no automated test) | Implemented |
| FR-07 | Render the Shasroy Bazaar board as a self-contained, interactive Gantt chart in HTML | README.md (Visualize the roadmap) | [§5](../architecture/05-building-block-view.md), [ADR-0006](../adr/0006-static-html-gantt-from-readonly-trello-data.md) | `trello_gantt_chart.py`, `trello_gantt_chart_template.py` | None (no automated test) | Implemented |
| FR-08 | Render a paginated A4-landscape version of the Gantt chart for printing | README.md (Print on A4) | [ADR-0006](../adr/0006-static-html-gantt-from-readonly-trello-data.md) | `trello_gantt_chart.py`, `trello_gantt_chart_a4_template.py` | None (no automated test) | Implemented |
| FR-09 | Keep the chart script read-only, with GET calls only | README.md (Visualize the roadmap) | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-static-html-gantt-from-readonly-trello-data.md) | `trello_gantt_chart.py` | None (no automated test) | Implemented |
| FR-10 | Give each card one category colour from its labels, and flag milestones and high-risk cards | README.md (Visualize the roadmap); CATEGORY_RULES in code | [§5](../architecture/05-building-block-view.md) | `trello_gantt_chart.py` | None (no automated test) | Implemented |
| NFR-01 | Use only the Python standard library, with no install step | README.md (line 5) | [ADR-0002](../adr/0002-python-standard-library-only.md), [§2](../architecture/02-architecture-constraints.md) | `trello_gantt_board.py`, `trello_phase_board.py`, `trello_sync_cards.py`, `trello_phase_reorg_board.py`, `trello_gantt_chart.py` | None (no automated test) | Implemented |
| NFR-02 | Retry Trello HTTP 429 responses up to five times with growing waits, and stop with a readable message on other errors | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§6](../architecture/06-runtime-view.md) | `trello_gantt_board.py` | None (no automated test) | Implemented |
| NFR-03 | Keep the local env file, which holds the Trello key and token, out of version control | README.md (Files, Setup) | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) (R-01) | `.gitignore` | None (no automated test) | Partial |
| NFR-04 | Escape card text in the generated HTML so a title cannot end the script block or inject markup | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) (QS-05) | `trello_gantt_chart_template.py`, `trello_gantt_chart_a4_template.py` | None (no automated test) | Implemented |

NFR-03 is `Partial`. The loader that reads the env file exists in `trello_gantt_board.py`. The
ignore rule is missing from `.gitignore`, and the README says the file is ignored.

## 3. Coverage summary

- Requirements: 14 in total, 10 functional (FR) and 4 non-functional (NFR).
- With automated tests: 0 of 14. The repo has no test files.
- Implemented: 13. Partial: 1 (NFR-03). Not implemented: 0. Unverified: 0.
- Nothing was executed, so `Implemented` means the code is present, not that a run succeeded.

## 4. Gaps

**Requirements without tests.** All 14 rows. See [§11](../architecture/11-risks-and-technical-debt.md), item R-11.

**Partial requirement.** NFR-03: the env file is not in `.gitignore`. See R-01.

**Documented but missing or different in code.**

- The README says the CSV holds "the same 28 tasks". The file has 99 data rows: 28 SRE, 66 DEV and 5 BL. See R-03.
- The README and CLAUDE.md say dry-run makes zero API calls. That holds for the two creation scripts. The sync, reorg and chart scripts make GET calls in dry-run. See R-05.
- The sync script sets its board ID to the phase board ID, but its comment calls that ID the Shasroy Bazaar board. The README gives that ID to the phase board. See R-06.
- The README lists "Update a card after creation" as a gap. No code path exists for it.
- The auto-assignment of members is in the code, but `USERNAMES` is empty in both board scripts, so it never runs.

**Planned in the CSV, not in this repo.** DEV-01 to DEV-66 and BL-01 to BL-05 describe a
separate app with a Spring Boot and Angular stack, due from 15 Sep to 19 Dec 2026. None of that code is in this repo.
These rows are tracked as Trello cards and CSV rows only, so no FR or NFR row covers them.
