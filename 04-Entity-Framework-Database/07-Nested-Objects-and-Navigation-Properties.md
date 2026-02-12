# Nested Objects & Navigation Properties

## What Are Navigation Properties?

Navigation properties let you **traverse relationships** between entities in code. Instead of manually joining tables with SQL, you access related data through object properties.

```csharp
// Without navigation properties (manual join via FK)
var order = await _context.Orders.FindAsync(orderId);
var user = await _context.Users.FindAsync(order.UserId);  // Manual lookup

// With navigation properties (natural object traversal)
var order = await _context.Orders
    .Include(o => o.User)
    .FirstAsync(o => o.Id == orderId);
var userName = order.User.Name;  // Direct access
```

---

## Loading Related Data

### Eager Loading (Include) — Load Upfront

Load related data in the **same query**:

```csharp
// Load order with its user
var order = await _context.Orders
    .Include(o => o.User)
    .FirstOrDefaultAsync(o => o.Id == orderId);

// Load order with items
var order = await _context.Orders
    .Include(o => o.Items)
    .FirstOrDefaultAsync(o => o.Id == orderId);

// Multiple includes
var order = await _context.Orders
    .Include(o => o.User)
    .Include(o => o.Items)
    .FirstOrDefaultAsync(o => o.Id == orderId);

// Nested includes (ThenInclude)
var order = await _context.Orders
    .Include(o => o.User)
        .ThenInclude(u => u.Profile)           // User's profile
    .Include(o => o.Items)
        .ThenInclude(i => i.Product)           // Each item's product
            .ThenInclude(p => p.Category)      // Each product's category
    .FirstOrDefaultAsync(o => o.Id == orderId);
```

### Filtered Includes (.NET 5+)

```csharp
// Only include active items over $10
var order = await _context.Orders
    .Include(o => o.Items.Where(i => i.Price > 10 && !i.IsDeleted))
    .FirstOrDefaultAsync(o => o.Id == orderId);

// Include only the first 5 reviews
var product = await _context.Products
    .Include(p => p.Reviews
        .OrderByDescending(r => r.CreatedAt)
        .Take(5))
    .FirstOrDefaultAsync(p => p.Id == productId);
```

---

### Explicit Loading — Load On Demand

Load related data **after** the entity is already loaded:

```csharp
var order = await _context.Orders.FindAsync(orderId);

// Explicitly load the collection
await _context.Entry(order)
    .Collection(o => o.Items)
    .LoadAsync();

// Explicitly load a reference
await _context.Entry(order)
    .Reference(o => o.User)
    .LoadAsync();

// With filter
await _context.Entry(order)
    .Collection(o => o.Items)
    .Query()
    .Where(i => i.Price > 10)
    .LoadAsync();
```

---

### Lazy Loading — Auto-Load When Accessed

Related data loads **automatically** when you access the navigation property. Requires setup:

```bash
dotnet add package Microsoft.EntityFrameworkCore.Proxies
```

```csharp
// Enable lazy loading
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString)
           .UseLazyLoadingProxies());

// Properties must be virtual
public class Order
{
    public int Id { get; set; }
    public virtual User User { get; set; } = null!;          // virtual!
    public virtual ICollection<OrderItem> Items { get; set; } // virtual!
}
```

> **Warning:** Lazy loading can cause the **N+1 query problem** — one query for the parent, then N additional queries for each child. Use eager loading (`Include`) for most scenarios.

---

## Projection (The Best Approach)

Instead of loading entire entities, **select only the fields you need**:

```csharp
// ❌ Loads entire entity graph
var orders = await _context.Orders
    .Include(o => o.User)
    .Include(o => o.Items)
        .ThenInclude(i => i.Product)
    .ToListAsync();

// ✅ Projection: only loads what you need (more efficient)
var orders = await _context.Orders
    .Select(o => new OrderDto
    {
        Id = o.Id,
        Total = o.Total,
        Status = o.Status.ToString(),
        CustomerName = o.User.Name,          // No Include needed!
        ItemCount = o.Items.Count,
        Items = o.Items.Select(i => new OrderItemDto
        {
            ProductName = i.Product.Name,    // No Include needed!
            Quantity = i.Quantity,
            Price = i.Price
        }).ToList()
    })
    .ToListAsync();
```

