# C4 Level 1: System context, MVC Exercise Collection

This diagram shows the collection of exercises as one box, the learner who runs it, and the one external system it calls: a SQL Server database that is not part of the repository.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]<br/>Runs the exercises and uses them in a web browser"])
    collection["<b>MVC Exercise Collection</b><br/>[Software System]<br/>Seven small ASP.NET Core MVC course exercises"]
    sql[("<b>SQL Server Database</b><br/>[External System]<br/>Holds the Employee table that the database exercise reads")]

    learner -->|"Opens pages and submits forms using<br/>[HTTP or HTTPS on localhost]"| collection
    collection -->|"Reads Employee rows using<br/>[SQL over TCP, DefaultConnection setting]"| sql

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class learner c4person
    class collection c4system
    class sql c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Learner | Person | Web browser | Runs each exercise locally and enters data in its pages and forms |
| MVC Exercise Collection | Software system | ASP.NET Core MVC on .NET 10 | Seven independent web applications, one per course topic |
| SQL Server Database | External system | SQL Server, Entity Framework Core provider | Holds the `Employee` table. The repository has no schema script for it. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | MVC Exercise Collection | Opens pages and submits forms | HTTP or HTTPS on localhost ports |
| MVC Exercise Collection | SQL Server Database | Reads Employee rows. Only the DatabaseProblems application does this. | SQL over TCP, connection read from `DefaultConnection` |

The six other applications have no external calls. No application writes to the database; the code only reads (see [arc42 section 8](../02-arc42/08-crosscutting-concepts.md)).

**Evidence:** `DatabaseProblems/DatabaseProblems/Program.cs` (`UseSqlServer`, `GetConnectionString("DefaultConnection")`), `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, and the `launchSettings.json` file of each application (localhost ports).
