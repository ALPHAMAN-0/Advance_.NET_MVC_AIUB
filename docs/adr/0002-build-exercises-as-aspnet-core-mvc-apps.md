# ADR-0002: Build exercises as ASP.NET Core MVC apps on .NET 10

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated evidence is in the repository.

## Context

The repository is a set of course exercises about ASP.NET Core MVC. Every project file uses the Web SDK and targets `net10.0`. Each `Program.cs` calls `AddControllersWithViews`, and each application has controllers, models and Razor views. The exercises teach controllers, views, routing, forms and validation, so the framework must match the topic.

## Decision

We build each exercise as an ASP.NET Core MVC application with Razor views, targeting .NET 10.

## Alternatives Considered

### Alternative 1: ASP.NET Core Web API with a separate front end
- **Pros**: Matches modern API and single-page app designs.
- **Cons**: Needs a second project and a JavaScript front end for each exercise.
- **Why not**: The course topic is MVC, not APIs. (inferred)

### Alternative 2: ASP.NET Core Razor Pages
- **Pros**: Simpler page model with one file per page.
- **Cons**: Hides the controller and action structure that the exercises teach.
- **Why not**: The exercises teach controllers and actions. (inferred)

### Alternative 3: ASP.NET MVC 5 on .NET Framework
- **Pros**: Older course material may use it.
- **Cons**: Windows only, and the older hosting model.
- **Why not**: The repository targets .NET 10. Reason not stated in the repository. (inferred)

## Consequences

### Positive
- Each exercise follows the same layout, so readers can move between them.
- The cross-platform .NET 10 SDK can build and run the projects.

### Negative
- Each exercise needs the same boilerplate, such as the layout and the error page.

### Risks
- .NET 10 is a fixed target. Future SDK changes may break the projects, and nothing in the repository tests this.
