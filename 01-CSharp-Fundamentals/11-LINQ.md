# LINQ (Language Integrated Query)

## What Is LINQ?

LINQ (Language Integrated Query) lets you query and transform data using a **consistent syntax** regardless of the data source — collections, databases, XML, JSON, etc.

```csharp
// Without LINQ
var expensiveProducts = new List<Product>();
foreach (var product in products)
{
    if (product.Price > 100)
    {
        expensiveProducts.Add(product);
    }
}
expensiveProducts.Sort((a, b) => a.Name.CompareTo(b.Name));

// With LINQ - concise and declarative
var expensiveProducts = products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .ToList();
```

---

## Two Syntaxes: Method vs Query

### Method Syntax (Fluent) — Most Common

```csharp
var results = products
    .Where(p => p.Price > 50)
    .OrderBy(p => p.Name)
    .Select(p => new { p.Name, p.Price })
    .ToList();
```

### Query Syntax (SQL-like)

```csharp
var results = (from p in products
               where p.Price > 50
               orderby p.Name
               select new { p.Name, p.Price })
              .ToList();
```

Both compile to the same code. Method syntax is more common in C# codebases.

---

## Filtering

### Where

```csharp
var activeUsers = users.Where(u => u.IsActive);
var adults = users.Where(u => u.Age >= 18);
var admins = users.Where(u => u.Role == "Admin" && u.IsActive);

// With index
var firstFive = items.Where((item, index) => index < 5);
```

### OfType — Filter by Type

```csharp
object[] mixed = { 1, "hello", 2, "world", 3.14, true };
var strings = mixed.OfType<string>(); // ["hello", "world"]
var ints = mixed.OfType<int>();       // [1, 2]
```

---

## Projection (Transforming)

### Select

```csharp
// Transform to a different shape
var names = users.Select(u => u.Name);
var dtos = users.Select(u => new UserDto
{
    Id = u.Id,
    FullName = $"{u.FirstName} {u.LastName}",
    Email = u.Email
});

// Anonymous types
var summaries = orders.Select(o => new
{
    o.Id,
    o.Total,
    ItemCount = o.Items.Count
});

// With index
var indexed = items.Select((item, index) => new { Index = index, Item = item });
```

### SelectMany — Flatten Nested Collections

```csharp
// Each order has multiple items - flatten to all items
var allItems = orders.SelectMany(o => o.Items);

// Flatten and include parent info
var itemDetails = orders.SelectMany(
    o => o.Items,
    (order, item) => new
    {
        OrderId = order.Id,
        ItemName = item.Name,
        item.Price
    });

// Flatten nested lists
List<List<int>> nested = new() { new() {1,2}, new() {3,4}, new() {5,6} };
var flat = nested.SelectMany(x => x); // [1, 2, 3, 4, 5, 6]
```

---

## Ordering

```csharp
// Ascending
var sorted = products.OrderBy(p => p.Name);

// Descending
var sortedDesc = products.OrderByDescending(p => p.Price);

// Multiple sort keys
var sorted = products
    .OrderBy(p => p.Category)
    .ThenByDescending(p => p.Price)
    .ThenBy(p => p.Name);

// Reverse
var reversed = items.Reverse();
```

---

## Aggregation

```csharp
// Count
int total = products.Count();
int expensive = products.Count(p => p.Price > 100);

// Sum
decimal totalRevenue = orders.Sum(o => o.Total);
int totalItems = orders.Sum(o => o.Items.Count);

// Average
double avgPrice = products.Average(p => (double)p.Price);
double avgAge = users.Average(u => u.Age);

// Min / Max
decimal cheapest = products.Min(p => p.Price);
decimal mostExpensive = products.Max(p => p.Price);
var oldestUser = users.MaxBy(u => u.Age);
var cheapestProduct = products.MinBy(p => p.Price);

// Aggregate (custom accumulation)
string csv = names.Aggregate((current, next) => $"{current},{next}");
decimal runningTotal = prices.Aggregate(0m, (total, price) => total + price);
```

---

## Element Operators

