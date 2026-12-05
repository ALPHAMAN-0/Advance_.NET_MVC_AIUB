# 1. Introduction and goals

This section says what the repository does and which qualities matter most. The repository holds seven small ASP.NET Core MVC applications. Each one shows one topic from an MVC course. The folder names and code comments such as "Q3(a)" and "BONUS" suggest that the code is course practice (inferred).

## Requirements overview

The full list, with IDs, design links, code paths, tests and status, is in the [requirements traceability matrix](../05-rtm/README.md). The key features are:

| Application | Topic (inferred from code) | Main features |
|-------------|----------------------------|---------------|
| Part1 | First controllers and views | Text, JSON and file responses, a redirect and a 404 action |
| Part2 | Routing | Conventional routes, attribute routes, shop and blog routes, an about route |
| IntroToMVC | Forms, model binding, validation | Create a student in memory, list students, show a details page |
| Module3 | Views, models, ViewBag and ViewData | Details page with Razor expressions, list page with a partial view, message page |
| Module4 | Query strings and form validation | Greet and filter endpoints, a create-student form with data annotations |
| ClassTask | Forms and validation with more fields | Student registration and course enrollment forms, both in memory |
| DatabaseProblems | Entity Framework Core with SQL Server | Employee list, senior list, department averages, top paid per department |

## Quality goals

The goals are in priority order. The ISO 25010 names are used. The motivations are inferred from the code, because the repository states no quality targets.

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Usability (learnability): each application shows one topic, with few files | A learner can find the controller, model and view for one topic (inferred) | QS-01 in [section 10](10-quality-requirements.md) |
| 2 | Functional correctness: forms check their input on the server and show the messages | The exercises teach validation (inferred) | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Security: POST forms are protected, HTTP is redirected to HTTPS, and secrets stay out of source files | Forged requests and exposed secrets are the main risks of a public repository (inferred). The secrets goal is not met today. | NFR-02, NFR-04, NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability (modularity): each application builds and runs alone | Each exercise stands alone, so readers can open one without the others (inferred). Duplicated code is accepted. | See [ADR-0003](../04-adr/0003-one-solution-per-exercise.md) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Learner (the repository owner, who writes the exercises) | Working examples, readable code and a record of the work |
| Course instructor or reviewer (inferred) | Checks that each exercise shows its topic |
| Future readers | Understands each exercise without running it |

**Evidence:** the `Controllers` and `Views` folders of each application, the `launchSettings.json` file in each application's `Properties` folder, and the `*.csproj` files. Code comments: `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`.
