# 7. Deployment view

The scripts are not deployed. There is no server, container image, hosting target or CI workflow.
Each script runs on a developer machine with Python 3, from the repository root. The output is a
Trello board or a local HTML file. The [C4 deployment diagram](../03-c4-model/05-deployment.md)
shows this.

## Infrastructure

| Element | Where it runs | Evidence |
|---------|---------------|----------|
| Board Scripts, Chart Generator | Developer machine, Python 3, from the repository root | `README.md` (Usage, Visualize) |
| Env File | Repository root on the same machine, not in the repository | `trello_gantt_board.py` (`load_env`) |
| Trello REST API | Trello cloud, HTTPS | `trello_gantt_board.py` (`API`) |
| Chart HTML File | Working directory, opened in a local browser | `README.md`, `.gitignore` |

## Environments

Only one environment is visible: the developer machine. The boards live in Trello. The phase
board, the Gantt mirror board and the Shasroy Bazaar board are separate boards, not environments.
The README says the Gantt mirror and phase boards are private, and the Shasroy Bazaar board is
public.

## Build and run

There is no build step, package install, test command or lint command. The README documents these
commands. They were not run for this documentation.

```bash
python3 trello_phase_board.py --dry-run     # print the plan, no API calls
python3 trello_phase_board.py               # create the board (create-only)
python3 trello_gantt_board.py --dry-run     # same for the Gantt mirror board
python3 trello_sync_cards.py --dry-run      # read the board and the CSV, print what would be added
python3 trello_phase_reorg_board.py --dry-run
python3 trello_gantt_chart.py               # write trello_gantt_chart.html (GET calls only)
python3 trello_gantt_chart.py --a4          # write trello_gantt_chart_a4.html
```

Setup steps from the README: create a Power-Up API key and a token on the Trello developer admin
page, and put them in the env file at the repository root (see the README for the names).

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| `TRELLO_KEY` | Power-Up API key, sent with every request | Yes |
| `TRELLO_TOKEN` | Token for the user, sent with every request | Yes |
| `TRELLO_SECRET` | Documented in the README and loaded from the env file, but no code reads it | No |

Real environment variables win over the env file. Only `trello_gantt_board.py` checks that the key
and token are set (`Set TRELLO_KEY and TRELLO_TOKEN first`). The other scripts do not check, so a
missing value shows up as a Trello API error.

**Evidence:** `README.md` (Setup, Usage, Visualize), `trello_gantt_board.py` (`load_env`, `KEY`,
`TOKEN`, `main`), `trello_gantt_chart.py`, `.gitignore`.
