---
status: accepted
date: 2026-10-26
decision-makers: project maintainers
---

# Validate input with data annotations

## Context and Problem Statement

Several exercises take form input: IntroToMVC (student create), ClassTask (student and enrollment forms) and Module4 (student create). The rules are things such as a required name, a range for credits and CGPA, an email address and a fixed student ID format. How should the input rules be declared and checked?

## Considered Options

* Data annotation attributes on model classes, checked with `ModelState` (chosen)
* Manual checks in each controller action
* FluentValidation package
* Client-side checks only

## Decision Outcome

Chosen option: "Data annotation attributes on model classes, checked with `ModelState`", because the rules sit next to the fields, the same rules apply on the client and the server, and the course teaches this approach. The reason is not stated in the repository (inferred).

### Consequences

* Good, because the rules sit next to the fields, and the error messages come from the attributes.
* Good, because the client-side scripts (jquery-validation) use the same attributes.
* Bad, because attributes are easy to put on the wrong property. The IntroToMVC model puts the name rules on the `id` property (R-05 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because the rules must be checked by hand, since no tests exist.

### Confirmation

The IntroToMVC, ClassTask and Module4 controllers check `ModelState.IsValid` before they continue, and the model classes carry the attributes (for example `ClassTask/ClassTask/Models/EnrollmentModel.cs`). A new form uses data annotations unless a new ADR says otherwise.

## Pros and Cons of the Options

### Manual checks in each controller action

* Good, because no attributes need to be learned, and each message is fully controlled.
* Bad, because the rules are repeated and are not shown in the model (inferred).
* Not chosen: the reason is not stated in the repository (inferred: the course teaches the attribute approach).

### FluentValidation package

* Good, because the rules are written in code and there are more options (inferred).
* Bad, because it adds a package to each exercise (inferred).
* Not chosen: the repository has no third-party validation package (inferred).

### Client-side checks only

* Good, because the user gets instant feedback in the browser.
* Bad, because a request can skip the browser checks, so the server must check too (inferred).
* Not chosen: client-side checks are not enough on their own (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `IntroToMVC/IntroToMVC/Models/StudentModel.cs` (first added 2026-10-26, the earliest dated evidence), `ClassTask/ClassTask/Models/EnrollmentModel.cs`, `ClassTask/ClassTask/Models/StudentModel.cs`, `Module4/Module4/Models/student.cs`, and the `ModelState.IsValid` checks in their controllers. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Module4 checks its create form but does not save the student, so validation does not complete a workflow (R-03 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