```csharp
// First / Last
var first = users.First();
var firstAdmin = users.First(u => u.Role == "Admin");
var last = users.Last();

// FirstOrDefault - returns null/default instead of throwing
var user = users.FirstOrDefault(u => u.Id == 42);

// Single - expects exactly one match (throws if 0 or 2+)
var admin = users.Single(u => u.Id == adminId);
var adminOrNull = users.SingleOrDefault(u => u.Id == adminId);

// ElementAt
var third = users.ElementAt(2);
var thirdOrNull = users.ElementAtOrDefault(2);
```

---

## Grouping

```csharp
// Group by a key
var byCategory = products.GroupBy(p => p.Category);
foreach (var group in byCategory)
{
    Console.WriteLine($"Category: {group.Key} ({group.Count()} items)");
    foreach (var product in group)
        Console.WriteLine($"  - {product.Name}: {product.Price}");
}

// Group with projection
var categorySummary = products
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        Count = g.Count(),
        AveragePrice = g.Average(p => (double)p.Price),
        TotalValue = g.Sum(p => p.Price)
    });

// Group by multiple keys
var grouped = orders.GroupBy(o => new { o.Status, o.Year });
```

---

## Joining

### Join (Inner Join)

```csharp
var orderDetails = orders.Join(
    customers,
    order => order.CustomerId,      // outer key
    customer => customer.Id,        // inner key
    (order, customer) => new        // result
    {
        OrderId = order.Id,
        CustomerName = customer.Name,
        order.Total
    });
```

### GroupJoin (Left Join)

```csharp
var customerOrders = customers.GroupJoin(
    orders,
    customer => customer.Id,
    order => order.CustomerId,
    (customer, customerOrders) => new
    {
        customer.Name,
        OrderCount = customerOrders.Count(),
        TotalSpent = customerOrders.Sum(o => o.Total)
    });
```

---

## Set Operations

```csharp
var list1 = new[] { 1, 2, 3, 4, 5 };
var list2 = new[] { 3, 4, 5, 6, 7 };

var distinct = list1.Distinct();           // Remove duplicates: [1, 2, 3, 4, 5]
var union = list1.Union(list2);            // Combined unique: [1, 2, 3, 4, 5, 6, 7]
var intersect = list1.Intersect(list2);    // Common: [3, 4, 5]
var except = list1.Except(list2);          // In list1 but not list2: [1, 2]

// DistinctBy (C# 10+ / .NET 6+)
var uniqueByCategory = products.DistinctBy(p => p.Category);
var uniqueByName = users.DistinctBy(u => u.Name);

// ExceptBy, IntersectBy, UnionBy
var newProducts = allProducts.ExceptBy(existingIds, p => p.Id);
```

---

## Quantifiers (Boolean Checks)

```csharp
// Any - at least one matches
bool hasAdmins = users.Any(u => u.Role == "Admin");
bool hasItems = cart.Items.Any();

// All - every element matches
bool allActive = users.All(u => u.IsActive);
bool allPositive = numbers.All(n => n > 0);

// Contains
bool hasAhmed = names.Contains("Ahmed");
```

---

## Partitioning

```csharp
// Take / Skip
var firstTen = products.Take(10);
var afterTen = products.Skip(10);
var pageTwo = products.Skip(10).Take(10);

// TakeWhile / SkipWhile
var topScores = scores.OrderByDescending(s => s).TakeWhile(s => s >= 90);
var afterHeader = lines.SkipWhile(l => l.StartsWith("#"));

// Chunk (.NET 6+)
var batches = items.Chunk(100); // Split into arrays of 100
foreach (int[] batch in batches)
{
    await ProcessBatchAsync(batch);
}
```

---

## Deferred Execution

LINQ queries are **lazy** — they don't execute until you iterate or call a materializing method:

```csharp
var query = products.Where(p => p.Price > 100); // Nothing happens yet!

// Execution happens here:
var list = query.ToList();           // Materializes to List<T>
var array = query.ToArray();         // Materializes to T[]
var count = query.Count();           // Executes to count
var first = query.First();           // Executes to get first item

foreach (var item in query)          // Executes on iteration
{
    Console.WriteLine(item.Name);
}
```

