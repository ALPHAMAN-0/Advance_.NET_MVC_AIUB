# 10. Quality requirements

This section shows the qualities that the repository aims at, with scenarios that a reviewer can check. The repository defines no numeric targets, service levels or measurements, so each scenario has the measure `Target not defined`. The scenarios describe the intended behaviour, inferred from the code and the course context.

## Quality tree

```mermaid
flowchart LR
    q["Quality"]
    q --> learn["Usability: learnability"]
    q --> maint["Maintainability"]
    q --> correct["Functional correctness"]
    q --> sec["Security"]
    learn --> qs1["QS-01"]
    maint --> qs1b["Each application builds alone"]
    correct --> qs2["QS-02, QS-03"]
    sec --> qs4["QS-04, QS-05"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Usability: learnability | A reader opens one application and finds the controller, model and view for one topic in a few files. | Target not defined. Check: count the files in an application folder. | Quality goal 1 in [section 1](01-introduction-and-goals.md) (no NFR ID) |
| QS-02 | Functional correctness | A learner opens each page listed in the controllers, and the page renders. | Target not defined. Check: run each application and open each route. Not done for this document. | FR-01 to FR-16 |
| QS-03 | Functional correctness | A learner submits a form with invalid data, and the form shows the error messages next to the fields. | Target not defined. Check: post invalid values to each form. | NFR-01 |
| QS-04 | Security | A reviewer scans the repository for secrets before a push. | Target not defined. Check: run a secret scanner over the committed files and the history. | NFR-04 |
| QS-05 | Security | A learner posts a form without a token to a protected action, and the request is refused. | Target not defined. Check: post to the ClassTask enrollment action without the token. | NFR-02 |

## Current status

- QS-01 is met for most applications. Module4 has no views for its Index and create actions.
- QS-02 is not met for the Module3 list page (partial name mismatch, R-02), the Module4 Index and create actions (R-03), and the Part2 blog default action (R-04). Nothing has been run, so the other routes are unverified.
- QS-03 is untested. The IntroToMVC `id` attribute may block every create (R-05).
- QS-04 is not met: a connection string with a password is in a committed file (R-01). The repository has no secret scanner in its CI, because it has no CI.
- QS-05 is met for ClassTask and Module4, and not met for the IntroToMVC create action (R-06).
- HTTP is redirected to HTTPS in all seven applications (`UseHttpsRedirection`). This is part of the security goal, and it is listed as NFR-05 in the [RTM](../05-rtm/README.md#non-functional-requirements).

**Evidence:** the controllers and models named in [section 8](08-crosscutting-concepts.md), the seven `Program.cs` files, the `.gitignore` file (no CI or secret scanner configuration present).
