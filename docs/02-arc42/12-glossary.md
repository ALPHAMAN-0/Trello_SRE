# 12. Glossary

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. See the [ADR index](../04-adr/README.md). |
| Board | A Trello board. Three boards are named in the README: the Gantt mirror, the phase board and the Shasroy Bazaar board. |
| Bucket | The one colour category the chart gives a card, from its labels (`CATEGORY_RULES`). Cards with no match go to Other. |
| Card | A Trello card for one task. The name starts with the card key. |
| Card key | A prefix and number at the start of a card name, such as `SRE-01`. |
| Checklist | A list of steps on a card. The phase board adds one checklist named "Steps" to each card. |
| C4 model | A way to draw architecture at four zoom levels. See the [C4 pages](../03-c4-model/README.md). |
| Create-only | The builders always make a new board. They do not update an existing one. |
| Dry-run | A run with the `--dry-run` flag. It prints the plan. The builders make no API calls in it. |
| Env file | The local `.env` file at the repository root, with the key and token. Read by the shared helper module. |
| Gantt chart | A chart of tasks against time. Here it is the generated HTML file. |
| High-risk | A label on a card that the chart shows with a warning marker. |
| Label | A coloured tag on a card. Labels group cards by kind of work. |
| List | A column on a Trello board, such as Backlog or Done. |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Milestone | A card with a fixed date, flagged by a Milestone label or MILESTONE in the title. |
| Phase | A workflow stage or an SDLC stage. The phase board uses workflow lists, and the reorg board uses SDLC phases. |
| Power-Up API key | The key Trello issues on its developer admin page. It identifies the app. |
| Rate limit | Trello's limit on requests. Over the limit, Trello answers HTTP 429. |
| RTM | Requirements traceability matrix. See the [matrix](../05-rtm/README.md). |
| SDLC | Software development life cycle. The reorg board uses eight SDLC phases. |
| Shasroy Bazaar | The product that the course project is about. The name is used in the code and the README. |
| Sprint | A DEV group, such as "S0 Foundation and DevOps", held in the card description (`**Sprint:**`). |
| Token | A Trello token that lets a script act for one user. It is set in the env file. |
| Track | The group a key belongs to. SRE is the course sprint, DEV is the build roadmap and BL is the post-v1 backlog. |
