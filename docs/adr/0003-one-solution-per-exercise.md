# ADR-0003: One solution per exercise

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated evidence is in the repository.

## Context

The repository has seven applications. Each has its own folder, a solution file (`.slnx`) with one project, and its own copies of the home controller, error model, layout, stylesheet and vendored libraries. No project refers to another. Each exercise may be opened and run alone.

## Decision

We keep each exercise as its own solution with one web project. We do not share code between exercises through a library.

## Alternatives Considered

### Alternative 1: One solution with all seven projects
- **Pros**: Open everything at once. One build.
- **Cons**: A large solution for a single exercise. Projects share names such as HomeController.
- **Why not**: Reason not stated in the repository. (inferred: the exercises are independent)

### Alternative 2: A shared class library for common code
- **Pros**: Less duplicated code, such as the error model and the home controller.
- **Cons**: Each exercise then depends on the library, so it is harder to read on its own.
- **Why not**: Reason not stated in the repository. (inferred: the exercises are meant to stand alone)

## Consequences

### Positive
- Each exercise runs and reads on its own.
- A broken exercise does not stop the others from building.

### Negative
- Common code is copied seven times, so a fix must be repeated (see [section 11](../architecture/11-risks-and-technical-debt.md), R-12).

### Risks
- The copies can drift apart over time.
