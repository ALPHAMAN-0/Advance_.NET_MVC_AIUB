# arc42 architecture documentation

This repository is a collection of seven small, standalone ASP.NET Core MVC web applications on .NET 10. Each application is one course exercise, with its own controllers, models and Razor views. The applications share no code. Six of them keep their data in memory. The seventh, DatabaseProblems, reads an `Employee` table from SQL Server through Entity Framework Core. The applications are meant to run on a developer machine. The repository has no README, no CI workflow and no deployment files.

The diagrams are in the [C4 model](../03-c4-model/README.md). The decisions are in the [ADR index](../04-adr/README.md), and the requirements are in the [traceability matrix](../05-rtm/README.md).

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Seven course exercises, the quality goals and the stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | .NET 10, ASP.NET Core MVC, SQL Server only for one application, vendored front-end libraries |
| 3 | [Context and scope](03-context-and-scope.md) | A learner on localhost, and one external SQL Server database |
| 4 | [Solution strategy](04-solution-strategy.md) | One solution per exercise, in-memory data, data annotations for input checks |
| 5 | [Building block view](05-building-block-view.md) | The seven applications and their controllers, models and views |
| 6 | [Runtime view](06-runtime-view.md) | Three request flows: the senior employees list, the enrollment form and the create-student form |
| 7 | [Deployment view](07-deployment-view.md) | Local runs on a developer machine, with ports and configuration names |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Routing, validation, anti-forgery, error handling, persistence and security |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Five ADRs, four of them backfilled from the code |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and five scenarios, none with a measured target |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Fifteen items, the most serious being a committed database password |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and in these docs |

## Quick tour

For a ten-minute overview, read section 1 (purpose and goals), section 3 (context), section 4 (solution strategy) and section 5 (building blocks). The C4 [container view](../03-c4-model/02-container.md) shows the same structure as a diagram.

Note: a committed database connection string with a password is listed as risk R-01 in section 11. Rotate that password before anything else.
