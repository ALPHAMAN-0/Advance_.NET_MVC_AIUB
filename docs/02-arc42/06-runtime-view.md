# 6. Runtime view

This section follows three request paths through the code. They were read from the code and have not been run (inferred from reading). The participant names match the [C4 container and component views](../03-c4-model/README.md).

## Scenario 1: senior employees list (DatabaseProblems)

A learner opens the senior employees page. The default route sends the request to `EmployeesController.SeniorEmployees`. The query keeps employees with more than 5 years of experience, highest salary first. The `Index` view renders the list, because `SeniorEmployees` reuses it.

```mermaid
sequenceDiagram
    participant B as Learner's browser
    participant R as Routing
    participant C as EmployeesController
    participant D as TempDbContext
    participant S as SQL Server Database
    participant V as Index view
    B->>R: GET /Employees/SeniorEmployees
    R->>C: call SeniorEmployees
    C->>D: Employees where ExperienceYears above 5, order by Salary descending
    D->>S: SQL query over the DefaultConnection setting
    S-->>D: matching rows
    D-->>C: list of Employee
    C->>V: render Index with the list
    V-->>B: HTML table
```

Notable points:

- The query runs on the database server, not in memory. Only matching rows return (`DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`).
- If the database cannot be reached, the controller does not catch the error, so the generic error page is shown (R-14).

## Scenario 2: course enrollment form (ClassTask)

A learner submits the enrollment form. The request must carry an anti-forgery token. Data annotations check the student name, the student ID format (two digits, a dash, five digits, a dash and one digit, for example `22-12345-1`), the email, the course name, the credit range (1 to 4) and the enrollment date. A valid form sets a success message in `ViewBag`, clears the model state and shows an empty form. An invalid form shows the errors again.

```mermaid
sequenceDiagram
    participant B as Learner's browser
    participant C as EnrollmentController
    participant M as EnrollmentModel
    participant V as Enrollment Create view
    B->>C: POST Enrollment Create with form fields and token
    C->>C: check anti-forgery token
    C->>M: bind fields and run data annotations
    alt model is invalid
        C->>V: return form with errors
        V-->>B: form with error messages
    else model is valid
        C->>C: set success message and clear ModelState
        C->>V: return empty form
        V-->>B: form with success message
    end
```

Notable points:

- The enrollment is not saved. The success message is the only result (FR-14).
- The anti-forgery check is `[ValidateAntiForgeryToken]` on the POST action (`ClassTask/ClassTask/Controllers/EnrollmentController.cs`).

## Scenario 3: create a student (IntroToMVC)

A learner posts the create-student form with a name, a department and a CGPA. The controller checks the model. A valid student gets the next ID (the list count plus one), is added to a static list, and the browser is redirected to the list page. The list is lost when the application restarts.

```mermaid
sequenceDiagram
    participant B as Learner's browser
    participant C as StudentController
    participant L as Static student list
    B->>C: POST Student Create with name, dept and cgpa
    C->>C: check ModelState
    alt model is valid
        C->>L: add student with id equal to count plus one
        C-->>B: redirect to Student Index
        B->>C: GET Student Index
        C-->>B: list page with all students
    else model is invalid
        C-->>B: form again with validation messages
    end
```

Notable points:

- The `id` property carries a `Required` attribute, and the create form has no `id` field. The form probably fails validation every time (inferred from reading the model and the view; not run). See R-05 in [section 11](11-risks-and-technical-debt.md).
- The create POST has no anti-forgery token (R-06).

**Evidence:** `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, `ClassTask/ClassTask/Controllers/EnrollmentController.cs`, `ClassTask/ClassTask/Models/EnrollmentModel.cs`, `IntroToMVC/IntroToMVC/Controllers/StudentController.cs`, `IntroToMVC/IntroToMVC/Models/StudentModel.cs`, `IntroToMVC/IntroToMVC/Views/Student/Create.cshtml`.
