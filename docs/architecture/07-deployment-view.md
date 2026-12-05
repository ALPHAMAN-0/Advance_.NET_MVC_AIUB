# 7. Deployment view

## Summary

The applications are not deployed to a server. Each one runs on a developer machine with the .NET 10 SDK, using Kestrel (the ASP.NET Core web server, inferred from the Web SDK). The repository has no Dockerfile, no CI workflow, no hosting or publish profile and no infrastructure code. (checked by file listing)

## Build and run

1. Install the .NET 10 SDK (inferred: the projects target net10.0).
2. Open the solution for one application (for example `Part1/Part1.slnx`) in Visual Studio, or change to that application's project folder and run the project with the dotnet CLI.
3. The launch profile opens the browser on the port listed below. The profile sets `ASPNETCORE_ENVIRONMENT` to `Development`.
4. For DatabaseProblems only, see the configuration section below.

Each application has its own port pair, from its launch settings file:

| Application | HTTP port | HTTPS port |
|-------------|-----------|------------|
| ClassTask | 5231 | 7006 |
| DatabaseProblems | 5178 | 7074 |
| IntroToMVC | 5236 | 7195 |
| Module3 | 5033 | 7257 |
| Module4 | 5287 | 7124 |
| Part1 | 5177 | 7044 |
| Part2 | 5127 | 7119 |

All seven applications bind to localhost only (inferred from the port addresses in the launch profiles).

## Configuration

| Name | Used by | Purpose |
|------|---------|---------|
| ASPNETCORE_ENVIRONMENT | All (set in launch profiles) | Selects the environment. Development shows detailed error pages. Other values use the Home Error handler and HSTS. |
| DefaultConnection (connection string name) | DatabaseProblems | SQL Server connection. Read from `DatabaseProblems/DatabaseProblems/appsettings.json` in the repository. |
| ConnectionStrings__DefaultConnection (environment variable, inferred) | DatabaseProblems | The standard ASP.NET Core override for the setting above. Use this or user secrets, not a value in the file. |
| AllowedHosts | All (set in appsettings.json as `*`) | Host filter. Not checked by the code. |

The DatabaseProblems `appsettings.json` file currently holds a full SQL Server connection string, with a password, in the committed file. This is a security issue. See [section 11](11-risks-and-technical-debt.md). The value is not repeated here.

## Infrastructure

```mermaid
flowchart LR
    dev["Developer machine with .NET 10 SDK"] -- "dotnet run or Visual Studio" --> app["ASP.NET Core process on localhost"]
    browser["Web browser"] -- "HTTP or HTTPS on localhost port" --> app
    app -- "DefaultConnection" --> sql["SQL Server, DatabaseProblems only"]
```

## Database

The DatabaseProblems application expects an existing SQL Server database with an `Employee` table. The repository has no schema, migration or seed script, so the table must be created outside the repository (inferred from the code and the absence of migrations).
