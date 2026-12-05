# Documentation index

Last reviewed: 2026-12-05

This folder holds the design documentation for the repository. It follows docs-as-code: the documents are Markdown files in the same repository as the code.

The repository is a collection of seven small ASP.NET Core MVC applications for course exercises. Each application is self-contained. See the arc42 overview for details.

## What is in this folder

| Folder or file | Contents |
|----------------|----------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/README.md](adr/README.md) | Architecture Decision Records: the key technical choices and why they were made |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: requirement, design, code and verification |

Start with the [arc42 index](architecture/README.md).

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, written inline so they render on GitHub.
- A change that alters behaviour, structure or deployment updates the matching doc in the same pull request as the code.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Mark it superseded and write a new ADR.
- Every new requirement gets a row in the traceability matrix.
- If a doc and the code disagree, fix one of them in the same change.
