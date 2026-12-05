# 3. Context and scope

## Business context

| Partner | Input | Output |
|---------|-------|--------|
| Learner (repository owner) | Runs each application and enters data in its forms | Pages, JSON and files from the applications |
| Reviewer (inferred) | Opens the code and the docs | Feedback on each exercise |

The applications hold no real business data. The SQL Server table in the DatabaseProblems application is expected to be an existing sample table (inferred from the code comment about a table in SSMS).

## Technical context

```mermaid
flowchart LR
    user["Learner using a web browser"]
    apps["Seven ASP.NET Core MVC applications on localhost"]
    sql["SQL Server database for DatabaseProblems"]
    tooling["Visual Studio or the dotnet CLI"]

    user -- "HTTP or HTTPS on localhost ports" --> apps
    apps -- "SQL over the DefaultConnection setting" --> sql
    tooling -- "builds and runs the projects" --> apps
```

Only the DatabaseProblems application talks to SQL Server. The other six applications have no external calls.

## External interfaces

| Interface | Used by | Notes |
|-----------|---------|-------|
| HTTP and HTTPS on localhost | All seven applications | Ports come from each application's launch settings file. See [section 7](07-deployment-view.md). |
| SQL Server connection | DatabaseProblems | Read from the `DefaultConnection` setting. The value is not copied into these docs. See [section 11](11-risks-and-technical-debt.md). |
| File download | Part1 | Returns a text file built in memory. Nothing is read from disk. |
| JSON response | Part1 | Returns an anonymous object as JSON. |

## Scope

In scope: the code in the seven application folders and their configuration. Out of scope: the vendored libraries, build output (bin and obj folders) and Visual Studio cache files (.vs folders).