With projection, EF Core generates an optimized SQL query that only fetches the columns you selected. **No Include needed** — EF handles the joins automatically.

---

## Owned Types (Nested Value Objects)

For objects that don't have their own identity (address, money, etc.), use owned types. They're stored in the **same table** as the parent.

```csharp
public record Address(string Street, string City, string State, string ZipCode);

public class User
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public Address? HomeAddress { get; set; }
    public Address? WorkAddress { get; set; }
}

// Configuration
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.OwnsOne(u => u.HomeAddress, a =>
        {
            a.Property(x => x.Street).HasColumnName("HomeStreet").HasMaxLength(200);
            a.Property(x => x.City).HasColumnName("HomeCity").HasMaxLength(100);
            a.Property(x => x.State).HasColumnName("HomeState").HasMaxLength(50);
            a.Property(x => x.ZipCode).HasColumnName("HomeZip").HasMaxLength(20);
        });

        builder.OwnsOne(u => u.WorkAddress, a =>
        {
            a.Property(x => x.Street).HasColumnName("WorkStreet").HasMaxLength(200);
            a.Property(x => x.City).HasColumnName("WorkCity").HasMaxLength(100);
            a.Property(x => x.State).HasColumnName("WorkState").HasMaxLength(50);
            a.Property(x => x.ZipCode).HasColumnName("WorkZip").HasMaxLength(20);
        });
    }
}
```

Resulting table:
```
Users
├── Id
├── Name
├── HomeStreet, HomeCity, HomeState, HomeZip    ← Owned type columns
└── WorkStreet, WorkCity, WorkState, WorkZip    ← Owned type columns
```

---

## Owned Types in Separate Table

```csharp
builder.OwnsOne(u => u.HomeAddress, a =>
{
    a.ToTable("UserAddresses");  // Store in separate table
});
```

---

## Collection of Owned Types

```csharp
public class Order
{
    public int Id { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
}

public record OrderLine(string ProductName, int Quantity, decimal UnitPrice);

// Configuration
builder.OwnsMany(o => o.Lines, line =>
{
    line.ToTable("OrderLines");
    line.Property(l => l.ProductName).HasMaxLength(200);
    line.Property(l => l.UnitPrice).HasPrecision(18, 2);
});
```

---

## Avoiding Common Pitfalls

### N+1 Query Problem

```csharp
// ❌ N+1: 1 query for orders + N queries for users
var orders = await _context.Orders.ToListAsync();
foreach (var order in orders)
{
    Console.WriteLine(order.User.Name);  // Each access = new SQL query
}

// ✅ Fixed with Include: 1 query total
var orders = await _context.Orders
    .Include(o => o.User)
    .ToListAsync();

// ✅ Even better with projection: 1 optimized query
var orders = await _context.Orders
    .Select(o => new { o.Id, UserName = o.User.Name })
    .ToListAsync();
```

### Circular References in JSON

```csharp
// ❌ User → Orders → User → Orders → ... (infinite loop)
var user = await _context.Users.Include(u => u.Orders).FirstAsync();
return Ok(user);  // JSON serializer crashes

// ✅ Fix 1: Use DTOs/Projection (recommended)
var user = await _context.Users
    .Select(u => new UserDto
    {
        Name = u.Name,
        OrderCount = u.Orders.Count
    })
    .FirstAsync();

// ✅ Fix 2: Configure JSON to ignore cycles
builder.Services.AddControllers()
    .AddJsonOptions(o => o.JsonSerializerOptions.ReferenceHandler = ReferenceHandler.IgnoreCycles);
```

---

## Summary

| Loading Strategy   | When It Loads         | Use Case                            |
|-------------------|----------------------|-------------------------------------|
| Eager (`Include`)  | Same query upfront   | Know what you need at query time    |
| Explicit           | On demand after load | Conditional loading                 |
| Lazy               | Auto on access       | Avoid (N+1 problem)                |
| **Projection**     | Only needed fields   | **Best performance (recommended)**  |

| Concept             | Description                                      |
|--------------------|--------------------------------------------------|
| Navigation property | Property pointing to related entity              |
| `Include()`         | Eagerly load related data                        |
| `ThenInclude()`     | Load nested relationships                        |
| Filtered Include    | `.Include(x => x.Items.Where(...))`              |
| Owned types         | Value objects stored in parent's table            |
| Projection          | `Select()` only the fields you need              |
