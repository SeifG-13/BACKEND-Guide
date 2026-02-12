# Projection (Select-Based Mapping)

## What Is Projection?

Projection is using LINQ `Select()` to **shape data at the database level**. Instead of loading full entities and mapping in memory, you tell EF Core exactly which columns to retrieve. This generates optimized SQL.

```
Without Projection:
  DB → Load ALL columns → Load to Entity → Map to DTO in memory

With Projection:
  DB → SELECT only needed columns → Map directly to DTO
```

---

## Why Projection Matters

```csharp
// ❌ Without projection — loads ALL columns + related entities
var products = await _context.Products
    .Include(p => p.Category)
    .Include(p => p.Reviews)
    .ToListAsync();

var dtos = products.Select(p => new ProductDto(
    p.Id, p.Name, p.Price, p.Category.Name)).ToList();

// SQL:
// SELECT p.Id, p.Name, p.Description, p.Price, p.Cost, p.ImageUrl,
//        p.CategoryId, p.IsActive, p.CreatedAt, p.UpdatedAt, p.CreatedBy,
//        c.Id, c.Name, c.Description, ...
//        r.Id, r.Rating, r.Comment, r.UserId, ...
// FROM Products p
// LEFT JOIN Categories c ON p.CategoryId = c.Id
// LEFT JOIN Reviews r ON r.ProductId = p.Id
// → Transfers MUCH more data than needed
```

```csharp
// ✅ With projection — only loads needed columns
var dtos = await _context.Products
    .Select(p => new ProductDto(
        p.Id,
        p.Name,
        p.Price,
        p.Category.Name))
    .ToListAsync();

// SQL:
// SELECT p.Id, p.Name, p.Price, c.Name
// FROM Products p
// INNER JOIN Categories c ON p.CategoryId = c.Id
// → Only 4 columns, no extra data
```

---

## Basic Projection Examples

### Simple Select

```csharp
// Project to a record
public async Task<List<ProductListDto>> GetAllAsync()
{
    return await _context.Products
        .Select(p => new ProductListDto(
            p.Id,
            p.Name,
            p.Price))
        .ToListAsync();
}
```

### With Related Data (No Include Needed)

```csharp
// EF Core automatically joins when you access navigation properties in Select
public async Task<List<ProductListDto>> GetAllWithCategoryAsync()
{
    return await _context.Products
        .Select(p => new ProductListDto(
            p.Id,
            p.Name,
            p.Price,
            p.Category.Name))     // Auto-joins Categories table
        .ToListAsync();
}
```

### With Aggregations

```csharp
public async Task<ProductDetailDto?> GetByIdAsync(int id)
{
    return await _context.Products
        .Where(p => p.Id == id)
        .Select(p => new ProductDetailDto(
            p.Id,
            p.Name,
            p.Description,
            p.Price,
            p.Category.Name,
            p.Reviews.Count,                                    // COUNT in SQL
            p.Reviews.Any()
                ? p.Reviews.Average(r => r.Rating)              // AVG in SQL
                : 0,
            p.Reviews.OrderByDescending(r => r.CreatedAt)
                .Select(r => r.Comment)
                .FirstOrDefault()))                              // TOP 1
        .FirstOrDefaultAsync();
}

// SQL:
// SELECT p.Id, p.Name, p.Description, p.Price, c.Name,
//        (SELECT COUNT(*) FROM Reviews r WHERE r.ProductId = p.Id),
//        (SELECT AVG(r.Rating) FROM Reviews r WHERE r.ProductId = p.Id),
//        (SELECT TOP 1 r.Comment FROM Reviews r WHERE r.ProductId = p.Id
//         ORDER BY r.CreatedAt DESC)
// FROM Products p
// INNER JOIN Categories c ON p.CategoryId = c.Id
// WHERE p.Id = @id
```

---

## Projecting Nested Collections

```csharp
public async Task<OrderDetailDto?> GetOrderAsync(int id)
{
    return await _context.Orders
        .Where(o => o.Id == id)
        .Select(o => new OrderDetailDto(
            o.Id,
            o.OrderDate,
            o.Status.ToString(),
            o.Customer.Name,
            o.Customer.Email,
            o.Items.Select(i => new OrderItemDto(
                i.ProductId,
                i.Product.Name,
                i.Quantity,
                i.UnitPrice,
                i.Quantity * i.UnitPrice
            )).ToList(),
            o.Items.Sum(i => i.Quantity * i.UnitPrice)))
        .FirstOrDefaultAsync();
}
```

---

## Projection with Filtering and Pagination

