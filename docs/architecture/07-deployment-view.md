# 7. Deployment view

## How it runs

Trello_SRE is not deployed. There is no server, container, hosting target or CI workflow.
Each script runs on a developer machine with Python 3, from the repo root. The output is
a file or a Trello board.

```mermaid
flowchart TD
    dev["Developer machine with Python 3"] -->|"runs scripts from repo root"| scripts["Python scripts"]
    scripts -->|"HTTPS"| trello["Trello cloud"]
    scripts -->|"writes"| html["Generated HTML files"]
    html -->|"opened locally"| browser["Browser on the same machine"]
```

## Setup steps

These are the steps from the README:

1. Create a Power-Up API key and a token at the Trello developer admin page.
2. Put the key and token in the local env file at the repo root, with the names below.
3. Run `python3 trello_phase_board.py --dry-run` first, then run it without the flag.

## Environment variables

| Name | Used by | Required | Notes |
|------|---------|----------|-------|
| TRELLO_KEY | Every script that calls the API | Yes | Read by the shared helper module. |
| TRELLO_TOKEN | Every script that calls the API | Yes | Read by the shared helper module. |
| TRELLO_SECRET | Not read by any script | No | Documented in the README and loaded into the environment, but no code path uses it. |

A real environment variable wins over a value in the local env file. Only
`trello_gantt_board.py` checks that the key and token are set. The other scripts do not
check, so a missing value shows up as a Trello API error.

## Generated files

| File | Written by | Git-ignored |
|------|-----------|-------------|
| trello_gantt_chart.html | Gantt chart script | Yes, listed in the repo .gitignore |
| trello_gantt_chart_a4.html | Gantt chart script with the A4 flag | Yes, listed in the repo .gitignore |

## Build and test

No build step, package install, test command or lint command exists. The README does not
list any. Run a script with `--dry-run` to check the plan without changing anything.
