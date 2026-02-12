# Lazy Loading vs Eager Loading

## What's the Difference?

When loading related data (navigation properties) in EF Core, you choose **when** the related data gets loaded from the database.

```
Example: Order has many OrderItems

Eager Loading:  Load Order + OrderItems in ONE query (JOIN)
Lazy Loading:   Load Order first, load OrderItems LATER when accessed
Explicit Loading: Load Order first, manually load OrderItems when you decide
```

---

## Eager Loading (Include)

Load related data **upfront** in the same query using `.Include()`:

```csharp
// Single include
var order = await _context.Orders
    .Include(o => o.OrderItems)              // JOIN OrderItems
    .FirstOrDefaultAsync(o => o.Id == id);

// Multiple includes
var order = await _context.Orders
    .Include(o => o.OrderItems)
    .Include(o => o.Customer)
    .Include(o => o.ShippingAddress)
    .FirstOrDefaultAsync(o => o.Id == id);

// Nested includes (ThenInclude)
var order = await _context.Orders
    .Include(o => o.OrderItems)
        .ThenInclude(oi => oi.Product)          // OrderItem → Product
            .ThenInclude(p => p.Category)       // Product → Category
    .Include(o => o.Customer)
        .ThenInclude(c => c.Address)            // Customer → Address
    .FirstOrDefaultAsync(o => o.Id == id);
```

### Generated SQL

```sql
-- Single Include generates a JOIN:
SELECT o.*, oi.*
FROM Orders o
LEFT JOIN OrderItems oi ON oi.OrderId = o.Id
WHERE o.Id = @id

-- Multiple nested Includes generate multiple JOINs:
SELECT o.*, oi.*, p.*, c.*, cat.*
FROM Orders o
LEFT JOIN OrderItems oi ON oi.OrderId = o.Id
LEFT JOIN Products p ON p.Id = oi.ProductId
LEFT JOIN Categories cat ON cat.Id = p.CategoryId
LEFT JOIN Customers c ON c.Id = o.CustomerId
WHERE o.Id = @id
```

### When to Use Eager Loading

```
✓ You KNOW you need the related data
✓ Loading a single entity with its details (order + items)
✓ API response includes related data
✓ Avoiding N+1 query problem

✗ Loading lists where you don't always need related data
✗ Deep nested includes (many JOINs = slow query)
```

---

## Lazy Loading

Load related data **on demand** — only when you access the navigation property:

### Setup

```bash
dotnet add package Microsoft.EntityFrameworkCore.Proxies
```

```csharp
// Program.cs
builder.Services.AddDbContext<AppDbContext>(options =>
    options
        .UseSqlServer(connectionString)
        .UseLazyLoadingProxies());           // Enable lazy loading
```

### Entity Requirements

Navigation properties must be `virtual`:

```csharp
public class Order
{
    public int Id { get; set; }
    public string CustomerEmail { get; set; } = string.Empty;

    public virtual ICollection<OrderItem> OrderItems { get; set; } = [];  // virtual!
    public virtual Customer Customer { get; set; } = null!;               // virtual!
}

public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int ProductId { get; set; }

    public virtual Order Order { get; set; } = null!;
    public virtual Product Product { get; set; } = null!;
}
```

### How It Works

```csharp
var order = await _context.Orders.FindAsync(1);
// SQL: SELECT * FROM Orders WHERE Id = 1
// OrderItems is NOT loaded yet

var items = order.OrderItems;
// NOW EF sends another query:
// SQL: SELECT * FROM OrderItems WHERE OrderId = 1

foreach (var item in items)
{
    var productName = item.Product.Name;
    // ANOTHER query for EACH item:
    // SQL: SELECT * FROM Products WHERE Id = @productId
}
```

---

## The N+1 Problem

Lazy loading's biggest danger — it silently generates many queries:

```csharp
// Looks innocent...
var orders = await _context.Orders.ToListAsync();
// SQL: SELECT * FROM Orders   (1 query)

foreach (var order in orders)
{
    Console.WriteLine(order.Customer.Name);
    // SQL: SELECT * FROM Customers WHERE Id = @id   (N queries!)

    foreach (var item in order.OrderItems)
    // SQL: SELECT * FROM OrderItems WHERE OrderId = @id   (N more queries!)
    {
        Console.WriteLine(item.Product.Name);
        // SQL: SELECT * FROM Products WHERE Id = @id   (N*M queries!!)
    }
}

// 10 orders × 5 items each:
// 1 (orders) + 10 (customers) + 10 (items) + 50 (products) = 71 queries!
// vs. 1 query with eager loading
```

