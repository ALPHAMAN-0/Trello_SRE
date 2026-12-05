# Trello_SRE documentation

Trello_SRE is a set of Python scripts that create and read Trello boards for the
Software Requirement Engineering course project (Shasroy Bazaar). The docs in this
folder describe the scripts, their design and their known gaps.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, sections 1 to 12 |
| [adr/](adr/README.md) | Architecture Decision Records, with a template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) |

Existing notes at the repo root were not changed by these docs:

- [README.md](../README.md): project overview, setup, usage and known gaps.
- [ARCHITECTURE.md](../ARCHITECTURE.md): short architecture summary.
- [CLAUDE.md](../CLAUDE.md): commands and rules for working in the repo.

## Docs as code

These docs follow the docs-as-code rules used for this repo:

- Docs live in the repo next to the code. They are Markdown, and diagrams are Mermaid.
- A change to code that changes behaviour, structure or a decision is made in the
  same pull request as the matching doc change.
- A new architectural decision gets a new ADR in [adr/](adr/README.md). An accepted
  ADR is never rewritten. To change it, write a new ADR that supersedes it and mark
  the old one as superseded.
- Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
- File links are relative, so they work on GitHub without a build step.
