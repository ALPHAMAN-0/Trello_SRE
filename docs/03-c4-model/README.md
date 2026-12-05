# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows a software architecture as maps at different zoom
levels, like a map app. These pages are the single source for the diagrams. arc42 links here.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [01-system-context.md](01-system-context.md) | The system as one box, its user and the external systems it talks to | Everyone |
| 2 | [02-container.md](02-container.md) | The runnable parts (CLI scripts, data files, output file) and how they talk | Technical people |
| 3 | [03-component.md](03-component.md) | The modules inside each container (API client, builders, sync, chart templates) | Developers |
| 4 | [04-code.md](04-code.md) | Classes or entities. Not applicable here: there is no domain model in code. | Developers |
| + | [05-deployment.md](05-deployment.md) | Where the scripts run and which services they reach | Developers, operators |

A "container" in C4 is anything that runs or stores data separately. Here that means a Python
command-line tool, a data file or the generated HTML file. It is not a Docker container.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b><br/>[Person]"])
    s["<b>Software system</b><br/>[Software System]<br/>this one"]
    c["<b>Container</b><br/>[Container]"]
    k["<b>Component</b><br/>[Component]"]
    x["<b>External system</b><br/>[External System]"]
    d[("<b>Data store</b><br/>[Container: file]")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Notation rules used on every page: each element has a name, a type in brackets, a technology
(for containers and components) and a one-line responsibility. Each arrow has a verb-phrase
label and, where it matters, the protocol. Each diagram has a level heading and at most about
15 to 20 elements.

## Names used on every page

| Kind | Name | Level |
|------|------|-------|
| Person | Developer | 1 |
| Software system | Trello SRE Tools | 1 |
| Container | Board Scripts | 2 |
| Container | Chart Generator | 2 |
| Container | Task CSV File | 2 |
| Container | Env File | 2 |
| Container | Chart HTML File | 2 |
| Component | Trello API Client | 3 |
| Component | Env Loader | 3 |
| Component | Gantt Mirror Builder | 3 |
| Component | Phase Board Builder | 3 |
| Component | CSV Sync | 3 |
| Component | Phase Reorg Builder | 3 |
| Component | Board Reader | 3 |
| Component | Screen Template | 3 |
| Component | A4 Template | 3 |
| External system | Trello REST API | 1 |
| External system | Trello CSV Import | 1 |
| External system | Web Browser | 1 |
| External system | Google Fonts | 1 |

Course project managers and public readers use Trello directly, not the scripts. They are
described in [arc42 §3](../02-arc42/03-context-and-scope.md), not drawn here.