```csharp
public async Task<PagedResult<ProductListDto>> GetPagedAsync(ProductFilter filter)
{
    var query = _context.Products.AsQueryable();

    // Apply filters
    if (!string.IsNullOrWhiteSpace(filter.Search))
        query = query.Where(p => p.Name.Contains(filter.Search));

    if (filter.CategoryId.HasValue)
        query = query.Where(p => p.CategoryId == filter.CategoryId);

    if (filter.MinPrice.HasValue)
        query = query.Where(p => p.Price >= filter.MinPrice);

    if (filter.MaxPrice.HasValue)
        query = query.Where(p => p.Price <= filter.MaxPrice);

    // Count BEFORE pagination
    var totalCount = await query.CountAsync();

    // Project AFTER filtering, WITH pagination
    var items = await query
        .OrderBy(p => p.Name)
        .Skip((filter.Page - 1) * filter.PageSize)
        .Take(filter.PageSize)
        .Select(p => new ProductListDto(
            p.Id,
            p.Name,
            p.Price,
            p.Category.Name))
        .ToListAsync();

    return new PagedResult<ProductListDto>(
        items, totalCount, filter.Page, filter.PageSize);
}
```

---

## Conditional Projection

```csharp
// Project different shapes based on conditions
public async Task<List<ProductListDto>> GetActiveProductsAsync()
{
    return await _context.Products
        .Where(p => p.IsActive)
        .Select(p => new ProductListDto(
            p.Id,
            p.Name,
            p.Discount > 0
                ? p.Price * (1 - p.Discount / 100m)    // Discounted price
                : p.Price,
            p.Category.Name,
            p.CreatedAt > DateTime.UtcNow.AddDays(-7)
                ? "New"                                  // Badge
                : null))
        .ToListAsync();
}
```

---

## Anonymous Type Projection

Use anonymous types when you don't have a dedicated DTO:

```csharp
// Quick projections for internal use
var stats = await _context.Products
    .GroupBy(p => p.Category.Name)
    .Select(g => new
    {
        Category = g.Key,
        Count = g.Count(),
        AveragePrice = g.Average(p => p.Price),
        MaxPrice = g.Max(p => p.Price),
        MinPrice = g.Min(p => p.Price)
    })
    .ToListAsync();
```

---

## Projection with Library Mappers

### Mapster ProjectToType

```csharp
var dtos = await _context.Products
    .ProjectToType<ProductListDto>()    // Mapster
    .ToListAsync();
```

### AutoMapper ProjectTo

```csharp
var dtos = await _context.Products
    .ProjectTo<ProductListDto>(_mapper.ConfigurationProvider)  // AutoMapper
    .ToListAsync();
```

Both generate efficient SQL similar to manual `Select()`.

---

## Reusable Projection Expressions

Extract `Select` expressions for reuse:

```csharp
public static class ProductProjections
{
    public static readonly Expression<Func<Product, ProductListDto>> ToListDto =
        p => new ProductListDto(
            p.Id,
            p.Name,
            p.Price,
            p.Category.Name);

    public static readonly Expression<Func<Product, ProductDetailDto>> ToDetailDto =
        p => new ProductDetailDto(
            p.Id,
            p.Name,
            p.Description,
            p.Price,
            p.Category.Name,
            p.Reviews.Count,
            p.Reviews.Any() ? p.Reviews.Average(r => r.Rating) : 0);
}

// Usage — reuse across multiple queries
public async Task<List<ProductListDto>> GetAllAsync()
{
    return await _context.Products
        .Select(ProductProjections.ToListDto)
        .ToListAsync();
}

public async Task<List<ProductListDto>> GetByCategoryAsync(int categoryId)
{
    return await _context.Products
        .Where(p => p.CategoryId == categoryId)
        .Select(ProductProjections.ToListDto)
        .ToListAsync();
}
```

---

## Performance: Projection vs Include

```csharp
// Scenario: Get product name + category name for 1000 products

// ❌ Include: loads full entities
var products = await _context.Products
    .Include(p => p.Category)
    .ToListAsync();
// Data transferred: ~50 columns × 1000 rows = ~50,000 values
// Memory: full entity objects with change tracking

// ✅ Projection: loads only needed data
var dtos = await _context.Products
    .Select(p => new { p.Name, CategoryName = p.Category.Name })
    .ToListAsync();
// Data transferred: 2 columns × 1000 rows = 2,000 values
// Memory: lightweight anonymous objects, no tracking
```

| Aspect              | Include + Map            | Projection (Select)     |
|--------------------|--------------------------|-------------------------|
| SQL columns         | ALL columns              | Only needed columns     |
| Data transferred    | High                    | Minimal                 |
| Memory usage        | Full entities + tracking | Lightweight DTOs        |
| Include needed      | Yes                     | No (auto-joins)         |
| Change tracking     | Yes (overhead)          | No                      |
| Performance         | Slower                  | Faster                  |

---

## Summary

| Concept                    | Description                                      |
|---------------------------|--------------------------------------------------|
| `.Select()`                | Project entities to DTOs at the database level  |
| Auto-join                  | No `.Include()` needed — EF joins automatically |
| Aggregations in SQL        | Count, Sum, Average, Min, Max run in database   |
| Nested collections         | Project child collections with inner Select     |
| Expression reuse           | Store `Expression<Func<T,D>>` for shared use    |
| Anonymous types            | Quick projections without defining a DTO        |
| Filter → Count → Project   | Correct order for paged queries                 |
| Always prefer projection   | Over Include + in-memory mapping                |
