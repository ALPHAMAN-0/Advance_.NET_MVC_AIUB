---
status: accepted
date: 2026-10-26
decision-makers: project maintainers
---

# One solution per exercise

## Context and Problem Statement

The repository has seven applications. Each has its own folder, a solution file (`.slnx`) that holds one project, and its own copies of the home controller, error model, layout, stylesheet and vendored libraries. No project refers to another. Each exercise can be opened and run alone. How should the seven exercises be grouped into solutions and shared code?

## Considered Options

* One solution per exercise, with one web project each (chosen)
* One solution with all seven projects
* A shared class library for common code

## Decision Outcome

Chosen option: "One solution per exercise, with one web project each", because each exercise can then be opened, built and run on its own, and a broken exercise does not stop the others from building. The reason is not stated in the repository (inferred: the exercises are meant to stand alone).

### Consequences

* Good, because each exercise runs and reads on its own.
* Good, because a broken exercise does not stop the others from building.
* Bad, because common code is copied seven times, so a fix must be repeated (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md), R-12).

### Confirmation

The repository has seven `.slnx` files, one per application, and no `.csproj` contains a `ProjectReference`. A new exercise follows the same layout, or gets a new ADR.

## Pros and Cons of the Options

### One solution with all seven projects

* Good, because everything opens and builds at once.
* Bad, because one exercise must load a large solution, and the projects share names such as `HomeController` (inferred from the code).
* Not chosen: the reason is not stated in the repository (inferred).

### A shared class library for common code

* Good, because the duplicated code, such as the error model and the home controller, is kept in one place.
* Bad, because each exercise then depends on the library, so it is harder to read on its own (inferred).
* Not chosen: the reason is not stated in the repository (inferred: the exercises are meant to stand alone).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the seven solution files, for example `IntroToMVC/IntroToMVC.slnx` (first added 2026-10-26, the earliest dated evidence), and the absence of `ProjectReference` in the `.csproj` files. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Duplicated code is listed as risk R-12 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md).
