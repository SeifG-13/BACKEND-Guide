# Manual Mapping

## Why Manual Mapping?

Manual mapping means writing your own code to convert between entities and DTOs — no library required. It gives you **full control, zero dependencies, and maximum performance**.

```
Library Mapping:  product.Adapt<ProductDto>()     ← magic, hard to debug
Manual Mapping:   ProductDto.FromEntity(product)  ← explicit, traceable
```

---

## When to Use Manual Mapping

| Use Manual Mapping When...                    | Use a Library When...                      |
|----------------------------------------------|--------------------------------------------|
| Small project with few DTOs                   | Large project with 50+ mapping pairs      |
| You want zero dependencies                    | Many simple 1:1 property mappings          |
| Complex transformation logic                  | Convention-based mappings are sufficient   |
| Performance is critical                       | Developer productivity is more important   |
| You want compile-time safety                  | You want less boilerplate                  |

---

## Static Factory Method Pattern (Recommended)

Put mapping logic on the DTO itself:

```csharp
// Response DTO with factory method
public record ProductDto(
    int Id,
    string Name,
    decimal Price,
    string CategoryName)
{
    public static ProductDto FromEntity(Product product) => new(
        Id: product.Id,
        Name: product.Name,
        Price: product.Price,
        CategoryName: product.Category?.Name ?? "Uncategorized"
    );

    public static List<ProductDto> FromEntities(IEnumerable<Product> products)
        => products.Select(FromEntity).ToList();
}

// Usage
var dto = ProductDto.FromEntity(product);
var dtos = ProductDto.FromEntities(products);
```

```csharp
// Different DTOs for different views
public record ProductListDto(int Id, string Name, decimal Price)
{
    public static ProductListDto FromEntity(Product p) => new(p.Id, p.Name, p.Price);
}

public record ProductDetailDto(
    int Id,
    string Name,
    string Description,
    decimal Price,
    string CategoryName,
    int ReviewCount,
    double AverageRating)
{
    public static ProductDetailDto FromEntity(Product p) => new(
        Id: p.Id,
        Name: p.Name,
        Description: p.Description,
        Price: p.Price,
        CategoryName: p.Category?.Name ?? "Uncategorized",
        ReviewCount: p.Reviews?.Count ?? 0,
        AverageRating: p.Reviews?.Any() == true
            ? p.Reviews.Average(r => r.Rating) : 0
    );
}
```

---

## Request DTO with ToEntity Method

```csharp
public record CreateProductRequest(
    string Name,
    string? Description,
    decimal Price,
    int CategoryId)
{
    public Product ToEntity() => new()
    {
        Name = Name,
        Description = Description ?? string.Empty,
        Price = Price,
        CategoryId = CategoryId,
        CreatedAt = DateTime.UtcNow
    };
}

public record UpdateProductRequest(
    string Name,
    string? Description,
    decimal Price)
{
    public void ApplyTo(Product product)
    {
        product.Name = Name;
        product.Description = Description ?? product.Description;
        product.Price = Price;
        product.UpdatedAt = DateTime.UtcNow;
    }
}
```

```csharp
// Clean service code
public class ProductService
{
    private readonly AppDbContext _context;

    public ProductService(AppDbContext context) => _context = context;

    public async Task<ProductDto> CreateAsync(CreateProductRequest request)
    {
        var product = request.ToEntity();
        _context.Products.Add(product);
        await _context.SaveChangesAsync();

        await _context.Entry(product).Reference(p => p.Category).LoadAsync();
        return ProductDto.FromEntity(product);
    }

    public async Task UpdateAsync(int id, UpdateProductRequest request)
    {
        var product = await _context.Products.FindAsync(id)
            ?? throw new NotFoundException("Product not found");

        request.ApplyTo(product);
        await _context.SaveChangesAsync();
    }

    public async Task<ProductDetailDto?> GetByIdAsync(int id)
    {
        var product = await _context.Products
            .Include(p => p.Category)
            .Include(p => p.Reviews)
            .FirstOrDefaultAsync(p => p.Id == id);

        return product is null ? null : ProductDetailDto.FromEntity(product);
    }

    public async Task<List<ProductListDto>> GetAllAsync()
    {
        var products = await _context.Products.ToListAsync();
        return products.Select(ProductListDto.FromEntity).ToList();
    }
}
```

---

## Extension Method Pattern

