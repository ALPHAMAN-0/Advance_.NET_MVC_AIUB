# 4. Solution strategy

This section gives the main technical choices, the reason for each, and the record that holds the decision.

| Goal or problem | Approach | Why (source) | Decision |
|-----------------|----------|--------------|----------|
| Teach ASP.NET Core MVC | ASP.NET Core MVC with Razor views on .NET 10 | All seven project files use the Web SDK and `AddControllersWithViews`. The course topic is MVC (inferred reason). | [ADR-0002](../04-adr/0002-build-exercises-as-aspnet-core-mvc-apps.md) |
| Keep each exercise independent | One solution and one web project per exercise. No shared library. | Seven `.slnx` files, each with one project, and no `ProjectReference` (inferred reason: each exercise runs alone) | [ADR-0003](../04-adr/0003-one-solution-per-exercise.md) |
| Keep early exercises simple | Static in-memory lists for IntroToMVC and ClassTask | Static lists in the IntroToMVC and ClassTask controllers | [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) |
| Teach a real query layer | EF Core 10 with SQL Server for DatabaseProblems | Only DatabaseProblems references EF Core. Its `TempDbContext` uses `UseSqlServer`. | [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) |
| Check input on the server and in the browser | Data annotations on model classes, checked with `ModelState.IsValid`. jquery-validation runs in the browser. | Attributes on the models in IntroToMVC, ClassTask and Module4 | [ADR-0005](../04-adr/0005-validate-input-with-data-annotations.md) |
| Routing | Conventional default route in every application, plus named and attribute routes in Part2 | `Part2/Part2/Program.cs` and the Part2 controllers | No ADR. Small teaching example. |
| User interface | Razor layouts with vendored Bootstrap, jQuery and jquery-validation | `_Layout.cshtml` and `_ValidationScriptsPartial.cshtml` in each application | No ADR. Default template. |
| Deployment | Run locally from the project. No container, no hosting. | No Dockerfile, no CI files, no publish profile | See [section 7](07-deployment-view.md) and the [deployment diagram](../03-c4-model/05-deployment.md). |

The trade-offs behind these choices are in [section 10](10-quality-requirements.md). The risks that come from them are in [section 11](11-risks-and-technical-debt.md).

**Evidence:** the seven `*.csproj` and `*.slnx` files, the `Program.cs` files, `DatabaseProblems/DatabaseProblems/Data/TempDbContext.cs`, the model classes with data annotations.
