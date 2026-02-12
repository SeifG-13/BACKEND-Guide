# Entity Framework & Database — Quick Revision Cheat Sheet

## Setup
```csharp
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
```

## DbContext
```csharp
public class AppDbContext : DbContext {
    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();
    protected override void OnModelCreating(ModelBuilder mb) { /* Fluent API */ }
}
```

## Migrations
```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet ef migrations remove                      # Remove last migration
dotnet ef database update PreviousMigration      # Rollback
```

## Entity Configuration (Fluent API)
```csharp
builder.Property(p => p.Name).IsRequired().HasMaxLength(200);
builder.Property(p => p.Price).HasPrecision(18, 2);
builder.HasIndex(p => p.Email).IsUnique();
builder.HasQueryFilter(p => !p.IsDeleted);       // Global filter (soft delete)
```

## Relationships
```csharp
// One-to-Many
builder.HasMany(c => c.Products).WithOne(p => p.Category).HasForeignKey(p => p.CategoryId);

// Many-to-Many
builder.HasMany(s => s.Courses).WithMany(c => c.Students);

// One-to-One
builder.HasOne(u => u.Profile).WithOne(p => p.User).HasForeignKey<Profile>(p => p.UserId);
```

## Delete Behaviors
```csharp
.OnDelete(DeleteBehavior.Cascade)                // Delete children with parent
.OnDelete(DeleteBehavior.Restrict)               // Prevent delete if children exist
.OnDelete(DeleteBehavior.SetNull)                // Set FK to null
.OnDelete(DeleteBehavior.NoAction)               // Do nothing (DB handles it)
```

## CRUD Operations
```csharp
// Create
_db.Products.Add(product); await _db.SaveChangesAsync();

// Read
var product = await _db.Products.FindAsync(id);
var list = await _db.Products.Where(p => p.Price > 10).ToListAsync();

// Update
product.Name = "New"; await _db.SaveChangesAsync();  // Change tracking

// Delete
_db.Products.Remove(product); await _db.SaveChangesAsync();

// Bulk (EF Core 7+)
await _db.Products.Where(p => p.IsOld).ExecuteDeleteAsync();
await _db.Products.Where(p => p.IsOld).ExecuteUpdateAsync(s => s.SetProperty(p => p.IsActive, false));
```

## Tracking
```csharp
var products = await _db.Products.AsNoTracking().ToListAsync();  // Read-only (faster)
var tracked = await _db.Products.ToListAsync();                   // Tracked (can SaveChanges)
```

## Loading Related Data
```csharp
// Eager loading
var orders = await _db.Orders.Include(o => o.Items).ThenInclude(i => i.Product).ToListAsync();

// Explicit loading
await _db.Entry(order).Collection(o => o.Items).LoadAsync();

// Projection (best performance)
var dtos = await _db.Orders.Select(o => new OrderDto { Id = o.Id, Total = o.Total }).ToListAsync();
```

## Soft Delete
```csharp
public bool IsDeleted { get; set; }
// In DbContext: builder.HasQueryFilter(e => !e.IsDeleted);
// Override SaveChanges to set IsDeleted instead of removing
```

## Raw SQL
```csharp
var products = await _db.Products.FromSqlRaw("SELECT * FROM Products WHERE Price > {0}", 100).ToListAsync();
await _db.Database.ExecuteSqlRawAsync("UPDATE Products SET IsActive = 0 WHERE Stock = 0");
```
