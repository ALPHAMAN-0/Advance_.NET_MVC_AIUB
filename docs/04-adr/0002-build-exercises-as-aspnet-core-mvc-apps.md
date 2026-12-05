---
status: accepted
date: 2026-10-26
decision-makers: project maintainers
---

# Build exercises as ASP.NET Core MVC apps on .NET 10

## Context and Problem Statement

The repository is a set of course exercises about ASP.NET Core MVC. Every project file uses the Web SDK (`Microsoft.NET.Sdk.Web`) and targets `net10.0`. Each `Program.cs` calls `AddControllersWithViews`, and each application has controllers, models and Razor views. The exercises teach controllers, views, routing, forms and validation. Which framework and runtime should each exercise use?

## Considered Options

* ASP.NET Core MVC with Razor views on .NET 10
* ASP.NET Core Web API with a separate front end
* ASP.NET Core Razor Pages
* ASP.NET MVC 5 on .NET Framework

## Decision Outcome

Chosen option: "ASP.NET Core MVC with Razor views on .NET 10", because the exercises teach the MVC pattern, and the .NET 10 SDK builds and runs every project. The reason for choosing .NET 10 is not stated in the repository (inferred).

### Consequences

* Good, because each exercise follows the same layout, so readers can move between them.
* Good, because the cross-platform .NET 10 SDK can build and run the projects.
* Bad, because each exercise repeats the same boilerplate, such as the layout and the error page (see [ADR-0003](0003-one-solution-per-exercise.md)).

### Confirmation

All seven `.csproj` files use `Microsoft.NET.Sdk.Web` with `<TargetFramework>net10.0</TargetFramework>`. A new exercise that uses another framework or runtime needs a new ADR.

## Pros and Cons of the Options

### ASP.NET Core Web API with a separate front end

* Good, because it matches modern API and single-page app designs.
* Bad, because each exercise needs a second project and a JavaScript front end (inferred).
* Not chosen, because the course topic is MVC, not APIs (inferred).

### ASP.NET Core Razor Pages

* Good, because the page model is simpler, with one file per page.
* Bad, because it hides the controller and action structure that the exercises teach (inferred).

### ASP.NET MVC 5 on .NET Framework

* Good, because older course material may use it (inferred).
* Bad, because it is Windows only and uses an older hosting model (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `IntroToMVC/IntroToMVC/IntroToMVC.csproj` (first added 2026-10-26, the earliest dated evidence), `Part1/Part1/Part1.csproj`, `Part2/Part2/Part2.csproj` and the other `*.csproj` files, and each `Program.cs` (`AddControllersWithViews`). The original reasoning was not recorded; points marked (inferred) are reconstructed.
