# 3. Context and scope

This section shows what the system exchanges with its users and with the outside world, and where its boundary lies.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Learner (runs the exercises on a developer machine) | Page requests, form posts, query string values | HTML pages, JSON, text and file downloads |
| Course instructor or reviewer (inferred) | Reads the code and these docs | Feedback on each exercise |

The applications hold no real business data. The `Employee` table in the DatabaseProblems application is expected to be an existing sample table (inferred from the code comment about a table in SQL Server Management Studio).

## Technical context

The diagram is [C4 Level 1: System context](../03-c4-model/01-system-context.md). In short, the learner's browser talks to the seven applications over HTTP or HTTPS on localhost. Only the DatabaseProblems application talks to a SQL Server database.

## External interfaces

| Interface | Protocol / format | Used by | Notes |
|-----------|-------------------|---------|-------|
| HTTP and HTTPS on localhost | HTTP, HTML, form posts | All seven applications | Ports come from each application's `launchSettings.json`. See [section 7](07-deployment-view.md). |
| SQL Server connection | SQL over TCP | DatabaseProblems | Read from the `DefaultConnection` setting. The value is not copied into these docs. See [section 11](11-risks-and-technical-debt.md), R-01. |
| File download | `text/plain` file built in memory | Part1 (`Download`) | Nothing is read from disk. |
| JSON response | JSON | Part1 (`info`) | Returns an anonymous object. |

## Scope

In scope: the code in the seven application folders and their configuration files. Out of scope: the vendored front-end libraries, build output (`bin` and `obj` folders) and Visual Studio cache files (`.vs` folders). The database table is outside the repository.

**Evidence:** `DatabaseProblems/DatabaseProblems/Program.cs`, `DatabaseProblems/DatabaseProblems/appsettings.json` (setting name only), `Part1/Part1/Controllers/StudentsController.cs`, the `launchSettings.json` files.
