# Soft Delete Implementation

## What Is Soft Delete?

Instead of **permanently removing** records from the database (hard delete), soft delete **marks them as deleted** by setting a flag. The data stays in the database but is filtered out of normal queries.

```
Hard Delete: DELETE FROM Products WHERE Id = 5    → Row is GONE forever
Soft Delete: UPDATE Products SET IsDeleted = 1    → Row still exists, just hidden
```

### Why Soft Delete?

- **Data recovery** — accidentally deleted data can be restored
- **Audit trail** — know what was deleted and when
- **Referential integrity** — no broken foreign keys
- **Legal compliance** — some regulations require data retention
- **Analytics** — historical data is preserved

---

## Implementation

### Step 1: Add Soft Delete to Base Entity

```csharp
public abstract class BaseEntity
{
    public int Id { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public DateTime? UpdatedAt { get; set; }
    public bool IsDeleted { get; set; }
    public DateTime? DeletedAt { get; set; }
}
```

### Step 2: Global Query Filter

Automatically exclude soft-deleted records from **all queries**:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Apply to each entity individually
    modelBuilder.Entity<Product>().HasQueryFilter(p => !p.IsDeleted);
    modelBuilder.Entity<User>().HasQueryFilter(u => !u.IsDeleted);
    modelBuilder.Entity<Order>().HasQueryFilter(o => !o.IsDeleted);

    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

### Apply Automatically to All Entities

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);

    // Auto-apply query filter to all entities inheriting BaseEntity
    foreach (var entityType in modelBuilder.Model.GetEntityTypes())
    {
        if (typeof(BaseEntity).IsAssignableFrom(entityType.ClrType))
        {
            var parameter = Expression.Parameter(entityType.ClrType, "e");
            var property = Expression.Property(parameter, nameof(BaseEntity.IsDeleted));
            var condition = Expression.Equal(property, Expression.Constant(false));
            var lambda = Expression.Lambda(condition, parameter);

            modelBuilder.Entity(entityType.ClrType).HasQueryFilter(lambda);
        }
    }
}
```

### Step 3: Override SaveChanges to Intercept Deletes

```csharp
public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
{
    foreach (var entry in ChangeTracker.Entries<BaseEntity>())
    {
        switch (entry.State)
        {
            case EntityState.Added:
                entry.Entity.CreatedAt = DateTime.UtcNow;
                entry.Entity.IsDeleted = false;
                break;

            case EntityState.Modified:
                entry.Entity.UpdatedAt = DateTime.UtcNow;
                break;

            case EntityState.Deleted:
                // Convert hard delete → soft delete
                entry.State = EntityState.Modified;
                entry.Entity.IsDeleted = true;
                entry.Entity.DeletedAt = DateTime.UtcNow;
                break;
        }
    }

    return await base.SaveChangesAsync(cancellationToken);
}
```

Now when you call `Remove()`, the entity is soft-deleted instead:

```csharp
// This now performs a SOFT delete (UPDATE, not DELETE)
var product = await _context.Products.FindAsync(id);
_context.Products.Remove(product);
await _context.SaveChangesAsync();

// SQL generated: UPDATE Products SET IsDeleted = 1, DeletedAt = '...' WHERE Id = @id
// NOT: DELETE FROM Products WHERE Id = @id
```

---

## Querying Soft-Deleted Data

### Normal Queries (Auto-Filtered)

```csharp
// Only returns non-deleted products (query filter is automatic)
var products = await _context.Products.ToListAsync();

// This also respects the filter
var product = await _context.Products.FindAsync(id);
// Returns null if the product is soft-deleted
```

### Include Soft-Deleted Records

```csharp
// IgnoreQueryFilters() bypasses all global filters
var allProducts = await _context.Products
    .IgnoreQueryFilters()
    .ToListAsync();

// Only soft-deleted records
var deletedProducts = await _context.Products
    .IgnoreQueryFilters()
    .Where(p => p.IsDeleted)
    .ToListAsync();
```

### Restore Soft-Deleted Record

```csharp
public async Task RestoreAsync(int id)
{
    var product = await _context.Products
        .IgnoreQueryFilters()
        .FirstOrDefaultAsync(p => p.Id == id && p.IsDeleted);

    if (product is not null)
    {
        product.IsDeleted = false;
        product.DeletedAt = null;
        product.UpdatedAt = DateTime.UtcNow;
        await _context.SaveChangesAsync();
    }
}
```

### Hard Delete (Permanent)

```csharp
public async Task PermanentDeleteAsync(int id)
{
    var product = await _context.Products
        .IgnoreQueryFilters()
        .FirstOrDefaultAsync(p => p.Id == id);

    if (product is not null)
    {
        // Bypass the SaveChanges override by setting state directly
        _context.Entry(product).State = EntityState.Detached;

        _context.Database.ExecuteSqlRaw(
            "DELETE FROM Products WHERE Id = {0}", id);
    }
}
```

---

## Service Layer Pattern

```csharp
public class ProductService : IProductService
{
    private readonly AppDbContext _context;

    public ProductService(AppDbContext context) => _context = context;

    public async Task<List<ProductDto>> GetAllAsync()
    {
        // Auto-filtered: only non-deleted
        return await _context.Products
            .Select(p => new ProductDto { Id = p.Id, Name = p.Name, Price = p.Price })
            .ToListAsync();
    }

    public async Task<bool> SoftDeleteAsync(int id)
    {
        var product = await _context.Products.FindAsync(id);
        if (product is null) return false;

        _context.Products.Remove(product);  // Intercepted → soft delete
        await _context.SaveChangesAsync();
        return true;
    }

    public async Task<bool> RestoreAsync(int id)
    {
        var product = await _context.Products
            .IgnoreQueryFilters()
            .FirstOrDefaultAsync(p => p.Id == id && p.IsDeleted);

        if (product is null) return false;

        product.IsDeleted = false;
        product.DeletedAt = null;
        await _context.SaveChangesAsync();
        return true;
    }

    // Admin: view deleted records
    public async Task<List<ProductDto>> GetDeletedAsync()
    {
        return await _context.Products
            .IgnoreQueryFilters()
            .Where(p => p.IsDeleted)
            .Select(p => new ProductDto { Id = p.Id, Name = p.Name, Price = p.Price })
            .ToListAsync();
    }
}
```

---

## Index for Performance

Add a filtered index to optimize queries on non-deleted records:

```csharp
builder.HasIndex(p => p.IsDeleted)
    .HasFilter("[IsDeleted] = 0")
    .HasDatabaseName("IX_Products_NotDeleted");

// Composite filtered index
builder.HasIndex(p => new { p.CategoryId, p.Name })
    .HasFilter("[IsDeleted] = 0");
```

---

## Summary

| Component              | Implementation                                      |
|-----------------------|-----------------------------------------------------|
| Entity flag            | `bool IsDeleted` + `DateTime? DeletedAt`            |
| Global query filter    | `HasQueryFilter(e => !e.IsDeleted)`                 |
| Auto soft-delete       | Override `SaveChangesAsync`, intercept `Deleted` state |
| Normal queries         | Auto-filtered (only non-deleted)                    |
| View deleted           | `IgnoreQueryFilters()`                              |
| Restore                | Set `IsDeleted = false`, save                       |
| Hard delete            | `ExecuteSqlRaw` or bypass SaveChanges               |
| Performance            | Filtered index on `IsDeleted = 0`                   |
