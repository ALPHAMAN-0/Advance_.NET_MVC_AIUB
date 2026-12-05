# 9. Architecture decisions

The significant decisions are recorded as MADR records in the [ADR folder](../04-adr/README.md). The table lists every one of them.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-build-exercises-as-aspnet-core-mvc-apps.md) | Build exercises as ASP.NET Core MVC apps on .NET 10 | accepted | 2026-10-26 |
| [0003](../04-adr/0003-one-solution-per-exercise.md) | One solution per exercise | accepted | 2026-10-26 |
| [0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | In-memory data, and EF Core with SQL Server for the database exercise | accepted | 2026-10-26 |
| [0005](../04-adr/0005-validate-input-with-data-annotations.md) | Validate input with data annotations | accepted | 2026-10-26 |

ADRs 0002 to 0005 were backfilled from the code on 2026-12-05. Their dates are the earliest git evidence for each decision, so they are no longer `unknown`.

**Evidence:** `docs/04-adr/`, the first commit that added each application (`git log --diff-filter=A`).
