# C4 Level 4: Code view, DatabaseProblems data model

This diagram shows the classes of the database exercise, the only part of the repository with a data model. The other applications keep their data in small model classes, and no code-level diagram is drawn for them: their models are listed in [arc42 section 5](../02-arc42/05-building-block-view.md). The fields below are the ones the code declares.

```mermaid
classDiagram
    class TempDbContext {
        +DbSet~Employee~ Employees
    }
    class Employee {
        +int EmpId
        +string EmpName
        +string Department
        +decimal Salary
        +int ExperienceYears
        +DateTime JoinedAt
    }
    class DepartmentAverageViewModel {
        +string Department
        +decimal AverageSalary
    }
    TempDbContext "1" --> "*" Employee : maps the Employees set
```

## Elements

| Element | Type | Source path | Notes |
|---------|------|-------------|-------|
| TempDbContext | EF Core DbContext | `DatabaseProblems/DatabaseProblems/Data/TempDbContext.cs` | One set, `Employees` |
| Employee | Entity | `DatabaseProblems/DatabaseProblems/Models/Employee.cs` | Table `Employee`. The key is `EmpId`. Salary is capped at 1000000 and years of experience at 50 by data annotations. |
| DepartmentAverageViewModel | View model | `DatabaseProblems/DatabaseProblems/Models/DepartmentAverageViewModel.cs` | Built in the controller, not stored |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| TempDbContext | Employee | Maps the `Employees` set to the `Employee` table | EF Core |

`DepartmentAverageViewModel` has no relation to the other classes. The controller creates one instance per department.

**Evidence:** `DatabaseProblems/DatabaseProblems/Data/TempDbContext.cs`, `DatabaseProblems/DatabaseProblems/Models/Employee.cs`, `DatabaseProblems/DatabaseProblems/Models/DepartmentAverageViewModel.cs`.
