# Query Optimization

## Why Optimize Queries?

A slow query can take seconds or even minutes, while the same result can often be retrieved in milliseconds with proper optimization. In an API, slow queries mean slow responses, timeouts, and poor user experience.

```
Unoptimized:
  GET /api/products → 2,500ms (full table scan, N+1 queries, loading unnecessary data)

Optimized:
  GET /api/products → 15ms (indexed lookup, single query, projection)
```

---

## The Biggest Performance Killers

| Problem               | Impact                          | Fix                            |
|----------------------|---------------------------------|--------------------------------|
| N+1 queries           | 100s of queries per request    | Use Include or projection      |
| No indexes            | Full table scans               | Add indexes on filter columns  |
| Loading all columns   | Fetching unnecessary data      | Use Select/projection          |
| Tracking in reads     | Memory + CPU overhead          | Use AsNoTracking               |
| Loading all rows      | Massive result sets            | Use pagination (Skip/Take)     |
| Client evaluation     | Data processed in memory       | Keep filtering in SQL          |

---

## 1. Use AsNoTracking for Read Queries

EF Core tracks every entity by default. For read-only queries, skip tracking:

```csharp
// BAD — tracking enabled (unnecessary overhead for reads)
var products = await _context.Products.ToListAsync();

// GOOD — no tracking
var products = await _context.Products
    .AsNoTracking()
    .ToListAsync();

// BETTER — set at context level for read-heavy services
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString)
           .UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking));
```

---

## 2. Use Projection (Select Only What You Need)

```csharp
// BAD — loads entire entity with all columns
var products = await _context.Products
    .Include(p => p.Category)
    .ToListAsync();

// GOOD — loads only needed columns
var products = await _context.Products
    .Select(p => new ProductDto
    {
        Id = p.Id,
        Name = p.Name,
        Price = p.Price,
        CategoryName = p.Category.Name  // Auto-joined, no Include needed
    })
    .ToListAsync();

// Generated SQL:
// SELECT p.Id, p.Name, p.Price, c.Name
// FROM Products p
// LEFT JOIN Categories c ON c.Id = p.CategoryId
// (Only 4 columns instead of 20+)
```

---

## 3. Fix N+1 Queries

```csharp
// BAD — N+1 problem: 1 query for orders + N queries for items
var orders = await _context.Orders.ToListAsync();
foreach (var order in orders)
{
    var items = order.OrderItems;  // Lazy load → separate query per order
}

// GOOD — eager loading: 1 query with JOIN
var orders = await _context.Orders
    .Include(o => o.OrderItems)
    .ToListAsync();

// BEST — projection: 1 efficient query
var orders = await _context.Orders
    .Select(o => new OrderDto
    {
        Id = o.Id,
        Total = o.TotalAmount,
        ItemCount = o.OrderItems.Count
    })
    .ToListAsync();
```

---

## 4. Use Pagination

```csharp
// BAD — loads ALL products
var products = await _context.Products.ToListAsync();

// GOOD — paginated
var products = await _context.Products
    .OrderBy(p => p.Id)          // Required for consistent pagination
    .Skip((page - 1) * pageSize)
    .Take(pageSize)
    .AsNoTracking()
    .ToListAsync();

// Get total count efficiently
var totalCount = await _context.Products.CountAsync();
```

---

## 5. Filter in the Database, Not in Memory

```csharp
// BAD — loads ALL products, then filters in memory
var products = await _context.Products.ToListAsync();
var filtered = products.Where(p => p.Price > 100).ToList();

// GOOD — filter in SQL
var filtered = await _context.Products
    .Where(p => p.Price > 100)
    .ToListAsync();

// BAD — client evaluation (ToList before Where)
var result = _context.Products
    .ToList()                    // ← Fetches ALL rows into memory
    .Where(p => p.Name.Contains("phone"));  // ← Filters in C#

// GOOD — server evaluation
var result = await _context.Products
    .Where(p => p.Name.Contains("phone"))   // ← Filters in SQL
    .ToListAsync();
```

---

## 6. Use Split Queries for Complex Includes

```csharp
// Single query (default) — can produce cartesian explosion
var orders = await _context.Orders
    .Include(o => o.OrderItems)
    .Include(o => o.Customer)
    .Include(o => o.ShippingAddress)
    .ToListAsync();
// Generated: 1 huge JOIN query — rows multiply with each Include

// Split query — separate queries, less data duplication
var orders = await _context.Orders
    .Include(o => o.OrderItems)
    .Include(o => o.Customer)
    .Include(o => o.ShippingAddress)
    .AsSplitQuery()              // Sends multiple smaller queries
    .ToListAsync();
// Generated: 4 separate queries, less data transferred

// Set globally
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString, sql =>
        sql.UseQuerySplittingBehavior(QuerySplittingBehavior.SplitQuery)));
```

