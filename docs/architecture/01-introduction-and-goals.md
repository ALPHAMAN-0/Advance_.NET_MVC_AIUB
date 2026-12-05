# 1. Introduction and goals

## Purpose

The repository holds seven small ASP.NET Core MVC applications. Each one shows one topic from an MVC course. The folder names (Part1, Part2, IntroToMVC, Module3, Module4, ClassTask, DatabaseProblems) and in-code comments such as "Q3(a)" and "BONUS" suggest that the code is course practice (inferred).

## Applications and features

| Application | Topic (inferred from code) | Main features |
|-------------|----------------------------|---------------|
| Part1 | First controllers and views | Plain text, JSON and file responses, a redirect and a 404 action |
| Part2 | Routing | Conventional routes, attribute routes, custom shop and blog routes, an about route |
| IntroToMVC | Forms, model binding, validation | Create a student in memory, list students, show a details page |
| Module3 | Views, models, ViewBag and ViewData | Details page with Razor expressions, list page with a partial view, message page |
| Module4 | Query strings and form validation | Greet and filter endpoints, a create-student form with data annotations |
| ClassTask | Forms and validation with more fields | Student registration and course enrollment forms, both in memory |
| DatabaseProblems | Entity Framework Core with SQL Server | Employee list, senior list, department averages, top paid per department |

## Quality goals

1. **Clarity of examples.** Each application shows one topic with little code. (inferred from structure)
2. **Runs on its own.** Each application starts with its own project file and launch profile, with no shared code. See [ADR-0003](../adr/0003-one-solution-per-exercise.md).
3. **Correct input handling.** Forms check their input with data annotations. See [ADR-0005](../adr/0005-validate-input-with-data-annotations.md).
4. **Safe configuration.** Secrets stay out of source files. Not met today: see [section 11](11-risks-and-technical-debt.md).

## Stakeholders

| Role | Interest |
|------|----------|
| Repository owner (author of the exercises) | Working examples, readable code, a record of the work |
| Course instructor or reviewer (inferred) | Checking that each exercise shows its topic |
| Future readers | Understanding each exercise without running it |
