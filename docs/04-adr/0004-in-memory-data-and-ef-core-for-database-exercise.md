---
status: accepted
date: 2026-10-26
decision-makers: project maintainers
---

# In-memory data, and EF Core with SQL Server for the database exercise

## Context and Problem Statement

Most exercises need data only while the application runs. The DatabaseProblems exercise reads an existing `Employee` table in SQL Server. How should each exercise store its data, so that the early exercises stay simple and the database exercise shows real queries?

## Considered Options

* Static in-memory lists for the early exercises, and EF Core with SQL Server for DatabaseProblems (chosen)
* A database in every exercise
* SQLite or another local file database
* Dapper or raw ADO.NET instead of EF Core

## Decision Outcome

Chosen option: "Static in-memory lists for the early exercises, and EF Core with SQL Server for DatabaseProblems", because the early exercises then run with no setup, and the database exercise shows LINQ queries against a real table. The reason is not stated in the repository (inferred: the early exercises focus on MVC).

### Consequences

* Good, because the early exercises run with no setup.
* Good, because the database exercise shows LINQ queries against a real table.
* Bad, because data is lost when an in-memory application restarts.
* Bad, because the database exercise cannot run without a SQL Server instance and the `Employee` table, and the repository does not provide the table (see [arc42 section 7](../02-arc42/07-deployment-view.md)).

### Confirmation

`Microsoft.EntityFrameworkCore.SqlServer` is the only package reference in the repository, and `DatabaseProblems/DatabaseProblems/Program.cs` registers `TempDbContext` with `UseSqlServer`. The IntroToMVC and ClassTask controllers keep their data in static lists. A new database dependency in another exercise needs a new ADR.

## Pros and Cons of the Options

### A database in every exercise

* Good, because data persists between runs, and the setup is closer to a real application.
* Bad, because each exercise needs a server and a schema before it can run (inferred).
* Not chosen: the reason is not stated in the repository (inferred: the early exercises focus on MVC).

### SQLite or another local file database

* Good, because there is no server to install.
* Bad, because it does not match the SQL Server table that the course uses (inferred).
* Not chosen: the reason is not stated in the repository (inferred).

### Dapper or raw ADO.NET instead of EF Core

* Good, because SQL is written directly and there are fewer abstractions.
* Bad, because each query needs more code (inferred).
* Not chosen: the reason is not stated in the repository (inferred: the exercise teaches the EF Core LINQ queries that appear in `EmployeeController.cs`).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: the static lists in `IntroToMVC/IntroToMVC/Controllers/StudentController.cs` (first added 2026-10-26, the earliest dated evidence); `DatabaseProblems/DatabaseProblems/Program.cs`, `DatabaseProblems/DatabaseProblems/Data/TempDbContext.cs` and `DatabaseProblems/DatabaseProblems/Models/Employee.cs` (EF Core, added 2026-11-14); and the `DatabaseProblems/DatabaseProblems.csproj` package reference. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Risks that this decision carries:

* The database connection setting is stored in a committed file, `DatabaseProblems/DatabaseProblems/appsettings.json`, with a password. This is risk R-01 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md). The value is not repeated in these docs.
* The in-memory lists are not thread-safe (R-08).