---

## 7. Use Compiled Queries

For frequently executed queries, compile them once:

```csharp
public class ProductService
{
    // Compiled query — parsed and cached once
    private static readonly Func<AppDbContext, int, Task<Product?>> GetByIdQuery =
        EF.CompileAsyncQuery((AppDbContext context, int id) =>
            context.Products.FirstOrDefault(p => p.Id == id));

    private static readonly Func<AppDbContext, string, IAsyncEnumerable<Product>> SearchQuery =
        EF.CompileAsyncQuery((AppDbContext context, string term) =>
            context.Products.Where(p => p.Name.Contains(term)));

    public async Task<Product?> GetByIdAsync(int id)
        => await GetByIdQuery(_context, id);
}
```

---

## 8. Batch Operations (.NET 7+)

```csharp
// BAD — loads all entities, then deletes one by one
var expired = await _context.RefreshTokens
    .Where(t => t.ExpiresAt < DateTime.UtcNow)
    .ToListAsync();
_context.RefreshTokens.RemoveRange(expired);
await _context.SaveChangesAsync();
// 2 queries: SELECT all + DELETE one by one

// GOOD — bulk delete in single SQL statement
var deleted = await _context.RefreshTokens
    .Where(t => t.ExpiresAt < DateTime.UtcNow)
    .ExecuteDeleteAsync();
// 1 query: DELETE FROM RefreshTokens WHERE ExpiresAt < @now

// GOOD — bulk update
await _context.Products
    .Where(p => p.CategoryId == 5)
    .ExecuteUpdateAsync(p => p
        .SetProperty(x => x.Price, x => x.Price * 0.9m)     // 10% discount
        .SetProperty(x => x.ModifiedAt, DateTime.UtcNow));
// 1 query: UPDATE Products SET Price = Price * 0.9, ModifiedAt = @now WHERE CategoryId = 5
```

---

## 9. Check Generated SQL

Always inspect what EF Core generates:

```csharp
// Option 1: Logging
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString)
           .LogTo(Console.WriteLine, LogLevel.Information)
           .EnableSensitiveDataLogging());  // Shows parameter values

// Option 2: ToQueryString (debug)
var query = _context.Products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .Take(10);

Console.WriteLine(query.ToQueryString());
// Prints the actual SQL that will be sent to the database
```

---

## 10. Avoid Common Pitfalls

```csharp
// BAD — Count then ToList (2 queries)
var count = await _context.Products.CountAsync();
var products = await _context.Products.Take(10).ToListAsync();

// GOOD — single query with count
var query = _context.Products.AsNoTracking();
var count = await query.CountAsync();
var products = await query.Take(10).ToListAsync();

// BAD — unnecessary OrderBy
var exists = await _context.Products
    .OrderBy(p => p.Name)     // ← Sorts everything just to check existence
    .AnyAsync(p => p.Sku == sku);

// GOOD — AnyAsync doesn't need sorting
var exists = await _context.Products.AnyAsync(p => p.Sku == sku);

// BAD — FirstOrDefault on unsorted data
var product = await _context.Products.FirstOrDefaultAsync();

// GOOD — use Find for PK lookups (uses cache)
var product = await _context.Products.FindAsync(id);
```

---

## Quick Reference

| Technique                  | When to Use                                    |
|---------------------------|------------------------------------------------|
| `AsNoTracking()`          | All read-only queries                          |
| `Select()` projection     | API responses, list views                      |
| `Include()` / `AsSplitQuery()` | When you need full entities with relations |
| `Skip().Take()`           | Pagination                                     |
| `ExecuteDeleteAsync()`    | Bulk deletes without loading entities           |
| `ExecuteUpdateAsync()`    | Bulk updates without loading entities           |
| Compiled queries           | Hot-path queries executed thousands of times   |
| `FindAsync()`             | PK lookups (uses first-level cache)            |
| `ToQueryString()`         | Debug — see generated SQL                      |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Projection (Select)        | Fetch only needed columns                        |
| AsNoTracking               | Skip change tracking for reads                   |
| N+1 problem                | Include or project to avoid                      |
| Pagination                 | Skip/Take to limit result sets                   |
| Server-side filtering      | WHERE in SQL, not in C#                          |
| Split queries              | Multiple queries instead of huge JOINs           |
| Bulk operations            | ExecuteDelete/Update without loading entities    |
| Compiled queries           | Pre-compiled for frequently executed queries     |
| Check generated SQL        | ToQueryString / logging to verify efficiency     |
