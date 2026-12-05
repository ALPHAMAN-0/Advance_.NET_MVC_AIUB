# ADR-0005: Validate input with data annotations

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated evidence is in the repository.

## Context

Several exercises take form input: IntroToMVC (student create), ClassTask (student and enrollment forms) and Module4 (student create). The rules are things such as a required name, a range for credits and CGPA, an email address and a fixed ID format. The views already use tag helpers for error messages, and the layout loads jquery-validation.

## Decision

We declare input rules as data annotation attributes on model classes. Controllers check `ModelState.IsValid` and redisplay the form when it is invalid.

## Alternatives Considered

### Alternative 1: Manual checks in each controller action
- **Pros**: No attributes to learn. Full control over each message.
- **Cons**: Rules are repeated and are not shown in the model.
- **Why not**: Reason not stated in the repository. (inferred: the course teaches the attribute approach)

### Alternative 2: FluentValidation package
- **Pros**: Rules in code, with more options.
- **Cons**: An extra package for each exercise.
- **Why not**: The repository has no third-party validation package. (inferred)

### Alternative 3: Client-side checks only
- **Pros**: Instant feedback in the browser.
- **Cons**: A request can skip the browser checks, so the server must check too.
- **Why not**: Not enough on its own. (inferred)

## Consequences

### Positive
- Rules sit next to the fields, and the same rules run on the client and the server.
- Error messages come from the attributes.

### Negative
- Attributes are easy to put on the wrong property. The IntroToMVC model puts the name rules on the `id` property (R-05).
- The rules must be checked by hand, since no tests exist.

### Risks
- The Module4 create action checks the model but does not save it, so validation does not complete a workflow. See [section 11](../architecture/11-risks-and-technical-debt.md), R-03.
