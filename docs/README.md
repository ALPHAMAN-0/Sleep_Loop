# Sleep_Loop documentation

This folder holds the project documentation. The code is at the repo root.

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections). |
| [adr/](adr/README.md) | Architecture Decision Records: an index, a template and one file per decision. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: design, code, tests and status for each requirement. |

Existing notes at the repo root are not part of this folder and were not changed: [ARCHITECTURE.md](../ARCHITECTURE.md), [CLAUDE.md](../CLAUDE.md) and [README.md](../README.md).

## Docs as code
- Docs live in this repo, next to the code, as Markdown. Diagrams are Mermaid blocks.
- A change to behaviour changes the docs in the same pull request as the code.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Supersede it with a new one.
- Every new requirement gets a row in the traceability matrix.
- ADR dates stay `unknown` unless a repo file shows the date.

These docs were reconstructed from the code on 2026-12-05. Items marked (inferred) are not stated by the repo.
