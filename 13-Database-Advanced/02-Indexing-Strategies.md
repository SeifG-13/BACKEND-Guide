# Indexing Strategies

## What Are Indexes?

An index is a **data structure that speeds up data retrieval** — like a book's index that lets you jump to a page instead of reading every page. Without indexes, the database performs a full table scan (reads every row).

```
Without Index (Full Table Scan):
  SELECT * FROM Products WHERE Name = 'Laptop'
  → Scan all 1,000,000 rows → Find match → 500ms

With Index on Name:
  SELECT * FROM Products WHERE Name = 'Laptop'
  → B-Tree lookup → Jump to exact row → 2ms
```

---

## How Indexes Work

```
B-Tree Index (most common):

                    [M]
                   /   \
              [D, H]    [R, V]
             / |  \    / |  \
          [A-C][D-G][H-K][M-Q][R-U][V-Z]
                              ↓
                     Points to actual data rows

Looking up "Laptop":
  M → L < M → go left
  H → L > H → go right
  [H-K] → K < L → next leaf [M-Q]
  Found "Laptop" → return row pointer

3 comparisons vs 1,000,000 row scan
```

---

## Creating Indexes in EF Core

### Using Fluent API

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Single column index
    modelBuilder.Entity<Product>()
        .HasIndex(p => p.Name);

    // Unique index
    modelBuilder.Entity<User>()
        .HasIndex(u => u.Email)
        .IsUnique();

    // Composite index (multiple columns)
    modelBuilder.Entity<Product>()
        .HasIndex(p => new { p.CategoryId, p.Price });

    // Named index
    modelBuilder.Entity<Product>()
        .HasIndex(p => p.Sku)
        .IsUnique()
        .HasDatabaseName("IX_Products_Sku");

    // Filtered index (partial index)
    modelBuilder.Entity<Product>()
        .HasIndex(p => p.Name)
        .HasFilter("[IsDeleted] = 0");

    // Include columns (covering index)
    modelBuilder.Entity<Product>()
        .HasIndex(p => p.CategoryId)
        .IncludeProperties(p => new { p.Name, p.Price });
}
```

### Using Data Annotations

```csharp
[Index(nameof(Email), IsUnique = true)]
[Index(nameof(LastName), nameof(FirstName))]
public class User
{
    public int Id { get; set; }
    public string Email { get; set; } = string.Empty;
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
}
```

### Raw SQL Migration

```csharp
protected override void Up(MigrationBuilder migrationBuilder)
{
    // Standard index
    migrationBuilder.CreateIndex(
        name: "IX_Products_Name",
        table: "Products",
        column: "Name");

    // Raw SQL for advanced indexes
    migrationBuilder.Sql(@"
        CREATE NONCLUSTERED INDEX IX_Products_Active_Price
        ON Products (Price DESC)
        INCLUDE (Name, CategoryId)
        WHERE IsDeleted = 0;
    ");
}
```

---

## Types of Indexes

### Clustered Index

```
Every table has ONE clustered index (usually the Primary Key).
Data rows are physically sorted by the clustered index.

Products table (clustered on Id):
  Row 1: Id=1, Name="Apple", Price=1.50
  Row 2: Id=2, Name="Banana", Price=0.75
  Row 3: Id=3, Name="Cherry", Price=3.00

Data IS the index — rows are stored in Id order.
```

### Non-Clustered Index

```
Separate structure that points to data rows.
A table can have MANY non-clustered indexes.

Non-clustered index on Name:
  "Apple"  → points to Row 1
  "Banana" → points to Row 2
  "Cherry" → points to Row 3

Like a book's index — separate from the content,
points you to the right page.
```

### Covering Index (INCLUDE)

```csharp
// Index that includes all columns needed by a query
// → No need to look up the actual row (index-only scan)

modelBuilder.Entity<Product>()
    .HasIndex(p => p.CategoryId)
    .IncludeProperties(p => new { p.Name, p.Price });

// This query is fully covered:
// SELECT Name, Price FROM Products WHERE CategoryId = 5
// → Reads only the index, never touches the table
```

### Filtered Index

```csharp
// Index only on a subset of rows
modelBuilder.Entity<Product>()
    .HasIndex(p => p.Email)
    .IsUnique()
    .HasFilter("[IsDeleted] = 0");

// Smaller index → faster lookups
// Useful for soft-deleted records
```

---

## When to Create Indexes

### Index These Columns

```
✓ Foreign keys (CategoryId, UserId, OrderId)
  → EF Core does NOT auto-create these on SQL Server

✓ Columns frequently used in WHERE clauses
  → WHERE Email = 'john@test.com'
  → WHERE Status = 'Active'

✓ Columns used in ORDER BY
  → ORDER BY CreatedAt DESC

✓ Columns used in JOIN conditions
  → JOIN ON Products.CategoryId = Categories.Id

✓ Columns used in GROUP BY
  → GROUP BY CategoryId

✓ Unique constraints
  → Email, SKU, Username
```

### Don't Index These

```
✗ Small tables (< 1000 rows) — full scan is fast enough
✗ Columns with very low cardinality (boolean IsActive — only 2 values)
✗ Columns that change frequently (indexes slow down writes)
✗ Wide columns (long text/description)
✗ Tables with heavy INSERT workload (each index slows writes)
```

---

## Composite Index Column Order

**Column order matters** — put the most selective column first:

```csharp
// Index: (CategoryId, Price)
modelBuilder.Entity<Product>()
    .HasIndex(p => new { p.CategoryId, p.Price });

// ✓ Uses index: WHERE CategoryId = 5
// ✓ Uses index: WHERE CategoryId = 5 AND Price > 100
// ✗ Doesn't use index: WHERE Price > 100 (Price is second column)

// Rule: Index works left-to-right
// (A, B, C) index supports:
//   WHERE A = ...
//   WHERE A = ... AND B = ...
//   WHERE A = ... AND B = ... AND C = ...
//   NOT: WHERE B = ... (skips A)
//   NOT: WHERE C = ... (skips A and B)
```

---

## Index Impact on Performance

```
READ Performance (SELECT):
  Without index: O(n) — scan every row
  With index:    O(log n) — binary search

  1,000 rows:    ~10 lookups vs 1,000 scans
  1,000,000 rows: ~20 lookups vs 1,000,000 scans

WRITE Performance (INSERT/UPDATE/DELETE):
  Each index adds overhead to writes:
  - INSERT: must update all indexes
  - UPDATE: must update affected indexes
  - DELETE: must update all indexes

  5 indexes on a table:
  - INSERT goes from 1 write to 6 writes
  - Still usually worth it if reads >> writes
```

---

## Checking Index Usage

```sql
-- SQL Server: check if your query uses an index
SET STATISTICS IO ON;
SELECT * FROM Products WHERE CategoryId = 5;
-- Look for "Index Seek" (good) vs "Table Scan" (bad)

-- View existing indexes
SELECT
    i.name AS IndexName,
    c.name AS ColumnName,
    i.type_desc AS IndexType
FROM sys.indexes i
JOIN sys.index_columns ic ON i.object_id = ic.object_id AND i.index_id = ic.index_id
JOIN sys.columns c ON ic.object_id = c.object_id AND ic.column_id = c.column_id
WHERE i.object_id = OBJECT_ID('Products')
ORDER BY i.index_id, ic.key_ordinal;

-- Find missing indexes (SQL Server)
SELECT
    migs.avg_user_impact,
    mid.statement,
    mid.equality_columns,
    mid.inequality_columns,
    mid.included_columns
FROM sys.dm_db_missing_index_group_stats migs
JOIN sys.dm_db_missing_index_groups mig ON migs.group_handle = mig.index_group_handle
JOIN sys.dm_db_missing_index_details mid ON mig.index_handle = mid.index_handle
ORDER BY migs.avg_user_impact DESC;
```

---

## Common Index Patterns for APIs

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // User lookups
    modelBuilder.Entity<User>(entity =>
    {
        entity.HasIndex(u => u.Email).IsUnique();
        entity.HasIndex(u => u.Username).IsUnique();
    });

    // Product queries
    modelBuilder.Entity<Product>(entity =>
    {
        entity.HasIndex(p => p.CategoryId);                    // Filter by category
        entity.HasIndex(p => p.Sku).IsUnique();                // Unique SKU
        entity.HasIndex(p => new { p.CategoryId, p.Price });   // Category + price range
        entity.HasIndex(p => p.Name)                           // Search by name
            .HasFilter("[IsDeleted] = 0");                     // Only active products
        entity.HasIndex(p => p.CreatedAt);                     // Sort by date
    });

    // Order queries
    modelBuilder.Entity<Order>(entity =>
    {
        entity.HasIndex(o => o.CustomerId);                    // Orders by customer
        entity.HasIndex(o => o.Status);                        // Filter by status
        entity.HasIndex(o => new { o.CustomerId, o.CreatedAt }); // Customer's recent orders
    });
}
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Index                      | Data structure that speeds up data retrieval      |
| Clustered index            | Physical row order (usually PK) — 1 per table    |
| Non-clustered index        | Separate lookup structure — many per table        |
| Covering index (INCLUDE)   | Includes all query columns — no table lookup      |
| Filtered index             | Index on subset of rows (WHERE clause)            |
| Composite index            | Multiple columns — order matters (left-to-right)  |
| `.HasIndex()`              | EF Core fluent API for creating indexes           |
| Index foreign keys         | EF Core doesn't auto-index FKs on SQL Server     |
| Write overhead             | Each index slows INSERT/UPDATE/DELETE             |
| Check execution plan       | Verify Index Seek vs Table Scan                   |
