# 10. Quality requirements

## Quality tree

```mermaid
flowchart TB
    q["Quality"]
    q --> learn["Learnability"]
    q --> maint["Maintainability"]
    q --> correct["Correctness of exercises"]
    q --> sec["Security"]
    learn --> l1["One topic per application"]
    maint --> m1["Each application builds alone"]
    maint --> m2["Duplicated code is accepted"]
    correct --> c1["Views match the actions"]
    correct --> c2["Model rules match the form fields"]
    sec --> s1["Secrets stay out of source files"]
    sec --> s2["POST forms are protected"]
```

## Quality scenarios

No numeric targets, service levels or measurements are defined in the repository. The scenarios below describe the intended behaviour and how a reviewer can check it. (inferred)

| ID | Quality | Scenario | Check |
|----|---------|----------|-------|
| QS-01 | Learnability | A reader opens one application and finds the controller, model and view for one topic in a few files. | Count the files in the application folder. |
| QS-02 | Correctness | A learner opens each page listed in the controllers and the page renders. | Run the application and open each route. Not done for this document. |
| QS-03 | Correctness | A learner submits a form with invalid data, and the form shows the error messages next to the fields. | Post invalid values to each form. |
| QS-04 | Security | A reviewer scans the repository for secrets before a push. | Run a secret scanner over the committed files and history. |
| QS-05 | Security | A learner posts a form without a token to a protected action, and the request is refused. | Post to ClassTask enrollment without the token. |

## Current status

- QS-01 is met for most applications, but Module4 has no views for its student actions.
- QS-02 is not met for the Module3 list page (partial name mismatch), the Module4 actions and the Part2 blog default action. See [section 11](11-risks-and-technical-debt.md).
- QS-03 is untested. The IntroToMVC id attribute may block every create.
- QS-04 is not met: a connection string with a password is in a committed file.
- QS-05 is met for ClassTask and Module4, and not met for IntroToMVC create.
