# ADR-0004: In-memory data, and EF Core with SQL Server for the database exercise

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated evidence is in the repository.

## Context

Most exercises need data only while the app runs, so they keep it in static lists in the controller (IntroToMVC and ClassTask). The DatabaseProblems exercise reads an existing `Employee` table. Its `Employee` class maps to that table, and its `DbContext` is registered with the SQL Server provider. The connection string is read from configuration under the name `DefaultConnection`. There are no migrations.

## Decision

Early exercises keep their data in static in-memory lists. The DatabaseProblems exercise reads a SQL Server table through Entity Framework Core 10 with the SQL Server provider.

## Alternatives Considered

### Alternative 1: A database in every exercise
- **Pros**: Data persists. Closer to real applications.
- **Cons**: Each exercise needs a server and a schema before it can run.
- **Why not**: Reason not stated in the repository. (inferred: the early exercises focus on MVC)

### Alternative 2: SQLite or another local file database
- **Pros**: No server to install.
- **Cons**: Does not match the SQL Server table that the course uses.
- **Why not**: Reason not stated in the repository. (inferred)

### Alternative 3: Dapper or raw ADO.NET instead of EF Core
- **Pros**: Direct SQL and fewer abstractions.
- **Cons**: More code for each query.
- **Why not**: Reason not stated in the repository. (inferred: the exercise teaches EF Core LINQ queries, which appear in the controller)

## Consequences

### Positive
- Early exercises run with no setup.
- The database exercise shows LINQ queries against a real table.

### Negative
- Data is lost when an in-memory application restarts.
- The database exercise cannot run without a SQL Server instance and the `Employee` table. The repository does not provide the table.

### Risks
- The connection string is stored in `DatabaseProblems/DatabaseProblems/appsettings.json` with a password. See [section 11](../architecture/11-risks-and-technical-debt.md), R-01. Do not repeat that value in any doc.
- In-memory lists are not thread-safe (R-08).
