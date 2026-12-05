# Requirements traceability matrix

Last reviewed: 2026-12-05

## 1. Where the requirements come from

The repository has no README and no requirements document. The requirements below are therefore inferred from the code. Where a code comment describes an exercise, the comment is named as the source. Each row links the requirement to its design (arc42 section or ADR), its code and its tests.

Status legend:

| Status | Meaning |
|--------|---------|
| Implemented | The code for the requirement exists and reads correctly. It has not been run. |
| Partial | The code exists, but part of it is missing or probably wrong. The gap is named in the row. |
| Not implemented | The requirement is described (in a comment or in the quality goals), but the code does not do it. |
| Unverified | Static reading cannot tell whether the requirement is met. |

## 2. Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | List all employees, newest joiner first | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (comment Q3(a)) | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, `DatabaseProblems/DatabaseProblems/Views/Employees/Index.cshtml` | None (no automated test) | Implemented |
| FR-02 | List employees with more than 5 years of experience, highest salary first | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (comment Q3(b)) | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, `DatabaseProblems/DatabaseProblems/Views/Employees/Index.cshtml` | None (no automated test) | Implemented |
| FR-03 | Show the average salary of each department, highest first | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (comment Q3(c)) | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `DatabaseProblems/DatabaseProblems/Models/DepartmentAverageViewModel.cs`, `DatabaseProblems/DatabaseProblems/Views/Employees/DepartmentAverage.cshtml` | None (no automated test) | Implemented |
| FR-04 | Show the highest paid employee of each department (bonus) | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (comment BONUS) | [§5](../architecture/05-building-block-view.md) | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, `DatabaseProblems/DatabaseProblems/Views/Employees/HighestPaidPerDepartment.cshtml` | None (no automated test) | Implemented |
| FR-05 | Part1 endpoints return a text greeting, JSON, a file download, a redirect and a not-found response | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-build-exercises-as-aspnet-core-mvc-apps.md) | `Part1/Part1/Controllers/StudentsController.cs` | None (no automated test) | Implemented |
| FR-06 | Part2 routes: product pages, shop pages, blog archive, an about page and a student list | Inferred from code (routing comments in `Part2/Part2/Controllers/ProductController.cs`) | [§8](../architecture/08-crosscutting-concepts.md), [§5](../architecture/05-building-block-view.md) | `Part2/Part2/Program.cs`, `Part2/Part2/Controllers/ProductController.cs`, `Part2/Part2/Controllers/ShopController.cs`, `Part2/Part2/Controllers/BlogController.cs`, `Part2/Part2/Controllers/HomeController.cs`, `Part2/Part2/Controllers/StudentController.cs` | None (no automated test) | Partial: the blog default action is spelt `Achive` (R-04) |
| FR-07 | Module3 details page shows the student name, age, next year's age, an upper-case name and the active state | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Module3/Module3/Controllers/StudentController.cs`, `Module3/Module3/Views/Students/Details.cshtml`, `Module3/Module3/Models/StudentModel.cs` | None (no automated test) | Implemented |
| FR-08 | Module3 list page shows every student, with one partial view per student | Inferred from code (comment in `Module3/Module3/Controllers/StudentController.cs`) | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `Module3/Module3/Controllers/StudentController.cs`, `Module3/Module3/Views/Students/List.cshtml`, `Module3/Module3/Views/Students/StudentCard.cshtml` | None (no automated test) | Partial: the partial is named `_StudentCard` but the file is `StudentCard.cshtml` (R-02) |
| FR-09 | Module3 message page shows text passed through ViewBag and ViewData | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Module3/Module3/Controllers/StudentController.cs`, `Module3/Module3/Views/Students/Message.cshtml` | None (no automated test) | Implemented |
| FR-10 | IntroToMVC: add a student with a name, a department and a CGPA from 0 to 4 | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-validate-input-with-data-annotations.md) | `IntroToMVC/IntroToMVC/Controllers/StudentController.cs`, `IntroToMVC/IntroToMVC/Models/StudentModel.cs`, `IntroToMVC/IntroToMVC/Views/Student/Create.cshtml` | None (no automated test) | Partial: the `Required` rule on `id` may block every create (R-05, inferred) |
| FR-11 | IntroToMVC: list the students added since the application started | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `IntroToMVC/IntroToMVC/Controllers/StudentController.cs`, `IntroToMVC/IntroToMVC/Views/Student/Index.cshtml` | None (no automated test) | Implemented |
| FR-12 | IntroToMVC: show the details of a student by id | Inferred from code | [§11](../architecture/11-risks-and-technical-debt.md) | `IntroToMVC/IntroToMVC/Controllers/StudentController.cs`, `IntroToMVC/IntroToMVC/Views/Student/Details.cshtml` | None (no automated test) | Partial: the action returns fixed sample data, not the stored student (R-07) |
| FR-13 | ClassTask: register a student with name, email, course code, credit hours from 1 to 4 and a semester fee from 5000 to 100000 | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-in-memory-data-and-ef-core-for-database-exercise.md), [ADR-0005](../adr/0005-validate-input-with-data-annotations.md) | `ClassTask/ClassTask/Controllers/studentController.cs`, `ClassTask/ClassTask/Models/StudentModel.cs`, `ClassTask/ClassTask/Views/Student/Create.cshtml` | None (no automated test) | Implemented |
| FR-14 | ClassTask: enroll a student in a course, with a student ID format check and a success message | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-validate-input-with-data-annotations.md) | `ClassTask/ClassTask/Controllers/EnrollmentController.cs`, `ClassTask/ClassTask/Models/EnrollmentModel.cs`, `ClassTask/ClassTask/Views/Enrollment/Create.cshtml` | None (no automated test) | Partial: a success message is shown, but the enrollment is not stored |
| FR-15 | Module4: greet a user by name, and show a page number and sort value from the query string | Inferred from code | [§5](../architecture/05-building-block-view.md) | `Module4/Module4/Controllers/StudnetController.cs` | None (no automated test) | Implemented |
| FR-16 | Module4: a create-student form that checks name, age from 18 to 100 and email | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-validate-input-with-data-annotations.md) | `Module4/Module4/Controllers/StudnetController.cs`, `Module4/Module4/Models/student.cs` | None (no automated test) | Partial: the action has no views and does not save the student (R-03) |
| NFR-01 | Forms check input on the server, with messages next to each field | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-validate-input-with-data-annotations.md) | `ClassTask/ClassTask/Models/EnrollmentModel.cs`, `Module4/Module4/Models/student.cs`, `IntroToMVC/IntroToMVC/Models/StudentModel.cs` | None (no automated test) | Partial: the IntroToMVC rules sit on the wrong properties (R-05) |
| NFR-02 | POST forms are protected against forged requests with an anti-forgery token | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `ClassTask/ClassTask/Controllers/EnrollmentController.cs`, `ClassTask/ClassTask/Controllers/studentController.cs`, `Module4/Module4/Controllers/StudnetController.cs` | None (no automated test) | Partial: the IntroToMVC create POST has no token (R-06) |
| NFR-03 | Error details are shown only in the Development environment | Inferred from code | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `Part1/Part1/Program.cs`, `DatabaseProblems/DatabaseProblems/Program.cs`, `Module4/Module4/Views/Shared/Error.cshtml` | None (no automated test) | Implemented |
| NFR-04 | Database credentials are kept out of source files | Inferred from code (quality goal in [section 1](../architecture/01-introduction-and-goals.md)) | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `DatabaseProblems/DatabaseProblems/appsettings.json`, `DatabaseProblems/DatabaseProblems/Program.cs` | None (no automated test) | Not implemented: a connection string with a password is in the committed settings file (R-01) |

## 3. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 16 |
| Non-functional requirements (NFR) | 4 |
| Total requirements | 20 |
| With automated tests | 0 |
| Implemented | 11 |
| Partial | 8 |
| Not implemented | 1 |
| Unverified | 0 |

The repository has no test project. Every requirement is verified by reading only.

## 4. Gaps

**Requirements without automated tests**

- All 20 requirements. The repository has no test project. See R-09 in [section 11](../architecture/11-risks-and-technical-debt.md).

**Partial or missing**

- FR-06: the Part2 blog default action is spelt `Achive` (R-04).
- FR-08: the Module3 list page uses a partial name that does not match its file (R-02).
- FR-10 and NFR-01: the IntroToMVC `id` attribute carries a required rule, and the create form has no id field (R-05, inferred).
- FR-12: the IntroToMVC details page shows fixed sample data (R-07).
- FR-14: the ClassTask enrollment is not stored.
- FR-16: the Module4 create flow has no views and does not save (R-03).
- NFR-02: the IntroToMVC create POST has no anti-forgery token (R-06).
- NFR-04: a connection string with a password is committed (R-01). The value is not repeated here.

**Documented features missing from the code**

- The DatabaseProblems table. The code expects an `Employee` table, but the repository has no schema or seed script (R-13).
- Module4 views for the StudnetController actions (Index, create and Success). Their absence is noted in FR-16.

**Runtime checks not done**

- No application was run. Runtime findings for FR-08, FR-10, FR-16 and R-02, R-03 and R-05 are inferred from the code and need a manual check.
