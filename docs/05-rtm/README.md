# Requirements Traceability Matrix

The requirements below come from the README (features, setup, usage and known gaps), from the
root ARCHITECTURE.md and CLAUDE.md, and from what the code does. No written requirements document
exists in the repository. Rows taken from code alone are marked `Inferred from code`. The
`Project/` folder (Word and PDF reports, a UML document and screenshots) was not parsed, so it adds
no rows. Traced against commit `8fb4327` on 2026-12-06, by reading the source only. Nothing was run.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Create a 3-list Gantt mirror board with 28 task cards, labels and owners | `README.md` (Files) | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-trello-as-schedule-store.md) | `trello_gantt_board.py` | None (no automated test) | Implemented |
| FR-02 | Create a 6-list phase board with category labels, a checklist on each card and due dates | `README.md` (Files, Board structure) | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-create-only-builders-with-dry-run.md) | `trello_phase_board.py` | None (no automated test) | Implemented |
| FR-03 | Print the creation plan with `--dry-run`, with no API calls in the two builders | `README.md` (Usage) | [§6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-create-only-builders-with-dry-run.md) | `trello_phase_board.py`, `trello_gantt_board.py` | None (no automated test) | Implemented |
| FR-04 | Read the Trello key and token from a local env file, with real environment variables taking precedence | `README.md` (Setup) | [§8](../02-arc42/08-crosscutting-concepts.md), [ADR-0007](../04-adr/0007-read-trello-credentials-from-env-file-and-environment.md) | `trello_gantt_board.py` | None (no automated test) | Implemented |
| FR-05 | Add CSV rows that are not yet on the board as cards, skipping keys already present | `README.md` (Files) | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-create-only-builders-with-dry-run.md) | `trello_sync_cards.py`, `sre_tasks_trello.csv` | None (no automated test) | Implemented |
| FR-06 | Clone every card of the phase source board into a new board grouped by eight SDLC phases, without changing the source | `README.md` (Files) | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md) | `trello_phase_reorg_board.py` | None (no automated test) | Implemented |
| FR-07 | Render the Shasroy Bazaar board as a self-contained, interactive Gantt chart in HTML | `README.md` (Visualize the roadmap) | [§5](../02-arc42/05-building-block-view.md), [ADR-0006](../04-adr/0006-static-html-gantt-from-readonly-trello-data.md) | `trello_gantt_chart.py`, `trello_gantt_chart_template.py` | None (no automated test) | Implemented |
| FR-08 | Render a paginated A4-landscape version of the Gantt chart for printing | `README.md` (Print on A4) | [ADR-0006](../04-adr/0006-static-html-gantt-from-readonly-trello-data.md) | `trello_gantt_chart.py`, `trello_gantt_chart_a4_template.py` | None (no automated test) | Implemented |
| FR-09 | Keep the chart script read-only, with GET calls only | `README.md` (Visualize the roadmap) | [§6](../02-arc42/06-runtime-view.md), [ADR-0006](../04-adr/0006-static-html-gantt-from-readonly-trello-data.md) | `trello_gantt_chart.py` | None (no automated test) | Implemented |
| FR-10 | Give each card one category colour from its labels, and flag milestones and high-risk cards | `README.md` (Visualize the roadmap); `CATEGORY_RULES` in code | [§5](../02-arc42/05-building-block-view.md) | `trello_gantt_chart.py` | None (no automated test) | Implemented |
| FR-11 | Render the chart from another board with `--board-id` and write it to a chosen path with `--out` | `README.md` (Visualize the roadmap) | [§5](../02-arc42/05-building-block-view.md) | `trello_gantt_chart.py` | None (no automated test) | Implemented |
| FR-12 | Show the chart's tasks in a table view as well as the bars | Inferred from code (`Table view` toggle in the screen template) | [§10](../02-arc42/10-quality-requirements.md#quality-scenarios) | `trello_gantt_chart_template.py` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Use only the Python standard library, with no install step | `README.md` (line 5) | [ADR-0002](../04-adr/0002-python-standard-library-only.md), [§2](../02-arc42/02-architecture-constraints.md) | `trello_gantt_board.py`, `trello_phase_board.py`, `trello_sync_cards.py`, `trello_phase_reorg_board.py`, `trello_gantt_chart.py` | None (no automated test) | Implemented |
| NFR-02 | Retry Trello HTTP 429 responses up to five times with growing waits, and stop with a readable message on other errors | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§6](../02-arc42/06-runtime-view.md) | `trello_gantt_board.py` | None (no automated test) | Implemented |
| NFR-03 | Keep the local env file, which holds the Trello key and token, out of version control | `README.md` (Files, Setup) | [§8](../02-arc42/08-crosscutting-concepts.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-01) | `.gitignore` | None (no automated test) | Partial |
| NFR-04 | Escape card text in the generated HTML so a title cannot end the script block or inject markup | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md), [§10](../02-arc42/10-quality-requirements.md) (QS-05) | `trello_gantt_chart_template.py`, `trello_gantt_chart_a4_template.py` | None (no automated test) | Implemented |
| NFR-05 | Do not print the key or token in API error messages | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md) | `trello_gantt_board.py` | None (no automated test) | Implemented |

NFR-03 is `Partial`. The loader that reads the env file exists in `trello_gantt_board.py`. The
ignore rule is missing from `.gitignore`. The file has no env-file entry, and the cleanup commit
`d73fa3e` removed a different entry (`config.bat`). The README says the env file is ignored.

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 17 (12 FR, 5 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 16 / 1 / 0 / 0 / 0 |

New IDs added in this run: FR-11, FR-12, NFR-05 (found in the code, not in the earlier matrix).

## Gaps

- **No automated test:** all 17 rows. The repository has no test files, no lint configuration and no CI workflow.
- **Partial:** NFR-03. The env file is not in `.gitignore`. See arc42 §11, R-01.
- **Known gap in the README, not a requirement row:** no update or delete path. Fixing a card after creation means editing it in Trello by hand, or writing a one-off `PUT /cards/{id}` call.
- **Code present, but not active:** member auto-assignment (`USERNAMES` is empty in both builders, so the lookup never runs).
- **Dry-run is not API-free everywhere:** the sync script, the phase reorg script and the chart script make GET calls in dry-run. README and CLAUDE.md say dry-run makes zero API calls. See arc42 §11, R-05.
- **Documented but different in code:** the README says the CSV holds "the same 28 tasks". The file has 99 data rows (SRE, DEV and BL). See arc42 §11, R-03.
- **Planned in the CSV, not in this repo:** the DEV and BL rows describe a separate app (a Spring Boot and Angular stack, due from 15 Sep to 19 Dec 2026). None of that code is here, so no FR or NFR row covers it.
