# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| Action | A public method on a controller. The method runs for a matching request. |
| ASP.NET Core MVC | The Model-View-Controller web framework in .NET, used by all seven applications. |
| Attribute routing | Routes set with `[Route]` attributes on controllers or actions. Used in Part2. |
| Anti-forgery token | A value in a POST form that the server checks with `ValidateAntiForgeryToken`. |
| Conventional routing | Routes built from a template with controller, action and id segments, with defaults of Home and Index. |
| Data annotations | Attributes such as `Required` and `Range` on model properties, checked by the framework. |
| DbContext | The Entity Framework Core class that connects models to the database. Used by TempDbContext. |
| DbSet | A typed collection in a DbContext that maps to a table. |
| Entity Framework Core (EF Core) | The object-relational mapper used by DatabaseProblems. |
| Kestrel | The web server built into ASP.NET Core. Runs each application (inferred). |
| Layout | A shared Razor template with the page frame, for example `_Layout.cshtml`. |
| Model | A C# class that holds data for a view or a form. |
| ModelState | The validation result for a bound model. Checked in POST actions. |
| Partial view | A Razor view rendered inside another view with the partial tag. Used in Module3. |
| Razor view | A `.cshtml` file that mixes HTML and C# to render a page. |
| Solution (.slnx) | The Visual Studio file that groups one project. Each application has one. |
| Tag helper | A Razor feature for HTML attributes such as `asp-for` and `asp-action`. |
| TFM (target framework moniker) | The .NET version a project builds for, here `net10.0`. |
| Vendored library | A third-party library copied into the wwwroot lib folder, such as Bootstrap or jQuery. |
| ViewBag and ViewData | Dictionaries that pass extra values from a controller to a view. |
| HSTS | An HTTP header that tells browsers to use HTTPS only. Enabled outside Development. |
| Development environment | The `ASPNETCORE_ENVIRONMENT` value that shows detailed error pages. |
