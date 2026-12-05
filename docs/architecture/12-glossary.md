# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| Board | A Trello board. Three boards are named in the README: the Gantt mirror, the phase board and the Shasroy Bazaar board. |
| List | A column on a Trello board, such as Backlog or Done. |
| Card | A Trello card for one task. The name starts with the card key. |
| Card key | A prefix and number at the start of a card name, such as SRE-01. |
| Track | The group a key belongs to. SRE is the course sprint, DEV is the build roadmap and BL is the post-v1 backlog. |
| Sprint | A DEV group, such as S0 Foundation and DevOps, held in the card description. |
| Label | A coloured tag on a card. Labels group cards by kind of work. |
| Checklist | A list of steps on a card. The phase board adds one checklist named Steps to each card. |
| Milestone | A card with a fixed date, flagged by a Milestone label or MILESTONE in the title. |
| High-risk | A label on a card that the chart shows with a warning marker. |
| Bucket | The one colour category the chart gives a card, from its labels. Cards with no match go to Other. |
| Gantt chart | A chart of tasks against time. Here it is the generated HTML file. |
| SDLC | Software development life cycle. The reorg board uses eight SDLC phases. |
| Phase | A workflow or SDLC stage. The phase board uses workflow lists, and the reorg board uses SDLC phases. |
| Dry-run | A run with the `--dry-run` flag. It prints the plan and, for the builders, makes no API calls. |
| Create-only | The builders always make a new board. They do not update an existing one. |
| Power-Up API key | The key Trello issues on its developer admin page. It identifies the app. |
| Token | A Trello token that lets a script act for one user. It is set in the env file. |
| Env file | The local file at the repo root with the key and token. It is read by the shared helper module. |
| Rate limit | Trello's limit on requests. Over the limit, Trello answers HTTP 429. |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
| ADR | Architecture Decision Record. See [the ADR index](../adr/README.md). |
| Shasroy Bazaar | The product that the course project is about. The name is used in the code and the README. |
