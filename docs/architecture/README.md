# arc42 architecture documentation

Last reviewed: 2026-12-05

This repository is a collection of seven standalone ASP.NET Core MVC web applications (.NET 10). Each application is one course exercise or module. Each one has its own controllers, models and Razor views, and none of them share code. Five applications use in-memory data, and one, DatabaseProblems, reads an Employee table from SQL Server through Entity Framework Core. The repository has no README, no CI workflow and no deployment files. The applications are meant to run on a developer machine.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Related: [ADR index](../adr/README.md), [requirements traceability matrix](../requirements/traceability-matrix.md).
