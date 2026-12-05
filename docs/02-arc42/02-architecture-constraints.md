# 2. Architecture constraints

This section lists the limits that the technology, the course and the repository set on the design.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| .NET 10 target framework (`net10.0`) in every project | Each `.csproj` file, for example `Part1/Part1/Part1.csproj` |
| ASP.NET Core MVC with Razor views, through the Web SDK (`Microsoft.NET.Sdk.Web`) | Each `.csproj` file. Each `Program.cs` calls `AddControllersWithViews`. |
| Nullable reference types and implicit usings are enabled | All seven `.csproj` files |
| SQL Server is the only database engine | `DatabaseProblems/DatabaseProblems/Program.cs` (`UseSqlServer`) |
| Entity Framework Core 10 (SQL Server provider) is the only NuGet package reference | `Microsoft.EntityFrameworkCore.SqlServer`, version `10.0.*`, in `DatabaseProblems/DatabaseProblems/DatabaseProblems.csproj` |
| Front-end libraries are vendored in each application's `wwwroot/lib` folder (Bootstrap, jQuery, jquery-validation, jquery-validation-unobtrusive). No package manager is used for them. | `Part1/Part1/wwwroot/lib/` and the same folder in the other six applications |
| One Visual Studio solution file (`.slnx`) per application | Seven `.slnx` files, for example `Part1/Part1.slnx`. A `.slnx` file needs a recent .NET SDK (inferred). |

## Organisational constraints

- The repository is a set of course exercises, so each application is judged on the topic it shows (inferred).
- No CI workflow, branch rule or release process is in the repository. The repository has no `.github` folder.
- The repository has no README and no contribution guide. Its only root file is `.gitignore`.
- No licence file for the repository itself was found. The vendored libraries have their own licence files.

## Conventions

- Each application follows the default ASP.NET Core template layout: Controllers, Models, Views, wwwroot and Properties folders.
- Each `Program.cs` sets the default conventional route, with controller, action and id segments and the defaults Home and Index. The Part2 application adds more routes (see [section 8](08-crosscutting-concepts.md)).
- Some file and class names do not match. For example, `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` contains the class `EmployeesController`, and `Module4/Module4/Controllers/StudnetController.cs` uses a misspelled name. The misspelled class name is part of the URLs. See [section 11](11-risks-and-technical-debt.md), R-11.
- Code, comments and user-facing text are in English.
- The `.gitignore` file lists `bin/`, `obj/`, `.vs/` and `node_modules`. Some build and cache files are still tracked (R-15).

**Evidence:** the seven `*.csproj` and `*.slnx` files, the `Program.cs` files, `DatabaseProblems/DatabaseProblems/DatabaseProblems.csproj`, `.gitignore`, and the repository root (checked by file listing).
