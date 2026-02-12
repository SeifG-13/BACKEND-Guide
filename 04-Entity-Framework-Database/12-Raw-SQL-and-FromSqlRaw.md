# Raw SQL & FromSqlRaw

## When to Use Raw SQL

EF Core handles most queries through LINQ, but sometimes you need raw SQL:

- **Complex queries** that LINQ can't express efficiently
- **Stored procedures** and database functions
- **Performance-critical** queries needing hand-tuned SQL
- **Legacy queries** already written in SQL
- **Bulk operations** not supported by LINQ

---

## FromSqlRaw — Query Entities

Returns entities that EF Core can track:

```csharp
// Simple query
var products = await _context.Products
    .FromSqlRaw("SELECT * FROM Products WHERE Price > 100")
    .ToListAsync();

// With parameters (prevents SQL injection)
var minPrice = 100m;
var products = await _context.Products
    .FromSqlRaw("SELECT * FROM Products WHERE Price > {0}", minPrice)
    .ToListAsync();

// Multiple parameters
var products = await _context.Products
    .FromSqlRaw(
        "SELECT * FROM Products WHERE Price BETWEEN {0} AND {1} AND CategoryId = {2}",
        minPrice, maxPrice, categoryId)
    .ToListAsync();
```

> **Important:** `FromSqlRaw` must return **all columns** of the entity. You can't select partial columns.

### Combining with LINQ

```csharp
// Start with SQL, then add LINQ operations
var products = await _context.Products
    .FromSqlRaw("SELECT * FROM Products WHERE Price > {0}", 100)
    .Where(p => p.IsActive)              // Added as additional WHERE
    .OrderBy(p => p.Name)               // Added as ORDER BY
    .Include(p => p.Category)           // Include works!
    .ToListAsync();
```

---

## FromSqlInterpolated — Safer String Interpolation

Uses C# string interpolation but **safely parameterizes** values:

```csharp
var category = "Electronics";
var minPrice = 50m;

// ✅ SAFE: values are parameterized automatically
var products = await _context.Products
    .FromSqlInterpolated(
        $"SELECT * FROM Products WHERE Category = {category} AND Price > {minPrice}")
    .ToListAsync();

// Generated SQL: SELECT * FROM Products WHERE Category = @p0 AND Price > @p1
// @p0 = 'Electronics', @p1 = 50
```

### FromSqlRaw vs FromSqlInterpolated

```csharp
var name = "Laptop";

// ❌ DANGEROUS with FromSqlRaw — SQL injection risk
var bad = _context.Products
    .FromSqlRaw($"SELECT * FROM Products WHERE Name = '{name}'")
    .ToList();

// ✅ SAFE with FromSqlRaw — uses positional parameters
var safe1 = _context.Products
    .FromSqlRaw("SELECT * FROM Products WHERE Name = {0}", name)
    .ToList();

// ✅ SAFE with FromSqlInterpolated — auto-parameterized
var safe2 = _context.Products
    .FromSqlInterpolated($"SELECT * FROM Products WHERE Name = {name}")
    .ToList();
```

---

## Stored Procedures

```csharp
// Call a stored procedure that returns entities
var products = await _context.Products
    .FromSqlRaw("EXEC GetProductsByCategory @CategoryId = {0}", categoryId)
    .ToListAsync();

// With named parameters
var products = await _context.Products
    .FromSqlInterpolated(
        $"EXEC GetProductsByCategory @CategoryId = {categoryId}, @MinPrice = {minPrice}")
    .ToListAsync();
```

---

## ExecuteSqlRaw — Non-Query Commands

For INSERT, UPDATE, DELETE, or DDL commands that don't return entities:

```csharp
// Update
int rowsAffected = await _context.Database.ExecuteSqlRawAsync(
    "UPDATE Products SET Price = Price * 1.10 WHERE CategoryId = {0}", categoryId);

// Delete
await _context.Database.ExecuteSqlRawAsync(
    "DELETE FROM AuditLogs WHERE CreatedAt < {0}", cutoffDate);

// With interpolation (safe)
await _context.Database.ExecuteSqlInterpolatedAsync(
    $"UPDATE Products SET IsActive = 0 WHERE LastSoldDate < {oneYearAgo}");

// Call stored procedure
await _context.Database.ExecuteSqlRawAsync(
    "EXEC CleanupOldRecords @DaysToKeep = {0}", 90);
```

---

## SqlQuery — Ad-Hoc Scalar/Non-Entity Queries (.NET 8+)

