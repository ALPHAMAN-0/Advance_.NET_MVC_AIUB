# 4. Solution strategy

| Area | Choice | Why (source) | Record |
|------|--------|--------------|--------|
| Framework | ASP.NET Core MVC with Razor views on .NET 10 | All seven project files use the Web SDK and `AddControllersWithViews` (inferred reason: the course topic is MVC) | [ADR-0002](../adr/0002-build-exercises-as-aspnet-core-mvc-apps.md) |
| Repository layout | One solution and one web project per exercise, no shared library | Seven `.slnx` files, each with one project (inferred reason: each exercise runs alone) | [ADR-0003](../adr/0003-one-solution-per-exercise.md) |
| Data storage | Static in-memory lists for four applications. EF Core with SQL Server for DatabaseProblems. | Static lists in IntroToMVC and ClassTask controllers. Only DatabaseProblems references EF Core. | [ADR-0004](../adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) |
| Input validation | Data annotations on model classes, checked with `ModelState` | Attributes on the models in IntroToMVC, ClassTask and Module4 | [ADR-0005](../adr/0005-validate-input-with-data-annotations.md) |
| Routing | Conventional default route, plus named routes and attribute routes in Part2 | `Part2/Part2/Program.cs` and the Part2 controllers | No ADR. Small teaching example. |
| User interface | Razor layouts with vendored Bootstrap, jQuery and jquery-validation | `_Layout.cshtml` and `_ValidationScriptsPartial.cshtml` in each application | No ADR. Default template. |
| Deployment | Run locally from the project, no container or hosting | No Dockerfile, no CI files, no publish profile | See [section 7](07-deployment-view.md). |

Quality trade-offs behind these choices are in [section 10](10-quality-requirements.md).
