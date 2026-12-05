# arc42: architecture of Trello_SRE

Trello_SRE is a set of small Python 3 scripts (standard library only) in the repository root. Each
script does one job against the Trello REST API. Three of them build or sync boards, one reorders the
cards of a board into SDLC phases, and one renders a read-only Gantt chart as HTML. The helper
module `trello_gantt_board.py` holds the shared API client and the env loader. The architecture is
flat, with no server and no deployment.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Build and sync the course Trello boards, render the Gantt chart. Quality goals: safe re-runs, no install step, credentials stay local, readable output. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Python 3 with the standard library only, Trello REST API v1, rate limits, no tests or CI, relative working-directory paths. |
| 3 | [Context and scope](03-context-and-scope.md) | Developer runs the scripts; Trello, the CSV import, the browser and Google Fonts are the external interfaces. |
| 4 | [Solution strategy](04-solution-strategy.md) | Stdlib only, Trello as the schedule store, one shared helper, create-only builders, read-only static chart, env-file credentials. |
| 5 | [Building block view](05-building-block-view.md) | Helper module, three board scripts, chart generator with two templates, task CSV, env file. |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: create the phase board, sync CSV rows, refresh the chart, HTTP 429 retry. |
| 7 | [Deployment view](07-deployment-view.md) | Runs on a developer machine from the repo root. No hosting, no CI. Build and run commands and the three environment variables. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Query-string credentials, env-file loader, retry, create-only writes, escaped HTML output, fixed UTC dates. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Seven ADRs, from MADR adoption to the credentials decision. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and eight scenarios. Two are not met today (credentials ignore rule, one task table). |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | 18 items. Highest: env file not git-ignored, mismatched task keys, copies of the task data. |
| 12 | [Glossary](12-glossary.md) | Board, card key, track, sprint, label, dry-run, create-only, env file, token. |

## Quick tour

For a ten-minute overview, read §1 (goals), §3 (context), §4 (strategy) and §5 (building blocks),
then the [C4 Level 2 container diagram](../03-c4-model/02-container.md).

Nothing in these pages was run. The statements come from reading the source, the README and the
git history at commit `8fb4327`.