### Why Deferred Execution Matters

```csharp
var products = GetProducts(); // Assume this returns a List<Product>

// Build query incrementally
var query = products.AsQueryable();

if (!string.IsNullOrEmpty(searchTerm))
    query = query.Where(p => p.Name.Contains(searchTerm));

if (minPrice.HasValue)
    query = query.Where(p => p.Price >= minPrice.Value);

if (!string.IsNullOrEmpty(sortBy))
    query = query.OrderBy(p => EF.Property<object>(p, sortBy));

// Only ONE query executes with ALL filters applied
var results = await query.ToListAsync();
```

### Immediate vs Deferred

| Deferred (Lazy)    | Immediate (Eager)         |
|--------------------|---------------------------|
| `Where`            | `ToList`, `ToArray`       |
| `Select`           | `Count`, `Sum`, `Max`     |
| `OrderBy`          | `First`, `Single`         |
| `GroupBy`          | `Any`, `All`              |
| `Take`, `Skip`     | `ToDictionary`, `ToHashSet` |

---

## Real-World LINQ Patterns

### Pagination
```csharp
public async Task<PagedResult<ProductDto>> GetProductsAsync(int page, int pageSize)
{
    var query = _context.Products.Where(p => !p.IsDeleted);

    var totalCount = await query.CountAsync();
    var items = await query
        .OrderBy(p => p.Name)
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(p => new ProductDto { Id = p.Id, Name = p.Name, Price = p.Price })
        .ToListAsync();

    return new PagedResult<ProductDto>(items, totalCount, page, pageSize);
}
```

### Dynamic Filtering
```csharp
public async Task<List<Product>> SearchAsync(ProductFilter filter)
{
    return await _context.Products
        .Where(p => !p.IsDeleted)
        .WhereIf(!string.IsNullOrEmpty(filter.Name), p => p.Name.Contains(filter.Name!))
        .WhereIf(filter.MinPrice.HasValue, p => p.Price >= filter.MinPrice!.Value)
        .WhereIf(filter.MaxPrice.HasValue, p => p.Price <= filter.MaxPrice!.Value)
        .WhereIf(!string.IsNullOrEmpty(filter.Category), p => p.Category == filter.Category)
        .OrderBy(p => p.Name)
        .ToListAsync();
}
```

### Report Generation
```csharp
var salesReport = orders
    .Where(o => o.Status == "Completed" && o.Date.Year == 2024)
    .GroupBy(o => o.Date.Month)
    .Select(g => new
    {
        Month = g.Key,
        OrderCount = g.Count(),
        Revenue = g.Sum(o => o.Total),
        AverageOrder = g.Average(o => (double)o.Total),
        TopProduct = g.SelectMany(o => o.Items)
                      .GroupBy(i => i.ProductName)
                      .OrderByDescending(pg => pg.Sum(i => i.Quantity))
                      .First().Key
    })
    .OrderBy(r => r.Month)
    .ToList();
```

---

## Summary

| Category      | Methods                                                    |
|---------------|-----------------------------------------------------------|
| Filtering     | `Where`, `OfType`                                         |
| Projection    | `Select`, `SelectMany`                                    |
| Ordering      | `OrderBy`, `OrderByDescending`, `ThenBy`, `Reverse`      |
| Aggregation   | `Count`, `Sum`, `Average`, `Min`, `Max`, `Aggregate`     |
| Element       | `First`, `Single`, `ElementAt` (+OrDefault variants)      |
| Grouping      | `GroupBy`                                                  |
| Joining       | `Join`, `GroupJoin`                                        |
| Set           | `Distinct`, `Union`, `Intersect`, `Except`                |
| Quantifiers   | `Any`, `All`, `Contains`                                   |
| Partitioning  | `Take`, `Skip`, `Chunk`, `TakeWhile`, `SkipWhile`        |
| Materializing | `ToList`, `ToArray`, `ToDictionary`, `ToHashSet`          |
| Execution     | Deferred by default; materialized by ToList/Count/First   |