### Fix with Eager Loading

```csharp
var orders = await _context.Orders
    .Include(o => o.Customer)
    .Include(o => o.OrderItems)
        .ThenInclude(oi => oi.Product)
    .ToListAsync();
// 1 query with JOINs — loads everything

foreach (var order in orders)
{
    Console.WriteLine(order.Customer.Name);       // Already loaded
    foreach (var item in order.OrderItems)
    {
        Console.WriteLine(item.Product.Name);     // Already loaded
    }
}
```

---

## Explicit Loading

Load related data **manually** when you decide:

```csharp
var order = await _context.Orders.FindAsync(id);

// Explicitly load related data
await _context.Entry(order)
    .Collection(o => o.OrderItems)
    .LoadAsync();

// Or with a filter
await _context.Entry(order)
    .Collection(o => o.OrderItems)
    .Query()
    .Where(oi => oi.Price > 100)
    .LoadAsync();

// Load a reference (single entity)
await _context.Entry(order)
    .Reference(o => o.Customer)
    .LoadAsync();

// Check if loaded
bool isLoaded = _context.Entry(order)
    .Collection(o => o.OrderItems)
    .IsLoaded;
```

---

## Filtered Includes (.NET 5+)

Load only specific related data with eager loading:

```csharp
// Only include active order items
var order = await _context.Orders
    .Include(o => o.OrderItems.Where(oi => oi.IsActive))
    .FirstOrDefaultAsync(o => o.Id == id);

// Only include top 5 recent orders per customer
var customers = await _context.Customers
    .Include(c => c.Orders
        .Where(o => o.Status != OrderStatus.Cancelled)
        .OrderByDescending(o => o.CreatedAt)
        .Take(5))
    .ToListAsync();
```

---

## Projection (Best Performance)

Instead of loading full entities, select only what you need:

```csharp
// No Include needed — EF generates efficient SQL
var orderDto = await _context.Orders
    .Where(o => o.Id == id)
    .Select(o => new OrderDetailDto
    {
        Id = o.Id,
        CustomerName = o.Customer.Name,         // Auto-joined
        TotalAmount = o.TotalAmount,
        Items = o.OrderItems.Select(oi => new OrderItemDto
        {
            ProductName = oi.Product.Name,      // Auto-joined
            Quantity = oi.Quantity,
            Price = oi.Price
        }).ToList()
    })
    .FirstOrDefaultAsync();

// Generated SQL: efficient SELECT with JOINs, only fetches needed columns
```

---

## Comparison

| Feature              | Eager Loading       | Lazy Loading        | Explicit Loading    | Projection         |
|---------------------|---------------------|---------------------|---------------------|--------------------|
| When loaded          | Upfront (Include)  | On access           | When you call Load  | In the query       |
| Queries              | 1 (with JOINs)    | N+1 (danger!)       | 1 per Load call     | 1 (most efficient) |
| Setup                | None               | UseLazyLoadingProxies | None              | None               |
| Control              | Moderate           | None (automatic)    | Full                | Full               |
| Performance          | Good               | Risky               | Good                | Best               |
| Best for             | Known relations    | Rarely              | Conditional loading | API responses      |

---

## Recommendation

```
Default approach:
  1. Use Projection (Select) for read queries — best performance
  2. Use Eager Loading (Include) when you need full entities
  3. Use Explicit Loading when loading is conditional
  4. Avoid Lazy Loading in APIs — too easy to cause N+1

var dto = await _context.Orders
    .Where(o => o.Id == id)
    .Select(o => new OrderDto { ... })     // ← Preferred
    .FirstOrDefaultAsync();
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Eager loading              | `.Include()` loads related data upfront           |
| Lazy loading               | Loads on property access (needs virtual + proxies)|
| Explicit loading           | `.Entry().Collection().LoadAsync()` on demand     |
| Projection                 | `.Select()` — most efficient, no tracking         |
| N+1 problem                | Lazy loading's silent performance killer          |
| `.ThenInclude()`           | Nested eager loading                              |
| Filtered Include           | `.Include(x => x.Items.Where(...))`               |
| `AsSplitQuery()`           | Split large JOINs into separate queries           |
| Always prefer projection   | Best performance for read-only API responses      |
