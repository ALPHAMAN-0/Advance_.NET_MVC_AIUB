# Advance .NET MVC course exercises: documentation

This repository holds seven small ASP.NET Core MVC web applications on .NET 10. They are course exercises, and each one shows one MVC topic. Six keep their data in memory, and one reads an Employee table from SQL Server.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components and code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the repository | [arc42 section 1, Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and the [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running the applications | [arc42 section 7, Deployment view](02-arc42/07-deployment-view.md) |
| Looking for a security issue | [arc42 section 11, Risks](02-arc42/11-risks-and-technical-debt.md), item R-01 |

## Other documentation

Not applicable: the `docs/` folder holds only the five pillars. Each application's own `Views` and `wwwroot` folders are part of the code, not of the documentation.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `8082cfe` | Whole repository. Converted from the earlier arc42 and ADR layout to the five pillars. Facts re-checked against the code. |