Alternatively, use extension methods to keep entities and DTOs clean:

```csharp
public static class ProductMappingExtensions
{
    public static ProductDto ToDto(this Product product) => new(
        Id: product.Id,
        Name: product.Name,
        Price: product.Price,
        CategoryName: product.Category?.Name ?? "Uncategorized"
    );

    public static ProductListDto ToListDto(this Product product) => new(
        Id: product.Id,
        Name: product.Name,
        Price: product.Price
    );

    public static List<ProductDto> ToDtos(this IEnumerable<Product> products)
        => products.Select(p => p.ToDto()).ToList();

    public static Product ToEntity(this CreateProductRequest request) => new()
    {
        Name = request.Name,
        Description = request.Description ?? string.Empty,
        Price = request.Price,
        CategoryId = request.CategoryId,
        CreatedAt = DateTime.UtcNow
    };

    public static void ApplyTo(this UpdateProductRequest request, Product product)
    {
        product.Name = request.Name;
        product.Price = request.Price;
        if (request.Description is not null)
            product.Description = request.Description;
        product.UpdatedAt = DateTime.UtcNow;
    }
}

// Usage
var dto = product.ToDto();
var dtos = products.ToDtos();
var entity = createRequest.ToEntity();
updateRequest.ApplyTo(existingProduct);
```

---

## Nested Object Mapping

```csharp
public record OrderDto(
    int Id,
    DateTime OrderDate,
    string Status,
    string CustomerName,
    List<OrderItemDto> Items,
    decimal Total)
{
    public static OrderDto FromEntity(Order order) => new(
        Id: order.Id,
        OrderDate: order.OrderDate,
        Status: order.Status.ToString(),
        CustomerName: order.Customer?.Name ?? "Unknown",
        Items: order.Items.Select(OrderItemDto.FromEntity).ToList(),
        Total: order.Items.Sum(i => i.Quantity * i.UnitPrice)
    );
}

public record OrderItemDto(
    int ProductId,
    string ProductName,
    int Quantity,
    decimal UnitPrice,
    decimal LineTotal)
{
    public static OrderItemDto FromEntity(OrderItem item) => new(
        ProductId: item.ProductId,
        ProductName: item.Product?.Name ?? "Unknown",
        Quantity: item.Quantity,
        UnitPrice: item.UnitPrice,
        LineTotal: item.Quantity * item.UnitPrice
    );
}
```

---

## Mapping with LINQ Projection (Best Performance)

Combine manual mapping with `Select` for efficient SQL:

```csharp
public async Task<List<ProductListDto>> GetAllAsync()
{
    return await _context.Products
        .Select(p => new ProductListDto(
            p.Id,
            p.Name,
            p.Price))
        .ToListAsync();

    // SQL: SELECT Id, Name, Price FROM Products
    // No extra columns loaded!
}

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
            p.Reviews.Count,
            p.Reviews.Any() ? p.Reviews.Average(r => r.Rating) : 0))
        .FirstOrDefaultAsync();

    // Single efficient SQL query — no Include() needed!
}
```

---

## Organizing Manual Mappings

### Folder Structure

```
Features/
  Products/
    DTOs/
      ProductDto.cs
      ProductListDto.cs
      ProductDetailDto.cs
      CreateProductRequest.cs
      UpdateProductRequest.cs
    Mappings/
      ProductMappingExtensions.cs     ← if using extension methods
    ProductService.cs
    ProductsController.cs
```

Or with the static factory method approach, the mapping logic lives inside each DTO — no separate mappings folder needed.

---

## Summary

| Pattern                    | Where Mapping Lives          | Best For                    |
|---------------------------|-----------------------------|-----------------------------|
| Static factory method      | On the DTO itself           | Self-contained DTOs         |
| Extension methods          | Separate extensions class   | Clean separation            |
| LINQ projection            | In the query (Select)       | Best database performance   |
| ToEntity / ApplyTo         | On request DTOs             | Create/Update operations    |

| Advantage                  | Description                                     |
|---------------------------|--------------------------------------------------|
| Compile-time safety        | Errors caught at build, not runtime             |
| Full control               | Handle any transformation logic                 |
| Zero dependencies          | No NuGet packages needed                        |
| Easy to debug              | Step through mapping line by line               |
| Maximum performance        | No reflection overhead                          |
| Explicit                   | Every mapping is visible and searchable         |
