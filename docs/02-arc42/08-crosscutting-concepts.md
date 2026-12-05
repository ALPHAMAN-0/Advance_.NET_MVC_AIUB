# 8. Crosscutting concepts

This section describes the concepts that cut across the applications. Each one is listed only if the code has it.

## Routing

- All seven applications use the default conventional route (controller defaults to Home, action defaults to Index, id is optional), set in each `Program.cs` file with `MapControllerRoute`.
- Part2 adds two named routes before the default one: `shop/{action=List}/{id:int?}` for the Shop controller, and `blog/{action=List}/{id:int?}` for the Blog controller. It also has attribute routes: `products/special/{id}` and `item/{id}` for the Product `Special` action, and `about` for the Home `About` action.
- The Part2 blog route's default action is written as `Achive`. The controller action is `Archive`, so the blog route without an action name does not reach an action (R-04).
- The Part2 student controller uses a class-level `[Route("[controller]/[action]")]`.
- The misspelled `StudnetController` in Module4 gives a URL segment with the same misspelling, because the URL follows the class name (R-11).

## Validation

- Input is checked with data annotations (`Required`, `StringLength`, `Range`, `RegularExpression`, `EmailAddress`) on model classes. Controllers check `ModelState.IsValid`. See [ADR-0005](../04-adr/0005-validate-input-with-data-annotations.md).
- Client-side checks come from the vendored jquery-validation and jquery-validation-unobtrusive scripts, loaded by `_ValidationScriptsPartial.cshtml` in each application.
- Examples of rules: ClassTask's enrollment student ID must match two digits, a dash, five digits, a dash and one digit. ClassTask's semester fee must be from 5000 to 100000. Module4's age must be from 18 to 100.
- The DatabaseProblems entity caps the salary at 1000000 and the experience at 50 years.

## Anti-forgery

- The POST actions in ClassTask (student create and enrollment create) and Module4 (create) use `[ValidateAntiForgeryToken]`.
- The IntroToMVC student create POST does not use it (R-06). It is the only POST action in the repository without the check (checked by search).

## Error handling

- Outside Development, the exception handler sends errors to the Home `Error` action (`UseExceptionHandler("/Home/Error")`), and HSTS is enabled. All seven `Program.cs` files use this pattern.
- Each `HomeController` has an `Error` action with no caching. It shows a request ID through the shared `ErrorViewModel`.
- Controllers do not catch exceptions. The DatabaseProblems controller does not handle a database connection failure (R-14, inferred from the code).

## Logging

- Only the default ASP.NET Core logging settings from the project template are present in `appsettings.json` (Information for the default category, Warning for Microsoft.AspNetCore). No logger is injected into any class (checked by search).

## Persistence

| Application | Mechanism | Lifetime |
|-------------|-----------|----------|
| IntroToMVC | Static `List` in the controller | Lost on restart. Not thread-safe (R-08). |
| ClassTask (students) | Static `List` in the controller, starts empty | Lost on restart. Not thread-safe (R-08). |
| ClassTask (enrollment) | No storage. The data is shown once. | Not stored |
| Module3 | A fixed list built in code | Not changed by requests |
| Module4 | No storage. The create action returns the same view and does not save. | Not stored |
| DatabaseProblems | EF Core `DbContext` with SQL Server | Database rows, read-only by the code |

No application writes to the database.

## Security

- HTTPS redirection (`UseHttpsRedirection`) is on in all seven applications. HSTS is on outside Development.
- No authentication or authorisation is used. The authorisation middleware is registered (`UseAuthorization`), but no `[Authorize]` attribute appears in the code.
- Module3's `Details` view writes a model string with `Html.Raw`. The value is a fixed sample string in the controller, so no user data reaches it. Raw output of user data would be unsafe (R-10).
- Secrets: the DatabaseProblems `appsettings.json` file holds a SQL Server connection string with a password (R-01). The value is not repeated here.

## Configuration

- Each application reads `appsettings.json` and `appsettings.Development.json` through the default host builder.
- Only DatabaseProblems reads a named setting (`DefaultConnection`).

## Views and UI

- Each application has a `_Layout.cshtml` with a navigation bar and Bootstrap styles, and a `_ViewImports.cshtml` that enables tag helpers.
- Error page: the shared `Error` view in each application. It explains the Development environment in plain text.

## Internationalisation

Not applicable: all text is hard-coded in English. No resource files or localisation calls were found.

## Authentication and sessions

Not applicable: no login, identity, cookie or session code is present.

## Testing

Not applicable for the runtime: no test project exists in the repository. See [section 10](10-quality-requirements.md) and the gaps in the [traceability matrix](../05-rtm/README.md).

**Evidence:** the seven `Program.cs` files, `Part2/Part2/Program.cs`, the controllers named above, `ClassTask/ClassTask/Models/EnrollmentModel.cs`, `ClassTask/ClassTask/Models/StudentModel.cs`, `Module4/Module4/Models/student.cs`, `Module3/Module3/Views/Students/Details.cshtml`, `DatabaseProblems/DatabaseProblems/Models/Employee.cs`, the `appsettings.json` files (names only).
