# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| .NET 10 target framework (`net10.0`) in every project | Each `.csproj` file, for example `Part1/Part1/Part1.csproj` |
| ASP.NET Core MVC with Razor views, via the Web SDK (`Microsoft.NET.Sdk.Web`) | Each `.csproj` file, `Program.cs` calls `AddControllersWithViews` |
| Nullable reference types and implicit usings are enabled | `ClassTask/ClassTask/ClassTask.csproj`, `IntroToMVC/IntroToMVC/IntroToMVC.csproj`, `DatabaseProblems/DatabaseProblems/DatabaseProblems.csproj`, `Module3/Module3/Module3.csproj`, `Module4/Module4/Module4.csproj` |
| SQL Server is the only database engine | `DatabaseProblems/DatabaseProblems/DatabaseProblems.csproj` and its `Program.cs` |
| Entity Framework Core 10.0 (SQL Server provider), the only NuGet package reference in the repository | `DatabaseProblems/DatabaseProblems/DatabaseProblems.csproj` |
| Front-end libraries are vendored in each application's wwwroot/lib folder (Bootstrap, jQuery, jquery-validation, jquery-validation-unobtrusive). No package manager is used for them. | `Part1/Part1/wwwroot/lib/bootstrap` and the same folder in the other applications |
| Visual Studio solution files (`.slnx`) are used, one per application | For example `Part1/Part1.slnx` (inferred: `.slnx` needs a recent .NET SDK) |

## Organisational constraints

- The repository is a set of exercises, so each application is judged on the topic it shows (inferred).
- No CI workflow, branch rules or release process are in the repository.
- There is no README or contribution guide in the repository.

## Conventions

- Each application follows the default ASP.NET Core template layout: Controllers, Models, Views, wwwroot and Properties folders.
- Default conventional route with controller, action and id segments (defaults Home and Index), set in each `Program.cs` file.
- Some file and class names do not match. For example, `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` contains `EmployeesController`, and `Module4/Module4/Controllers/StudnetController.cs` uses a misspelled name. These names appear in URLs. See [section 11](11-risks-and-technical-debt.md).
- Code, comments and user-facing text are in English.

## Licences of vendored code

The vendored libraries under wwwroot/lib include their own licence files (for example the jQuery licence file). They are not covered by this repository's licence. No licence file for the repository itself was found.