Query non-entity types and scalar values:

```csharp
// Return scalar values
var productNames = await _context.Database
    .SqlQuery<string>($"SELECT Name FROM Products WHERE Price > {100}")
    .ToListAsync();

// Return custom types (not entities)
var stats = await _context.Database
    .SqlQuery<CategoryStats>(
        $"SELECT CategoryId, COUNT(*) as ProductCount, AVG(Price) as AveragePrice FROM Products GROUP BY CategoryId")
    .ToListAsync();

public class CategoryStats
{
    public int CategoryId { get; set; }
    public int ProductCount { get; set; }
    public decimal AveragePrice { get; set; }
}
```

---

## Keyless Entity Types (Views & Custom Queries)

For queries that don't map to a table with a primary key:

```csharp
// Define a keyless entity
[Keyless]
public class ProductSummary
{
    public string CategoryName { get; set; } = string.Empty;
    public int ProductCount { get; set; }
    public decimal TotalValue { get; set; }
    public decimal AveragePrice { get; set; }
}

// Register in DbContext
public DbSet<ProductSummary> ProductSummaries { get; set; }

// Configure
modelBuilder.Entity<ProductSummary>().HasNoKey();
modelBuilder.Entity<ProductSummary>().ToView("vw_ProductSummary"); // Map to view

// Query
var summaries = await _context.ProductSummaries
    .FromSqlRaw(@"
        SELECT
            c.Name AS CategoryName,
            COUNT(p.Id) AS ProductCount,
            SUM(p.Price) AS TotalValue,
            AVG(p.Price) AS AveragePrice
        FROM Products p
        JOIN Categories c ON p.CategoryId = c.Id
        WHERE p.IsDeleted = 0
        GROUP BY c.Name")
    .ToListAsync();
```

---

## ExecuteUpdate & ExecuteDelete (.NET 7+)

Bulk operations without loading entities:

```csharp
// Bulk update — no entity loading, single SQL query
await _context.Products
    .Where(p => p.CategoryId == oldCategoryId)
    .ExecuteUpdateAsync(s => s
        .SetProperty(p => p.CategoryId, newCategoryId)
        .SetProperty(p => p.UpdatedAt, DateTime.UtcNow));
// Generated: UPDATE Products SET CategoryId = @p0, UpdatedAt = @p1 WHERE CategoryId = @p2

// Bulk delete — no entity loading
await _context.Products
    .Where(p => p.IsDeleted && p.DeletedAt < cutoffDate)
    .ExecuteDeleteAsync();
// Generated: DELETE FROM Products WHERE IsDeleted = 1 AND DeletedAt < @p0

// Conditional bulk update
await _context.Products
    .Where(p => p.Price < 10)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.IsActive, false));
```

> **Note:** `ExecuteUpdate/Delete` bypass change tracking and `SaveChanges` overrides (including soft delete interceptors).

---

## SQL Injection Prevention

```csharp
// ❌ NEVER: string concatenation
var dangerous = _context.Products
    .FromSqlRaw($"SELECT * FROM Products WHERE Name = '{userInput}'");

// ✅ ALWAYS: parameterized queries
var safe1 = _context.Products
    .FromSqlRaw("SELECT * FROM Products WHERE Name = {0}", userInput);

var safe2 = _context.Products
    .FromSqlInterpolated($"SELECT * FROM Products WHERE Name = {userInput}");

// ✅ ALWAYS: use SqlParameter for complex cases
var param = new SqlParameter("@name", userInput);
var safe3 = _context.Products
    .FromSqlRaw("SELECT * FROM Products WHERE Name = @name", param);
```

---

## Summary

| Method                      | Returns          | Use Case                        |
|----------------------------|------------------|---------------------------------|
| `FromSqlRaw()`             | Entity set       | Query entities with raw SQL     |
| `FromSqlInterpolated()`    | Entity set       | Same, with safe interpolation   |
| `ExecuteSqlRawAsync()`     | Rows affected    | INSERT/UPDATE/DELETE commands    |
| `ExecuteSqlInterpolatedAsync()` | Rows affected | Same, with safe interpolation  |
| `SqlQuery<T>()`            | Non-entity types | Scalar/custom type queries (.NET 8+) |
| `ExecuteUpdateAsync()`     | Rows affected    | Bulk update without loading (.NET 7+) |
| `ExecuteDeleteAsync()`     | Rows affected    | Bulk delete without loading (.NET 7+) |
| Keyless entities            | Query results   | Views and custom projections    |
