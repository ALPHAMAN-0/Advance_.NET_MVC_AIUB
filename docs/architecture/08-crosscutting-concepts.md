# 8. Crosscutting concepts

## Routing

- All seven applications use the default conventional route (controller defaults to Home, action defaults to Index, id is optional), set in each `Program.cs` file.
- Part2 adds named routes for shop and blog, and attribute routes for the product special action and the about page. The student controller uses a controller-and-action route template.
- The blog route's default action is written as `Achive`. The controller action is `Archive`. This looks like a typo (inferred). See [section 11](11-risks-and-technical-debt.md).
- Module4 and some other controllers use misspelled names (StudnetController). The URL segment follows the class name, so the misspelling is part of the URL.

## Validation

- Input is checked with data annotations (`Required`, `StringLength`, `Range`, `RegularExpression`, `EmailAddress`) on model classes. Controllers check `ModelState.IsValid`. See [ADR-0005](../adr/0005-validate-input-with-data-annotations.md).
- Client-side checks come from the vendored jquery-validation and jquery-validation-unobtrusive scripts, loaded by `_ValidationScriptsPartial.cshtml` in each application.
- The DatabaseProblems model caps the salary at 1000000 and the experience at 50 years.

## Anti-forgery

- POST actions in ClassTask (student create and enrollment create) and Module4 (create) use `ValidateAntiForgeryToken`.
- The IntroToMVC student create POST does not. (checked by search)

## Error handling

- Outside Development, the exception handler sends errors to the Home Error action, and HSTS is enabled. All seven `Program.cs` files use this pattern.
- Each `HomeController` has an `Error` action with no caching. It shows a request ID through the shared `ErrorViewModel`.
- Controllers do not catch exceptions. The DatabaseProblems controller does not handle a database connection failure (inferred from the code).

## Logging

- Only the default ASP.NET Core logging settings from the project template are present in `appsettings.json` (Information for the default category, Warning for Microsoft.AspNetCore). No logger is injected into any class. (checked by search)

## Persistence

| Application | Mechanism | Lifetime |
|-------------|-----------|----------|
| IntroToMVC | Static `List` in the controller | Lost on restart. Not thread-safe. |
| ClassTask (students) | Static readonly `List` in the controller, starts empty | Lost on restart |
| ClassTask (enrollment) | No storage. The data is shown once. | Not stored |
| Module3 | A fixed list built in code | Not changed by requests |
| DatabaseProblems | EF Core `DbContext` with SQL Server | Database rows, read-only by the code |

No application writes to the database.

## Security

- HTTPS redirection is on in all applications. HSTS is on outside Development.
- No authentication or authorisation is used. The authorisation middleware is registered, but no `Authorize` attribute appears in the code.
- Module3 writes a model string with `Html.Raw`. The value is a fixed sample string in the code. Raw output of user data would be unsafe (inferred).
- Secrets: the DatabaseProblems `appsettings.json` file holds a SQL Server connection string with a password. See [section 11](11-risks-and-technical-debt.md). The value is not repeated here.

## Configuration

- Each application reads `appsettings.json` and `appsettings.Development.json` through the default host builder.
- Only DatabaseProblems reads a named setting (`DefaultConnection`).

## Views and UI

- Each application has a `_Layout.cshtml` with a navigation bar and Bootstrap styles, and a `_ViewImports.cshtml` that enables tag helpers.
- Error page: the shared Error view in each application. It explains the Development environment in plain text.

## Internationalisation

Not applicable: all text is hard-coded in English. No resource files or localisation calls were found.

## Authentication and sessions

Not applicable: no login, identity, cookie or session code is present.

## Testing

Not applicable for the runtime: no test project exists in the repository. See [section 10](10-quality-requirements.md) and the gaps in the [traceability matrix](../requirements/traceability-matrix.md).
