# 12. Glossary

This section defines the terms used in the code and in these docs, in alphabetical order.

| Term | Definition in this repository |
|------|-------------------------------|
| Action | A public method on a controller. The method runs for a matching request. |
| ADR | Architecture Decision Record. A short document that records one decision, its options and its consequences. See the [ADR index](../04-adr/README.md). |
| annotation (data annotation) | An attribute such as `Required` or `Range` on a model property, checked by the framework. See [section 8](08-crosscutting-concepts.md). |
| anti-forgery token | A value in a POST form that the server checks with `[ValidateAntiForgeryToken]`. |
| arc42 | A standard template of 12 sections for describing a software architecture. This folder follows it. |
| attribute routing | Routes set with `[Route]` attributes on controllers or actions. Used in Part2. |
| C4 model | A set of diagrams at four zoom levels (context, container, component, code). See the [C4 index](../03-c4-model/README.md). |
| conventional routing | Routes built from a template with controller, action and id segments, with the defaults Home and Index. |
| DbContext | The Entity Framework Core class that connects models to the database. Used by `TempDbContext`. |
| DbSet | A typed collection in a DbContext that maps to a table. |
| Development environment | The `ASPNETCORE_ENVIRONMENT` value `Development`. It shows detailed error pages. |
| Employee table | The SQL Server table that the DatabaseProblems application reads. The repository does not define it. |
| Entity Framework Core (EF Core) | The object-relational mapper used by DatabaseProblems. |
| HSTS | HTTP Strict Transport Security. A response header that tells browsers to use HTTPS only. Enabled outside Development. |
| Kestrel | The web server built into ASP.NET Core. It runs each application (inferred). |
| Learner | The person who runs the exercises and reads the code. A role, not a named person. |
| Layout | A shared Razor template with the page frame, for example `_Layout.cshtml`. |
| MADR | Markdown Architectural Decision Records. The format of the ADRs in this repository. |
| Model | A C# class that holds data for a view or a form. |
| ModelState | The validation result for a bound model. Checked in POST actions. |
| Partial view | A Razor view rendered inside another view with the partial tag. Used in Module3. |
| Razor view | A `.cshtml` file that mixes HTML and C# to render a page. |
| RTM | Requirements traceability matrix. It links each requirement to its design, code and tests. See the [RTM](../05-rtm/README.md). |
| Solution (.slnx) | The Visual Studio file that groups one project. Each application has one. |
| Tag helper | A Razor feature for HTML attributes such as `asp-for` and `asp-action`. |
| TFM (target framework moniker) | The .NET version that a project builds for, here `net10.0`. |
| Vendored library | A third-party library copied into the `wwwroot/lib` folder, such as Bootstrap or jQuery. |
| ViewBag and ViewData | Dictionaries that pass extra values from a controller to a view. Used in Module3 and in the ClassTask enrollment message. |

**Evidence:** the terms are used in the controllers, models, views and `.csproj` files named in sections 2, 5 and 8.
