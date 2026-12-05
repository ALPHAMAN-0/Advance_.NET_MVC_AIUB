# 5. Building block view

This section shows how the repository is split into building blocks, from the whole repository down to the controllers, models and views of each application. The diagrams are in the C4 model and are not copied here.

## Level 1: the repository

The repository contains seven independent web applications. They share no code. Each application is a folder with its own project file, controllers, models, views and launch settings. The [C4 container view](../03-c4-model/02-container.md) draws this level.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Part1 App | Text, JSON, file, redirect and 404 responses | `Part1/Part1/` |
| Part2 App | Conventional, named and attribute routing | `Part2/Part2/` |
| IntroToMVC App | Create, list and show students in memory | `IntroToMVC/IntroToMVC/` |
| Module3 App | Razor views with models, a partial view, ViewBag and ViewData | `Module3/Module3/` |
| Module4 App | Query string actions and a validated create form | `Module4/Module4/` |
| ClassTask App | Student registration, and course enrollment with a success message | `ClassTask/ClassTask/` |
| DatabaseProblems App | Employee reports with Entity Framework Core and SQL Server | `DatabaseProblems/DatabaseProblems/` |

## Level 2: parts of each application

Each application follows the same MVC structure. The table lists the controllers, models and views of each one. The class names are the names used in the code.

| Application | Controllers (actions) | Models and data | Views |
|-------------|-----------------------|-----------------|-------|
| Part1 | `Part1/Part1/Controllers/HomeController.cs` (Index, Privacy, Error); `Part1/Part1/Controllers/StudentsController.cs` (Index view, Hello text, info JSON, Download file, GoHome redirect, Missing 404, Noview) | ErrorViewModel | Home, Students, Shared |
| Part2 | `Part2/Part2/Controllers/HomeController.cs` (Index, Privacy, About, Error); `Part2/Part2/Controllers/ProductController.cs` (Index, List, Details, Special with two attribute routes); `Part2/Part2/Controllers/ShopController.cs` (List, Details); `Part2/Part2/Controllers/BlogController.cs` (Archive); `Part2/Part2/Controllers/StudentController.cs` (List) | ErrorViewModel | Home, Shared. The Product, Shop, Blog, Student and About actions return plain text, not views. |
| IntroToMVC | `IntroToMVC/IntroToMVC/Controllers/HomeController.cs`; `IntroToMVC/IntroToMVC/Controllers/StudentController.cs` (Index, Create GET and POST, Details) | `StudentModel`, with a static list in the controller | Home, Student, Shared |
| Module3 | `Module3/Module3/Controllers/HomeController.cs`; `Module3/Module3/Controllers/StudentController.cs` (class `StudentsController`: Details, List, Message) | `StudentModel`, with a fixed sample list | Home, Students (Details, List, Message, StudentCard partial), Shared |
| Module4 | `Module4/Module4/Controllers/HomeController.cs`; `Module4/Module4/Controllers/StudnetController.cs` (Index, Greet, Filter, create GET and POST, Success) | `student` model in `Module4/Module4/Models/student.cs` | Home and Shared only. No view exists for the Index and create actions. Success returns plain text. |
| ClassTask | `ClassTask/ClassTask/Controllers/HomeController.cs`; `ClassTask/ClassTask/Controllers/studentController.cs` (Index, Create GET and POST); `ClassTask/ClassTask/Controllers/EnrollmentController.cs` (Create GET and POST) | `StudentModel` and `EnrollmentModel`, with an in-memory list for students | Home, Student, Enrollment, Shared |
| DatabaseProblems | `DatabaseProblems/DatabaseProblems/Controllers/HomeController.cs`; `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (class `EmployeesController`: Index, SeniorEmployees, DepartmentAverage, HighestPaidPerDepartment) | `TempDbContext`, `Employee`, `DepartmentAverageViewModel` | Home, Employees, Shared |

## Level 3: inside DatabaseProblems

DatabaseProblems is the only application with a data layer. Its controller, data context, entity and view model are drawn in the [C4 component view](../03-c4-model/03-component.md). The entity's fields are in the [C4 code view](../03-c4-model/04-code.md). The repository has no migration or schema script, so the `Employee` table is created outside it (see [section 7](07-deployment-view.md)).

## Important interfaces between blocks

The applications have no interfaces between them. Inside DatabaseProblems, the controller calls the `TempDbContext` with LINQ queries. The data context reads the `Employee` table through the `DefaultConnection` setting.

**Evidence:** the controllers, models and views of each application (paths above), `DatabaseProblems/DatabaseProblems/Data/TempDbContext.cs`, `DatabaseProblems/DatabaseProblems/Models/Employee.cs`.
