# C4 Supplementary: Deployment view

The applications are not deployed to a server. Each one runs on a developer machine, started from Visual Studio or the dotnet CLI, and is opened in a browser on localhost. The diagram shows that local setup and the one database the DatabaseProblems application needs.

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    subgraph devbox ["Developer machine [Deployment node: Windows, macOS or Linux with .NET 10 SDK]"]
        browser["<b>Web browser</b><br/>[Container: browser]<br/>Opens the pages on localhost"]
        subgraph kestrel ["ASP.NET Core process per application [Deployment node: Kestrel]"]
            apps["<b>Seven MVC apps</b><br/>[Container: ASP.NET Core MVC, .NET 10]<br/>Each on its own localhost port pair"]
        end
    end
    subgraph dbhost ["SQL Server instance [Deployment node: database server, host set outside the repository]"]
        db[("<b>SQL Server Database</b><br/>[Container: SQL Server]<br/>Employee table, created outside the repository")]
    end

    learner -->|"Uses<br/>[HTTP or HTTPS]"| browser
    browser -->|"Requests pages from<br/>[HTTP on localhost]"| apps
    apps -->|"Reads Employee rows using<br/>[SQL over TCP]"| db

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class learner c4person
    class browser,apps,db c4container
    style devbox fill:none,stroke:#444444,stroke-dasharray:5 5
    style kestrel fill:none,stroke:#444444,stroke-dasharray:3 3
    style dbhost fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | .NET 10 SDK, Visual Studio or dotnet CLI | Builds and runs each application |
| Seven MVC apps | Container instances | Kestrel, ASP.NET Core, .NET 10 | Serve the pages. Each runs as its own process. |
| SQL Server Database | Container instance | SQL Server | Holds the `Employee` table. Only the DatabaseProblems app connects to it. The host is set by the `DefaultConnection` setting and is not recorded in these docs. |

## Ports

Each application has the ports below, from the `launchSettings.json` file in its `Properties` folder (inferred from the launch profiles). They bind to localhost.

| Application | HTTP port | HTTPS port |
|-------------|-----------|------------|
| Part1 | 5177 | 7044 |
| Part2 | 5127 | 7119 |
| IntroToMVC | 5236 | 7195 |
| Module3 | 5033 | 7257 |
| Module4 | 5287 | 7124 |
| ClassTask | 5231 | 7006 |
| DatabaseProblems | 5178 | 7074 |

## Notes

- No Dockerfile, CI workflow, publish profile or hosting file exists in the repository. Production hosting is not applicable: the applications are course exercises.
- The database host and its login are not in these docs. The connection setting that holds them is named in [arc42 section 7](../02-arc42/07-deployment-view.md). A committed value is a security issue (R-01 in [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** the `launchSettings.json` file of each application, `DatabaseProblems/DatabaseProblems/Program.cs`, the `.csproj` files (`Microsoft.NET.Sdk.Web`, `net10.0`). No Dockerfile or CI file exists (checked by file listing).
