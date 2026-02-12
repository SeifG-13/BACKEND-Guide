# Entity Framework & Database — Interview Questions

## EF Core Basics

**Q: What is an ORM and why use EF Core?**
> ORM (Object-Relational Mapper) maps database tables to C# classes. EF Core eliminates manual SQL, provides LINQ queries, change tracking, migrations, and relationship management. It supports multiple databases (SQL Server, PostgreSQL, SQLite).

**Q: What is Code-First vs Database-First?**
> Code-First: define C# entities → generate database via migrations. Database-First: existing database → scaffold C# entities. Code-First is preferred for new projects (full control, version-controlled migrations). Database-First for legacy databases.

**Q: Explain the purpose of DbContext.**
> DbContext represents a session with the database. It manages entity tracking, queries (via DbSet<T>), saves changes, and configures the model. It's a Unit of Work + Repository combined. Registered as Scoped (one per HTTP request).

## Migrations

**Q: What are migrations and how do they work?**
> Migrations track schema changes as C# code. `Add-Migration` creates a migration file comparing current model to previous snapshot. `Update-Database` applies pending migrations. They enable version-controlled, incremental schema evolution.

**Q: How do you rollback a migration?**
> `dotnet ef database update PreviousMigrationName` reverts to that migration. `dotnet ef migrations remove` removes the last unapplied migration file. Never delete applied migrations manually.

## Relationships

**Q: How do you configure a many-to-many relationship?**
> EF Core 5+ supports implicit join tables: `HasMany(s => s.Courses).WithMany(c => c.Students)`. For custom join entity: configure two one-to-many relationships through the join table explicitly with `HasOne/WithMany`.

**Q: What are delete behaviors? When do you use Restrict vs Cascade?**
> Cascade: deleting parent auto-deletes children (good for owned entities). Restrict: prevents deletion if children exist (safer, preserves data). SetNull: sets FK to null (optional relationships). Use Restrict for important data, Cascade for dependent data.

## Tracking & Performance

**Q: What is change tracking? When should you disable it?**
> EF Core tracks entity state changes (Added, Modified, Deleted) to generate SQL on `SaveChanges`. Disable with `AsNoTracking()` for read-only queries — it's faster (no tracking overhead, less memory). Use tracking only when you need to update entities.

**Q: What is the N+1 query problem?**
> Loading a list then lazy-loading related data per item: 1 query for orders + N queries for each order's items = N+1 queries. Fix with: `Include()` (eager loading), `Select()` (projection), or `AsSplitQuery()`.

**Q: What is the difference between `Include` and `Select` for loading related data?**
> `Include` loads full entities into memory (eager loading). `Select` projects only needed fields (generates optimized SQL). `Select` is better for read-only scenarios — less data transferred, no tracking overhead.

## Soft Delete

**Q: How do you implement soft delete in EF Core?**
> Add `IsDeleted` property. Configure a global query filter: `HasQueryFilter(e => !e.IsDeleted)`. Override `SaveChanges` to intercept `Deleted` entries and set `IsDeleted = true` instead of removing. Use `IgnoreQueryFilters()` to include deleted records when needed.

## Queries

**Q: What is `ExecuteUpdateAsync` / `ExecuteDeleteAsync`?**
> EF Core 7+ bulk operations that execute directly in the database without loading entities into memory. `ExecuteDeleteAsync` deletes matching rows. `ExecuteUpdateAsync` updates specific columns. Much faster than loading + modifying + saving individual entities.

**Q: When would you use `FromSqlRaw`?**
> For complex queries that can't be expressed in LINQ (CTEs, window functions, stored procedures). Always use parameterized queries to prevent SQL injection. Results must map to an entity or keyless entity type.

**Q: What are global query filters?**
> Filters applied automatically to all queries for an entity: `HasQueryFilter(p => !p.IsDeleted)`. Used for soft delete, multi-tenancy (`TenantId == currentTenant`). Bypassed with `IgnoreQueryFilters()` when needed.
