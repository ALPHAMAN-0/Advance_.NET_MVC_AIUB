# C4 Level 2: Container view, MVC Exercise Collection

This diagram zooms into the collection. It shows the seven web applications, each a separate container that runs on its own, and the SQL Server database that one of them reads. Only the DatabaseProblems application has an arrow to the database.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    subgraph boundary ["MVC Exercise Collection [Software System]"]
        part1["<b>Part1 App</b><br/>[Container: ASP.NET Core MVC]<br/>Text, JSON, file, redirect and 404 responses"]
        part2["<b>Part2 App</b><br/>[Container: ASP.NET Core MVC]<br/>Conventional and attribute routes"]
        intro["<b>IntroToMVC App</b><br/>[Container: ASP.NET Core MVC]<br/>Creates and lists students in memory"]
        mod3["<b>Module3 App</b><br/>[Container: ASP.NET Core MVC]<br/>Razor views, partial view, ViewBag and ViewData"]
        mod4["<b>Module4 App</b><br/>[Container: ASP.NET Core MVC]<br/>Query string actions and a validated form"]
        ctask["<b>ClassTask App</b><br/>[Container: ASP.NET Core MVC]<br/>Student and enrollment forms, in memory"]
        dbp["<b>DatabaseProblems App</b><br/>[Container: ASP.NET Core MVC, EF Core]<br/>Employee reports read from SQL Server"]
    end
    sql[("<b>SQL Server Database</b><br/>[External System: SQL Server]<br/>Employee table, read only")]

    learner -->|"Uses<br/>[HTTP on localhost:5177]"| part1
    learner -->|"Uses<br/>[HTTP on localhost:5127]"| part2
    learner -->|"Uses<br/>[HTTP on localhost:5236]"| intro
    learner -->|"Uses<br/>[HTTP on localhost:5033]"| mod3
    learner -->|"Uses<br/>[HTTP on localhost:5287]"| mod4
    learner -->|"Uses<br/>[HTTP on localhost:5231]"| ctask
    learner -->|"Uses<br/>[HTTP on localhost:5178]"| dbp
    dbp -->|"Reads Employee rows using<br/>[SQL over TCP, EF Core SQL Server provider]"| sql

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class part1,part2,intro,mod3,mod4,ctask,dbp c4container
    class sql c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

The ports are the HTTP ports of each launch profile. Each application also has an HTTPS port (see [deployment](05-deployment.md)).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Part1 App | Container | ASP.NET Core MVC, .NET 10 | Shows text, JSON, a file download, a redirect and a 404 response |
| Part2 App | Container | ASP.NET Core MVC, .NET 10 | Shows named routes, attribute routes and a blog route |
| IntroToMVC App | Container | ASP.NET Core MVC, .NET 10 | Adds students to a static list and shows them |
| Module3 App | Container | ASP.NET Core MVC, .NET 10 | Shows a details page, a list with a partial view and a message page |
| Module4 App | Container | ASP.NET Core MVC, .NET 10 | Answers query string actions and has a create form that checks input |
| ClassTask App | Container | ASP.NET Core MVC, .NET 10 | Registers students and enrollments, with input checks |
| DatabaseProblems App | Container | ASP.NET Core MVC, Entity Framework Core 10 | Reads Employee reports from SQL Server |
| SQL Server Database | External system | SQL Server | Holds the `Employee` table. The repository has no schema script for it. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | Each of the seven apps | Opens pages and submits forms | HTTP on localhost (HTTPS also set up) |
| DatabaseProblems App | SQL Server Database | Reads Employee rows | SQL over TCP, `DefaultConnection` setting |

The six other apps have no arrow to any external system.

## Names

These names are used on every C4 level, in arc42, in the ADRs and in the RTM.

| Name | Kind | Source folder |
|------|------|---------------|
| Learner | Person (role) | Not in code |
| MVC Exercise Collection | Software system | The repository |
| Part1 App | Container | `Part1/Part1/` |
| Part2 App | Container | `Part2/Part2/` |
| IntroToMVC App | Container | `IntroToMVC/IntroToMVC/` |
| Module3 App | Container | `Module3/Module3/` |
| Module4 App | Container | `Module4/Module4/` |
| ClassTask App | Container | `ClassTask/ClassTask/` |
| DatabaseProblems App | Container | `DatabaseProblems/DatabaseProblems/` |
| SQL Server Database | External system | Named by the `DefaultConnection` setting |

## Component diagrams

- [DatabaseProblems App](03-component.md): the only container with layers (controller, data context, model).
- The other six apps are small: each has a controller per topic, a model and views. No component diagram is drawn for them. They are listed in [arc42 section 5](../02-arc42/05-building-block-view.md).

**Evidence:** the `launchSettings.json` file of each application (HTTP ports), `DatabaseProblems/DatabaseProblems/Program.cs`, and the `Program.cs` file of each application (`AddControllersWithViews`, `MapControllerRoute`).
