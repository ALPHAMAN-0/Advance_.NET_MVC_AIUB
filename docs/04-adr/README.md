# Architecture Decision Records

This folder records the significant technical decisions of this repository in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted. Each record states the context, the options that were considered and the chosen option, with its consequences.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-build-exercises-as-aspnet-core-mvc-apps.md) | Build exercises as ASP.NET Core MVC apps on .NET 10 | accepted | 2026-10-26 |
| [0003](0003-one-solution-per-exercise.md) | One solution per exercise | accepted | 2026-10-26 |
| [0004](0004-in-memory-data-and-ef-core-for-database-exercise.md) | In-memory data, and EF Core with SQL Server for the database exercise | accepted | 2026-10-26 |
| [0005](0005-validate-input-with-data-annotations.md) | Validate input with data annotations | accepted | 2026-10-26 |

ADRs 0002 to 0005 were backfilled from the code on 2026-12-05. Their dates are the earliest git evidence for each decision. The reasons that the repository does not state are marked `(inferred)` in each record.

The arc42 section that lists the decisions is [section 9](../02-arc42/09-architecture-decisions.md). Start from the [template](template.md) for a new record.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title-in-kebab-case.md`.
2. Fill it in with `status: proposed`, and commit it in the same commit (or pull request) as the code change.
3. Set `status: accepted` once the change is in, and add a row to this table and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Do not change the content of the old ADR.
