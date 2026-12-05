# C4 Level 3: Component view, DatabaseProblems App

This diagram zooms into the DatabaseProblems container, the only application with a data layer. The other six applications are small enough that no component diagram is drawn for them (see [level 2](02-container.md#component-diagrams)).

```mermaid
flowchart TB
    learner(["<b>Learner</b><br/>[Person]"])
    sql[("<b>SQL Server Database</b><br/>[External System: SQL Server]<br/>Employee table")]
    subgraph dbp ["DatabaseProblems App [Container: ASP.NET Core MVC, EF Core]"]
        ctrl["<b>EmployeesController</b><br/>[Component: MVC controller]<br/>Four report actions: all employees, senior employees, department averages, top paid per department"]
        ctx["<b>TempDbContext</b><br/>[Component: EF Core DbContext]<br/>Exposes the Employees set"]
        ent["<b>Employee</b><br/>[Component: entity]<br/>One row of the Employee table"]
        vm["<b>DepartmentAverageViewModel</b><br/>[Component: view model]<br/>Department name and average salary"]
        views["<b>Employees views</b><br/>[Component: Razor views]<br/>Index, DepartmentAverage and HighestPaidPerDepartment pages"]
    end

    learner -->|"GET /Employees/... pages<br/>[HTTP]"| ctrl
    ctrl -->|"Runs LINQ queries on<br/>[C#]"| ctx
    ctx -->|"Maps rows to<br/>[EF Core]"| ent
    ctrl -->|"Builds report rows as<br/>[C#]"| vm
    ctrl -->|"Returns the model to<br/>[MVC]"| views
    ctx -->|"Reads the Employee table using<br/>[SQL over TCP]"| sql

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class learner c4person
    class sql c4external
    class ctrl,ctx,ent,vm,views c4component
    style dbp fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Source path | Responsibility |
|---------|------|-------------|----------------|
| EmployeesController | MVC controller | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (class `EmployeesController`) | Runs the four report actions and picks the view |
| TempDbContext | EF Core DbContext | `DatabaseProblems/DatabaseProblems/Data/TempDbContext.cs` | Connects the `Employees` set to the database |
| Employee | Entity | `DatabaseProblems/DatabaseProblems/Models/Employee.cs` | Maps to the `Employee` table (`[Table("Employee")]`). Fields: employee ID, name, department, salary, years of experience and join date. |
| DepartmentAverageViewModel | View model | `DatabaseProblems/DatabaseProblems/Models/DepartmentAverageViewModel.cs` | Holds one row of the department average report |
| Employees views | Razor views | `DatabaseProblems/DatabaseProblems/Views/Employees/` | Show the employee list, the department averages and the highest paid per department |
| SQL Server Database | External system | Named by the `DefaultConnection` setting | Holds the `Employee` table |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Learner | EmployeesController | Requests a report page | HTTP |
| EmployeesController | TempDbContext | Runs LINQ queries (filter, group, order) | C# |
| TempDbContext | Employee | Maps database rows to entities | EF Core |
| EmployeesController | DepartmentAverageViewModel | Builds one row per department | C# |
| EmployeesController | Employees views | Returns the view with the model | MVC |
| TempDbContext | SQL Server Database | Reads the `Employee` table | SQL over TCP, `DefaultConnection` setting |

## Notes

- The controller has four actions: `Index` (all employees, newest joiner first), `SeniorEmployees` (more than 5 years of experience, highest salary first), `DepartmentAverage` (average salary per department) and `HighestPaidPerDepartment` (top salary per department). `SeniorEmployees` reuses the `Index` view.
- The application writes no data. The repository has no migration or schema script, so the table is created outside the repository (see [arc42 section 7](../02-arc42/07-deployment-view.md)).

**Evidence:** `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, `DatabaseProblems/DatabaseProblems/Data/TempDbContext.cs`, `DatabaseProblems/DatabaseProblems/Models/Employee.cs`, `DatabaseProblems/DatabaseProblems/Models/DepartmentAverageViewModel.cs`, `DatabaseProblems/DatabaseProblems/Program.cs`.
