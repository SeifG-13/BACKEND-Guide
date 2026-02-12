# Tracking vs No-Tracking Queries

## What Is Change Tracking?

By default, EF Core **tracks** every entity it loads from the database. It keeps a snapshot of the original values so it can detect changes when you call `SaveChangesAsync()`.

```csharp
// Tracked: EF watches this entity for changes
var product = await _context.Products.FindAsync(1);
product.Price = 19.99m;                          // EF detects this change
await _context.SaveChangesAsync();               // UPDATE query generated

// Behind the scenes:
// EF stores: Original { Price: 29.99 }
// You change: Current { Price: 19.99 }
// SaveChanges compares: "Price changed from 29.99 to 19.99" → generates UPDATE
```

---

## Tracking vs No-Tracking

| Feature              | Tracking (default)               | No-Tracking                        |
|---------------------|----------------------------------|------------------------------------|
| Change detection     | Yes                              | No                                 |
| SaveChanges works    | Yes                              | No (must attach manually)          |
| Memory usage         | Higher (stores snapshots)        | Lower                              |
| Query performance    | Slower (overhead)                | Faster                             |
| Identity resolution  | Yes (same entity = same object)  | No (may create duplicates)         |
| Best for             | Write operations (CRUD)          | Read-only operations               |

---

## No-Tracking Queries

### Per Query

```csharp
// Read-only: no need to track
var products = await _context.Products
    .AsNoTracking()
    .Where(p => p.IsActive)
    .ToListAsync();

// These products are NOT tracked
// products[0].Price = 0;
// await _context.SaveChangesAsync();  ← Does nothing! Entity isn't tracked
```

### Default for DbContext

```csharp
// Set no-tracking as the default behavior
builder.Services.AddDbContext<AppDbContext>(options =>
{
    options.UseSqlServer(connectionString);
    options.UseQueryTrackingBehavior(QueryTrackingBehavior.NoTracking);
});

// Now all queries are no-tracking by default
var products = await _context.Products.ToListAsync(); // No tracking

// Opt-in to tracking when you need it
var product = await _context.Products
    .AsTracking()                    // Explicitly enable tracking
    .FirstOrDefaultAsync(p => p.Id == 1);
product.Price = 19.99m;
await _context.SaveChangesAsync();  // Works because tracking is enabled
```

---

## No-Tracking with Identity Resolution

Prevents duplicate entity instances in no-tracking results:

```csharp
// Without identity resolution: same Category may appear as different objects
var products = await _context.Products
    .AsNoTracking()
    .Include(p => p.Category)
    .ToListAsync();
// products[0].Category and products[1].Category might be different objects
// even if they reference the same category

// With identity resolution: same entity = same object instance
var products = await _context.Products
    .AsNoTrackingWithIdentityResolution()
    .Include(p => p.Category)
    .ToListAsync();
// products[0].Category and products[1].Category are the SAME object
// if they have the same Id
```

---

## When to Use What

### Use Tracking (default) When:
- **Creating** new entities
- **Updating** existing entities
- **Deleting** entities
- Any write operation

```csharp
// CREATE: tracked automatically
var product = new Product { Name = "Laptop", Price = 999.99m };
_context.Products.Add(product);     // Tracked as "Added"
await _context.SaveChangesAsync();  // INSERT

// UPDATE: load with tracking, modify, save
var product = await _context.Products.FindAsync(1);  // Tracked
product.Price = 899.99m;
await _context.SaveChangesAsync();  // UPDATE

// DELETE: load with tracking, remove
var product = await _context.Products.FindAsync(1);  // Tracked
_context.Products.Remove(product);  // Tracked as "Deleted"
await _context.SaveChangesAsync();  // DELETE
```

### Use No-Tracking When:
- **Reading data** for display (API responses, reports)
- **Projecting** to DTOs (tracking is ignored anyway)
- **Bulk reads** where performance matters
- Any read-only operation

```csharp
// API endpoint: read-only, no need to track
public async Task<List<ProductDto>> GetAllProductsAsync()
{
    return await _context.Products
        .AsNoTracking()
        .Select(p => new ProductDto
        {
            Id = p.Id,
            Name = p.Name,
            Price = p.Price
        })
        .ToListAsync();
}

// Report: read-only aggregate
public async Task<SalesReport> GetSalesReportAsync()
{
    return await _context.Orders
        .AsNoTracking()
        .GroupBy(o => o.Status)
        .Select(g => new
        {
            Status = g.Key,
            Count = g.Count(),
            Total = g.Sum(o => o.Total)
        })
        .ToListAsync();
}
```

> **Note:** When using `.Select()` to project to DTOs, tracking is already ignored. Adding `.AsNoTracking()` before `.Select()` is technically redundant but makes intent clear.

---

## Performance Comparison

```csharp
// Scenario: Load 10,000 products

// Tracking: ~150ms, higher memory
var products = await _context.Products.ToListAsync();

// No-Tracking: ~80ms, lower memory
var products = await _context.Products.AsNoTracking().ToListAsync();

// Projection (best): ~50ms, minimal memory
var products = await _context.Products
    .Select(p => new { p.Id, p.Name, p.Price })
    .ToListAsync();
```

---

## Updating Without Tracking

Sometimes you need to update an entity but don't want to load it first:

```csharp
// Method 1: Attach and mark as modified
public async Task UpdatePriceAsync(int id, decimal newPrice)
{
    var product = new Product { Id = id, Price = newPrice };
    _context.Attach(product);
    _context.Entry(product).Property(p => p.Price).IsModified = true;
    await _context.SaveChangesAsync();
    // Generates: UPDATE Products SET Price = @newPrice WHERE Id = @id
}

// Method 2: ExecuteUpdate (.NET 7+) — no entity loading at all
public async Task UpdatePriceAsync(int id, decimal newPrice)
{
    await _context.Products
        .Where(p => p.Id == id)
        .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, newPrice));
}

// Method 3: Bulk update
public async Task DeactivateOldProductsAsync()
{
    await _context.Products
        .Where(p => p.CreatedAt < DateTime.UtcNow.AddYears(-1))
        .ExecuteUpdateAsync(s => s
            .SetProperty(p => p.IsActive, false)
            .SetProperty(p => p.UpdatedAt, DateTime.UtcNow));
}
```

---

## Summary

| Query Type                         | Tracking? | Use When                        |
|-----------------------------------|-----------|---------------------------------|
| `_context.Products.ToList()`       | Yes       | Need to modify and save        |
| `.AsNoTracking().ToList()`         | No        | Read-only display              |
| `.AsNoTrackingWithIdentityResolution()` | No (with dedup) | Read with includes   |
| `.Select(p => new Dto{...})`       | No*       | Best performance for reads     |
| `.FindAsync(id)`                   | Yes       | Load single entity for editing |
| `.ExecuteUpdateAsync()`            | N/A       | Bulk updates without loading   |

\* Projection queries don't track regardless of setting.
