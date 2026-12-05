# Requirements traceability matrix

The repository has no README and no requirements document, so every requirement below is inferred from the code (source `Inferred from code`), or taken from a code comment that describes an exercise. The matrix was traced against commit `8082cfe` on 2026-12-06. It links each requirement to its design (arc42 section or ADR), its code and its tests. No automated tests exist, so the verification column says `None` for every row.

**Status legend:** `Implemented` (the code exists and does what the requirement says) · `Partial` (some of it exists, and the gap is named in the row) · `Not implemented` (stated but missing in code) · `Unverified` (reading the code cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | List all employees, newest joiner first | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (comment Q3(a)) | [section 5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, `DatabaseProblems/DatabaseProblems/Views/Employees/Index.cshtml` | None (no automated test) | Implemented |
| FR-02 | List employees with more than 5 years of experience, highest salary first | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (comment Q3(b)) | [section 6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, `DatabaseProblems/DatabaseProblems/Views/Employees/Index.cshtml` | None (no automated test) | Implemented |
| FR-03 | Show the average salary of each department, highest average first | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (comment Q3(c)) | [section 5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `DatabaseProblems/DatabaseProblems/Models/DepartmentAverageViewModel.cs`, `DatabaseProblems/DatabaseProblems/Views/Employees/DepartmentAverage.cshtml` | None (no automated test) | Implemented |
| FR-04 | Show the highest paid employee of each department (bonus) | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs` (comment BONUS) | [section 5](../02-arc42/05-building-block-view.md) | `DatabaseProblems/DatabaseProblems/Controllers/EmployeeController.cs`, `DatabaseProblems/DatabaseProblems/Views/Employees/HighestPaidPerDepartment.cshtml` | None (no automated test) | Implemented |
| FR-05 | Part1 endpoints return a text greeting, JSON, a file download, a redirect and a not-found response | Inferred from code | [section 5](../02-arc42/05-building-block-view.md), [ADR-0002](../04-adr/0002-build-exercises-as-aspnet-core-mvc-apps.md) | `Part1/Part1/Controllers/StudentsController.cs` | None (no automated test) | Implemented |
| FR-06 | Part2 routes: product pages, shop pages, blog archive, an about page and a student list | Inferred from code (routing in `Part2/Part2/Program.cs` and the Part2 controllers) | [section 8](../02-arc42/08-crosscutting-concepts.md#routing), [section 5](../02-arc42/05-building-block-view.md) | `Part2/Part2/Program.cs`, `Part2/Part2/Controllers/ProductController.cs`, `Part2/Part2/Controllers/ShopController.cs`, `Part2/Part2/Controllers/BlogController.cs`, `Part2/Part2/Controllers/HomeController.cs`, `Part2/Part2/Controllers/StudentController.cs` | None (no automated test). Gap: the blog default action is spelt `Achive` (R-04). | Partial |
| FR-07 | Module3 details page shows the student name, age, next year's age, an upper-case name and the active state | Inferred from code | [section 5](../02-arc42/05-building-block-view.md) | `Module3/Module3/Controllers/StudentController.cs`, `Module3/Module3/Views/Students/Details.cshtml`, `Module3/Module3/Models/StudentModel.cs` | None (no automated test) | Implemented |
| FR-08 | Module3 list page shows every student, with one partial view per student | Inferred from code (comment in `Module3/Module3/Controllers/StudentController.cs`) | [section 5](../02-arc42/05-building-block-view.md), [section 11](../02-arc42/11-risks-and-technical-debt.md) | `Module3/Module3/Controllers/StudentController.cs`, `Module3/Module3/Views/Students/List.cshtml`, `Module3/Module3/Views/Students/StudentCard.cshtml` | None (no automated test). Gap: the list uses the partial name `_StudentCard`, but the file name has no underscore (R-02). | Partial |
| FR-09 | Module3 message page shows text passed through ViewBag and ViewData | Inferred from code | [section 5](../02-arc42/05-building-block-view.md) | `Module3/Module3/Controllers/StudentController.cs`, `Module3/Module3/Views/Students/Message.cshtml` | None (no automated test) | Implemented |
| FR-10 | IntroToMVC: add a student with a name, a department and a CGPA from 0 to 4 | Inferred from code | [section 6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-validate-input-with-data-annotations.md) | `IntroToMVC/IntroToMVC/Controllers/StudentController.cs`, `IntroToMVC/IntroToMVC/Models/StudentModel.cs`, `IntroToMVC/IntroToMVC/Views/Student/Create.cshtml` | None (no automated test). Gap: the `Required` rule on `id` probably blocks every create, because the form has no id field (R-05, inferred). | Partial |
| FR-11 | IntroToMVC: list the students added since the application started | Inferred from code | [section 6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `IntroToMVC/IntroToMVC/Controllers/StudentController.cs`, `IntroToMVC/IntroToMVC/Views/Student/Index.cshtml` | None (no automated test) | Implemented |
| FR-12 | IntroToMVC: show the details of a student by id | Inferred from code | [section 11](../02-arc42/11-risks-and-technical-debt.md) | `IntroToMVC/IntroToMVC/Controllers/StudentController.cs`, `IntroToMVC/IntroToMVC/Views/Student/Details.cshtml` | None (no automated test). Gap: the action builds sample data for the id, not the stored student (R-07). | Partial |
| FR-13 | ClassTask: register a student with name, email, course code, credit hours from 1 to 4 and a semester fee from 5000 to 100000 | Inferred from code | [section 5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md), [ADR-0005](../04-adr/0005-validate-input-with-data-annotations.md) | `ClassTask/ClassTask/Controllers/studentController.cs`, `ClassTask/ClassTask/Models/StudentModel.cs`, `ClassTask/ClassTask/Views/Student/Create.cshtml` | None (no automated test) | Implemented |
| FR-14 | ClassTask: enroll a student in a course, with a student ID format check and a success message | Inferred from code | [section 6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-validate-input-with-data-annotations.md) | `ClassTask/ClassTask/Controllers/EnrollmentController.cs`, `ClassTask/ClassTask/Models/EnrollmentModel.cs`, `ClassTask/ClassTask/Views/Enrollment/Create.cshtml` | None (no automated test). Gap: a success message is shown, but the enrollment is not stored. | Partial |
| FR-15 | Module4: greet a user by name, and show a page number and sort value from the query string | Inferred from code | [section 5](../02-arc42/05-building-block-view.md) | `Module4/Module4/Controllers/StudnetController.cs` | None (no automated test) | Implemented |
| FR-16 | Module4: a create-student form that checks name, age from 18 to 100 and email | Inferred from code | [section 5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-validate-input-with-data-annotations.md) | `Module4/Module4/Controllers/StudnetController.cs`, `Module4/Module4/Models/student.cs` | None (no automated test). Gap: the create action has no view and does not save the student (R-03). | Partial |
| FR-17 | ClassTask: list the students registered since the application started | Inferred from code | [section 6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `ClassTask/ClassTask/Controllers/studentController.cs`, `ClassTask/ClassTask/Views/Student/Index.cshtml` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Forms check input on the server, with messages next to each field | Inferred from code | [section 8](../02-arc42/08-crosscutting-concepts.md#validation), [ADR-0005](../04-adr/0005-validate-input-with-data-annotations.md) | `ClassTask/ClassTask/Models/EnrollmentModel.cs`, `Module4/Module4/Models/student.cs`, `IntroToMVC/IntroToMVC/Models/StudentModel.cs` | None (no automated test). Gap: the IntroToMVC rules sit on the wrong properties (R-05). | Partial |
| NFR-02 | POST forms are protected against forged requests with an anti-forgery token | Inferred from code | [section 8](../02-arc42/08-crosscutting-concepts.md#anti-forgery) | `ClassTask/ClassTask/Controllers/EnrollmentController.cs`, `ClassTask/ClassTask/Controllers/studentController.cs`, `Module4/Module4/Controllers/StudnetController.cs` | None (no automated test). Gap: the IntroToMVC create POST has no token (R-06). | Partial |
| NFR-03 | Error details are shown only in the Development environment | Inferred from code | [section 7](../02-arc42/07-deployment-view.md), [section 8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `Part1/Part1/Program.cs`, `DatabaseProblems/DatabaseProblems/Program.cs`, `Module4/Module4/Views/Shared/Error.cshtml` | None (no automated test) | Implemented |
| NFR-04 | Database credentials are kept out of source files | Inferred from code (quality goal in [section 1](../02-arc42/01-introduction-and-goals.md)) | [section 7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-in-memory-data-and-ef-core-for-database-exercise.md) | `DatabaseProblems/DatabaseProblems/appsettings.json`, `DatabaseProblems/DatabaseProblems/Program.cs` | None (no automated test). Gap: a connection string with a password is in the committed settings file (R-01). | Not implemented |
| NFR-05 | HTTP requests are redirected to HTTPS in every application | Inferred from code | [section 8](../02-arc42/08-crosscutting-concepts.md#security), [section 10](../02-arc42/10-quality-requirements.md) | `Part1/Part1/Program.cs`, `Part2/Part2/Program.cs`, `IntroToMVC/IntroToMVC/Program.cs`, `Module3/Module3/Program.cs`, `Module4/Module4/Program.cs`, `ClassTask/ClassTask/Program.cs`, `DatabaseProblems/DatabaseProblems/Program.cs` (`UseHttpsRedirection`) | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 17 |
| Non-functional requirements (NFR) | 5 |
| Total requirements | 22 |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 13 / 8 / 1 / 0 / 0 |

New IDs added on 2026-12-06: FR-17 (ClassTask student list, which the earlier matrix missed) and NFR-05 (HTTPS redirection, which the earlier matrix missed).

## Gaps

**No automated test:** all 22 requirements. The repository has no test project (R-09 in [section 11](../02-arc42/11-risks-and-technical-debt.md)).

**Partial or not implemented:**

- FR-06: the Part2 blog default action is spelt `Achive` (R-04).
- FR-08: the Module3 list page uses a partial name that does not match its file (R-02).
- FR-10 and NFR-01: the IntroToMVC `id` attribute carries a required rule, and the create form has no id field (R-05, inferred).
- FR-12: the IntroToMVC details page shows sample data, not the stored student (R-07).
- FR-14: the ClassTask enrollment is not stored.
- FR-16: the Module4 create action has no view and does not save (R-03).
- NFR-02: the IntroToMVC create POST has no anti-forgery token (R-06).
- NFR-04: a connection string with a password is committed (R-01). The value is not repeated here.

**Documented features missing from the code:**

- The DatabaseProblems table. The code expects an `Employee` table, but the repository has no schema or seed script (R-13).

**Runtime checks not done:** no application was run. The findings for FR-08, FR-10, FR-16 and R-02, R-03 and R-05 are inferred from the code and need a manual check.
