# 5. Building block view

## Level 1: the repository

The repository contains seven independent web applications. They share no code. Each application is a folder with its own project file, controllers, models, views and launch settings.

```mermaid
flowchart TB
    repo["Repository: seven MVC exercise applications"]
    repo --> part1["Part1 app"]
    repo --> part2["Part2 app"]
    repo --> intro["IntroToMVC app"]
    repo --> m3["Module3 app"]
    repo --> m4["Module4 app"]
    repo --> ct["ClassTask app"]
    repo --> dbp["DatabaseProblems app"]
    dbp --> sql["SQL Server table Employee"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Part1 | First controllers, text, JSON, file and redirect responses | `Part1/Part1/` |
| Part2 | Conventional and attribute routing | `Part2/Part2/` |
| IntroToMVC | Create, list and show students in memory | `IntroToMVC/IntroToMVC/` |
| Module3 | Views with models, partial views, ViewBag and ViewData | `Module3/Module3/` |
| Module4 | Query string parameters and a validated form | `Module4/Module4/` |
| ClassTask | Student registration and course enrollment forms | `ClassTask/ClassTask/` |
| DatabaseProblems | Employee reports with Entity Framework Core and SQL Server | `DatabaseProblems/DatabaseProblems/` |

## Level 2: parts of each application

Each application follows the same MVC structure. The table lists the controllers, models and views of each one.

| Application | Controllers (actions) | Models and data | Views |
|-------------|-----------------------|-----------------|-------|
| Part1 | `Part1/Part1/Controllers/HomeController.cs` (Index, Privacy, Error); `Part1/Part1/Controllers/StudentsController.cs` (Index view, Hello text, info JSON, Download file, GoHome redirect, Missing 404, Noview) | ErrorViewModel | Home, Students, Shared |
| Part2 | `Part2/Part2/Controllers/HomeController.cs` (Index, Privacy, About, Error); `Part2/Part2/Controllers/ProductController.cs` (Index, List, Details, Special with two attribute routes); `Part2/Part2/Controllers/ShopController.cs` (List, Details); `Part2/Part2/Controllers/BlogController.cs` (Archive); `Part2/Part2/Controllers/StudentController.cs` (List) | ErrorViewModel | Home, Shared |
| IntroToMVC | `IntroToMVC/IntroToMVC/Controllers/HomeController.cs`; `IntroToMVC/IntroToMVC/Controllers/StudentController.cs` (Index, Create GET and POST, Details) | StudentModel, with an in-memory static list in the controller | Home, Student, Shared |
| Module3 | `Module3/Module3/Controllers/HomeController.cs`; `Module3/Module3/Controllers/StudentController.cs` (class StudentsController: Details, List, Message) | StudentModel, with a fixed sample list | Home, Students (Details, List, Message, StudentCard partial), Shared |
| Module4 | `Module4/Module4/Controllers/HomeController.cs`; `Module4/Module4/Controllers/StudnetController.cs` (Index, Greet, Filter, create GET and POST, Success) | student model in `Module4/Module4/Models/student.cs` | Home and Shared only. No views exist for the StudnetController actions. |
| ClassTask | `ClassTask/ClassTask/Controllers/HomeController.cs`; `ClassTask/ClassTask/Controllers/studentController.cs` (Index, Create GET and POST); `ClassTask/ClassTask/Controllers/EnrollmentController.cs` (Create GET and POST) | StudentModel and EnrollmentModel, with an in-memory list | Home, Student, Enrollment, Shared |
| DatabaseProblems | `DatabaseProblems/DatabaseProblems/Controllers/HomeController.cs`; `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (class EmployeesController: Index, SeniorEmployees, DepartmentAverage, HighestPaidPerDepartment) | `DatabaseProblems/DatabaseProblems/Data/TempDbContext.cs`, `DatabaseProblems/DatabaseProblems/Models/Employee.cs`, `DatabaseProblems/DatabaseProblems/Models/DepartmentAverageViewModel.cs` | Home, Employees, Shared |

### Level 2 detail: DatabaseProblems

This is the only application with a data layer. The other applications keep their data in memory.

```mermaid
flowchart LR
    ctrl["EmployeesController"] -- "LINQ queries" --> ctx["TempDbContext"]
    ctx -- "DbSet of Employee" --> model["Employee model"]
    ctrl -- "builds report rows" --> vm["DepartmentAverageViewModel"]
    ctrl -- "returns view with model" --> views["Employees views"]
    ctx -- "SQL over DefaultConnection" --> table["SQL Server table Employee"]
```

The `Employee` class maps to the table named `Employee` with the `Table` attribute. The `TempDbContext` class has one set, `Employees`. The repository has no migration or schema script.
