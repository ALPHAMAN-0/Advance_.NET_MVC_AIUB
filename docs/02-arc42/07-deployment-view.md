# 7. Deployment view

This section describes where and how the applications run. The diagram is the [C4 deployment view](../03-c4-model/05-deployment.md).

## Infrastructure

The applications are not deployed to a server. Each one runs on a developer machine with the .NET 10 SDK, as a process of the ASP.NET Core web server (Kestrel, inferred from the Web SDK). The repository has no Dockerfile, no CI workflow, no hosting or publish profile and no infrastructure code (checked by file listing).

## Environments

| Environment | Where | How it is reached |
|-------------|-------|-------------------|
| Developer machine (the only environment) | The learner's computer | Browser on `localhost`, with the HTTP or HTTPS port of each application |

Not applicable: no staging or production environment is in the repository.

## Build and run

1. Install the .NET 10 SDK (inferred: the projects target `net10.0`).
2. Open the solution for one application (for example `Part1/Part1.slnx`) in Visual Studio, or change to that application's project folder and run the project with the dotnet CLI.
3. The launch profile opens the browser on the port below. The profile sets `ASPNETCORE_ENVIRONMENT` to `Development`.
4. For DatabaseProblems only, the database setting must point to a SQL Server instance that has an `Employee` table (see Database below).

Each application has its own port pair, from the `launchSettings.json` file in its `Properties` folder. All seven bind to localhost.

| Application | HTTP port | HTTPS port |
|-------------|-----------|------------|
| Part1 | 5177 | 7044 |
| Part2 | 5127 | 7119 |
| IntroToMVC | 5236 | 7195 |
| Module3 | 5033 | 7257 |
| Module4 | 5287 | 7124 |
| ClassTask | 5231 | 7006 |
| DatabaseProblems | 5178 | 7074 |

## Configuration

Only the names are listed here. The values are not copied into these docs.

| Name | Used by | Required | Purpose |
|------|---------|----------|---------|
| `ASPNETCORE_ENVIRONMENT` | All seven (set in the launch profiles) | No, defaults to Production when unset (inferred) | Selects the environment. Development shows detailed error pages. Other values use the Home Error handler and HSTS. |
| `DefaultConnection` (connection string name) | DatabaseProblems | Yes, for DatabaseProblems | SQL Server connection. Read from `DatabaseProblems/DatabaseProblems/appsettings.json` in the repository. |
| `ConnectionStrings__DefaultConnection` (environment variable, inferred) | DatabaseProblems | Recommended | The standard ASP.NET Core override for the setting above. Use this or user secrets, not a value in the file. |
| `AllowedHosts` | All seven (in `appsettings.json`, set to `*`) | No | Host filter. Not checked by the code. |

The DatabaseProblems `appsettings.json` file holds a full SQL Server connection string with a password, in a file that is committed to the repository. This is a security issue (R-01 in [section 11](11-risks-and-technical-debt.md)). Treat the password as exposed: the file is in the public history. The value is not repeated here.

## Database

The DatabaseProblems application expects an existing SQL Server database with an `Employee` table. The repository has no schema, migration or seed script, so the table must be created outside the repository (inferred from the code and the absence of migrations). The table name is set by the `[Table("Employee")]` attribute on the `Employee` class.

**Evidence:** the seven `launchSettings.json` files, the seven `Program.cs` files, the `appsettings.json` and `appsettings.Development.json` files (names and structure only), `DatabaseProblems/DatabaseProblems/Models/Employee.cs`, `.gitignore`. No Dockerfile or CI file exists (checked by file listing).
