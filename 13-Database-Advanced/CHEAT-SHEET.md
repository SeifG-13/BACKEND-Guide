# Database Advanced — Quick Revision Cheat Sheet

## SQL Fundamentals
```sql
-- CRUD
SELECT * FROM Products WHERE Price > 100 ORDER BY Name;
INSERT INTO Products (Name, Price) VALUES ('Widget', 9.99);
UPDATE Products SET Price = 12.99 WHERE Id = 1;
DELETE FROM Products WHERE IsDiscontinued = 1;

-- JOINs
INNER JOIN   → only matching rows
LEFT JOIN    → all left + matching right (NULL if no match)
RIGHT JOIN   → all right + matching left
CROSS JOIN   → cartesian product (every combination)

-- Aggregation
SELECT Category, COUNT(*), AVG(Price) FROM Products GROUP BY Category HAVING COUNT(*) > 5;

-- CTE
WITH ExpensiveProducts AS (SELECT * FROM Products WHERE Price > 100)
SELECT * FROM ExpensiveProducts ORDER BY Price DESC;

-- Window Function
SELECT Name, Price, ROW_NUMBER() OVER (PARTITION BY Category ORDER BY Price DESC) AS Rank FROM Products;
```

## Indexing
```sql
-- Types
CREATE INDEX IX_Products_Name ON Products(Name);                   -- Non-clustered
CREATE UNIQUE INDEX IX_Users_Email ON Users(Email);                -- Unique
CREATE INDEX IX_Orders_Status ON Orders(CustomerId) INCLUDE (Total); -- Covering
CREATE INDEX IX_Active ON Products(Name) WHERE IsActive = 1;       -- Filtered

-- EF Core
builder.HasIndex(p => p.Email).IsUnique();
builder.HasIndex(p => p.Name);
builder.HasIndex(p => new { p.LastName, p.FirstName });            -- Composite
```
```
Index tips:
  ✓ Index columns used in WHERE, JOIN, ORDER BY
  ✓ Put most selective column first in composite index
  ✓ Use INCLUDE for columns in SELECT but not in WHERE
  ✗ Don't over-index (slows writes, uses disk space)
```

## Transactions & ACID
```
A — Atomicity:    All or nothing
C — Consistency:  Valid state before and after
I — Isolation:    Transactions don't interfere
D — Durability:   Committed data survives crashes
```
```csharp
// EF Core — implicit transaction on SaveChanges
await _db.SaveChangesAsync();  // Everything in one transaction

// Explicit transaction
using var tx = await _db.Database.BeginTransactionAsync();
try {
    _db.Orders.Add(order);
    await _db.SaveChangesAsync();
    await _db.Database.ExecuteSqlRawAsync("UPDATE Inventory SET Stock = Stock - 1");
    await tx.CommitAsync();
} catch { await tx.RollbackAsync(); throw; }
```

## Isolation Levels
```
Read Uncommitted → Dirty reads possible (fastest)
Read Committed   → Only committed data (SQL Server default)
Repeatable Read  → Locked rows can't change during transaction
Serializable     → Full isolation (slowest, most blocking)
Snapshot         → Each transaction sees a consistent snapshot
```

## Database Splitting & Sharding
```
Vertical Split:     Separate DbContexts per bounded context
Read/Write Split:   Write → Primary, Read → Replica
Horizontal Sharding: Split data by key (UserId % N) across databases
Table Partitioning:  Split large table by range (OrderDate by year)
```

## Connection Pooling
```csharp
// Connection string pooling settings
"Server=...;Pooling=true;Min Pool Size=5;Max Pool Size=100;Connection Lifetime=300;"

// DbContext pooling (EF Core)
builder.Services.AddDbContextPool<AppDbContext>(o => o.UseSqlServer(connStr), poolSize: 128);
// Reuses DbContext instances — reduces allocation overhead
```

## Query Optimization
```csharp
// ✅ Good practices
.AsNoTracking()                                    // Read-only queries
.Select(p => new { p.Id, p.Name })                 // Projection (fewer columns)
.AsSplitQuery()                                    // Avoid cartesian explosion
.Where(p => p.IsActive).Take(20)                   // Filter early, limit results
await _db.Products.ExecuteDeleteAsync(...)          // Bulk ops (no loading)

// Compiled queries (reusable, no expression tree overhead)
private static readonly Func<AppDbContext, int, Task<Product?>> GetById =
    EF.CompileAsyncQuery((AppDbContext db, int id) => db.Products.FirstOrDefault(p => p.Id == id));

// Debug
var sql = query.ToQueryString();                   // See generated SQL
```

## Stored Procedures
```csharp
// Call via EF Core
var products = await _db.Products.FromSqlRaw("EXEC GetTopProducts @Count = {0}", 10).ToListAsync();

// Create in migration
migrationBuilder.Sql(@"CREATE PROCEDURE GetTopProducts @Count INT AS SELECT TOP(@Count) * FROM Products ORDER BY Sales DESC");
```

## Database Seeding
```csharp
// HasData (migration-based)
builder.Entity<Role>().HasData(new Role { Id = 1, Name = "Admin" }, new Role { Id = 2, Name = "User" });

// Custom seeder (runtime)
public class DatabaseSeeder(AppDbContext db) {
    public async Task SeedAsync() {
        if (!await db.Roles.AnyAsync())
            db.Roles.AddRange(roles);
        await db.SaveChangesAsync();
    }
}
```
