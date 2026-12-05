# 6. Runtime view

Three scenarios show the main runtime paths. They were read from the code and have not been run (inferred from reading).

## Scenario 1: senior employees list (DatabaseProblems)

A learner opens the senior employees page. The default route sends the request to `EmployeesController.SeniorEmployees`. The query keeps employees with more than 5 years of experience, highest salary first. The `Index` view renders the list.

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Routing
    participant C as EmployeesController
    participant D as TempDbContext
    participant S as SQL Server
    participant V as Index view
    B->>R: GET Employees SeniorEmployees
    R->>C: call SeniorEmployees
    C->>D: Employees where ExperienceYears above 5, order by Salary descending
    D->>S: SQL query over DefaultConnection
    S-->>D: matching rows
    D-->>C: list of Employee
    C->>V: render Index with the list
    V-->>B: HTML table
```

## Scenario 2: course enrollment form (ClassTask)

A learner submits the enrollment form. The request must carry an anti-forgery token. Data annotations check the student name, the student ID format (two digits, a dash, five digits, a dash and one digit), the email, the course name, the credit range (1 to 4) and the enrollment date. A valid form sets a success message and clears the form. An invalid form shows the errors again.

```mermaid
sequenceDiagram
    participant B as Browser
    participant C as EnrollmentController
    participant M as EnrollmentModel
    participant V as Create view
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

The enrollment data is not saved. The success message is the only result.

## Scenario 3: create a student (IntroToMVC)

A learner posts the create-student form with a name, a department and a CGPA. The controller checks the model. A valid student gets the next ID (the list count plus one), is added to a static list, and the browser is redirected to the list page. The list is lost when the application restarts.

```mermaid
sequenceDiagram
    participant B as Browser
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

Note: the `id` property carries a `Required` attribute and the create form has no id field. The form may always fail validation. This is inferred from reading the model and has not been run. See [section 11](11-risks-and-technical-debt.md).
