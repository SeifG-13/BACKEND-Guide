# Mapster — High-Performance Object Mapping

## What Is Mapster?

Mapster is a **fast, lightweight object mapping library** for .NET. It maps properties between objects (Entity → DTO) with minimal configuration. It's significantly faster than AutoMapper and supports code generation.

```bash
dotnet add package Mapster
dotnet add package Mapster.DependencyInjection   # For DI integration
```

---

## Basic Usage

### Simple Mapping

```csharp
using Mapster;

// Entity
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Description { get; set; } = string.Empty;
    public int CategoryId { get; set; }
    public Category Category { get; set; } = null!;
}

// DTO
public record ProductDto(int Id, string Name, decimal Price, string CategoryName);

// Map — one line
var dto = product.Adapt<ProductDto>();

// Map a list
var dtos = products.Adapt<List<ProductDto>>();
```

Mapster automatically maps:
- `Id` → `Id` (same name)
- `Name` → `Name` (same name)
- `Price` → `Price` (same name)
- `Category.Name` → `CategoryName` (flattening convention)

---

## Mapping Configurations with TypeAdapterConfig

### Global Configuration

```csharp
// In Program.cs or a setup class
TypeAdapterConfig<Product, ProductDto>.NewConfig()
    .Map(dest => dest.CategoryName, src => src.Category.Name)
    .Map(dest => dest.IsExpensive, src => src.Price > 100);

TypeAdapterConfig<Product, ProductDetailDto>.NewConfig()
    .Map(dest => dest.ReviewCount, src => src.Reviews.Count)
    .Map(dest => dest.AverageRating,
         src => src.Reviews.Any() ? src.Reviews.Average(r => r.Rating) : 0);
```

### Ignoring Properties

```csharp
TypeAdapterConfig<User, UserDto>.NewConfig()
    .Ignore(dest => dest.InternalId)
    .IgnoreNullValues(true);

// Ignore source members
TypeAdapterConfig<UpdateUserRequest, User>.NewConfig()
    .IgnoreNonMapped(true);  // Only map explicitly configured properties
```

### Conditional Mapping

```csharp
TypeAdapterConfig<Product, ProductDto>.NewConfig()
    .Map(dest => dest.Status,
         src => src.IsActive ? "Active" : "Inactive")
    .Map(dest => dest.DisplayPrice,
         src => $"${src.Price:F2}")
    .Map(dest => dest.DiscountedPrice,
         src => src.Discount > 0 ? src.Price * (1 - src.Discount / 100m) : src.Price);
```

---

## Mapping Profiles (Organized Configuration)

### Register Interface Pattern

```csharp
// Define a registration interface
public interface IRegister : Mapster.IRegister { }

// Product mappings
public class ProductMappingConfig : IRegister
{
    public void Register(TypeAdapterConfig config)
    {
        config.NewConfig<Product, ProductListDto>()
            .Map(dest => dest.Category, src => src.Category.Name);

        config.NewConfig<Product, ProductDetailDto>()
            .Map(dest => dest.Category, src => src.Category.Name)
            .Map(dest => dest.ReviewCount, src => src.Reviews.Count)
            .Map(dest => dest.AverageRating,
                 src => src.Reviews.Any() ? src.Reviews.Average(r => r.Rating) : 0);

        config.NewConfig<CreateProductRequest, Product>()
            .Ignore(dest => dest.Id)
            .Ignore(dest => dest.CreatedAt);
    }
}

// User mappings
public class UserMappingConfig : IRegister
{
    public void Register(TypeAdapterConfig config)
    {
        config.NewConfig<User, UserDto>()
            .Map(dest => dest.FullName, src => $"{src.FirstName} {src.LastName}")
            .Map(dest => dest.Age,
                 src => DateTime.Today.Year - src.DateOfBirth.Year);

        config.NewConfig<RegisterRequest, User>()
            .Ignore(dest => dest.Id)
            .Ignore(dest => dest.PasswordHash);
    }
}
```

### Register All Profiles in Program.cs

```csharp
// Scan assembly for all IRegister implementations
var config = TypeAdapterConfig.GlobalSettings;
config.Scan(typeof(Program).Assembly);

// Register with DI
builder.Services.AddSingleton(config);
builder.Services.AddScoped<IMapper, ServiceMapper>();
```

---

## DI Integration with IMapper

```csharp
// Install: dotnet add package Mapster.DependencyInjection

// Program.cs
builder.Services.AddMapster();

// Or with explicit config
var config = TypeAdapterConfig.GlobalSettings;
config.Scan(typeof(Program).Assembly);
builder.Services.AddSingleton(config);
builder.Services.AddScoped<IMapper, ServiceMapper>();
```

```csharp
// Use IMapper in services (testable, mockable)
public class ProductService
{
    private readonly AppDbContext _context;
    private readonly IMapper _mapper;

    public ProductService(AppDbContext context, IMapper mapper)
    {
        _context = context;
        _mapper = mapper;
    }

    public async Task<ProductDto> GetByIdAsync(int id)
    {
        var product = await _context.Products
            .Include(p => p.Category)
            .FirstOrDefaultAsync(p => p.Id == id)
            ?? throw new NotFoundException("Product not found");

        return _mapper.Map<ProductDto>(product);
    }

    public async Task<List<ProductListDto>> GetAllAsync()
    {
        var products = await _context.Products
            .Include(p => p.Category)
            .ToListAsync();

        return _mapper.Map<List<ProductListDto>>(products);
    }

    public async Task<ProductDto> CreateAsync(CreateProductRequest request)
    {
        var product = _mapper.Map<Product>(request);
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        return _mapper.Map<ProductDto>(product);
    }
}
```

---

## Mapping to Existing Object (Update Scenarios)

```csharp
public async Task UpdateAsync(int id, UpdateProductRequest request)
{
    var product = await _context.Products.FindAsync(id)
        ?? throw new NotFoundException("Product not found");

    // Map request properties onto existing entity
    request.Adapt(product);

    await _context.SaveChangesAsync();
}

// Configuration to control which fields get updated
TypeAdapterConfig<UpdateProductRequest, Product>.NewConfig()
    .IgnoreNullValues(true)       // Skip null properties in the request
    .Ignore(dest => dest.Id)      // Never overwrite the ID
    .Ignore(dest => dest.CreatedAt);
```

---

## Queryable Projection (Best Performance)

Project directly in the database query — no loading full entities:

```csharp
// ✅ ProjectToType — generates efficient SQL
public async Task<List<ProductListDto>> GetAllAsync()
{
    return await _context.Products
        .ProjectToType<ProductListDto>()   // Translates to SQL SELECT
        .ToListAsync();
}

// Generated SQL (only selects needed columns):
// SELECT p.Id, p.Name, p.Price, c.Name AS CategoryName
// FROM Products p
// JOIN Categories c ON p.CategoryId = c.Id
```

Compare with the less efficient approach:

```csharp
// ❌ Loads all columns, then maps in memory
var products = await _context.Products
    .Include(p => p.Category)
    .ToListAsync();
return products.Adapt<List<ProductListDto>>();
```

---

## Two-Way Mapping

```csharp
TypeAdapterConfig<Product, ProductDto>.NewConfig()
    .TwoWays();  // Enables both Product→ProductDto and ProductDto→Product

var dto = product.Adapt<ProductDto>();
var entity = dto.Adapt<Product>();
```

---

## Custom Value Resolvers

```csharp
TypeAdapterConfig<Order, OrderDto>.NewConfig()
    .Map(dest => dest.Total,
         src => src.Items.Sum(i => i.Quantity * i.UnitPrice))
    .Map(dest => dest.StatusDisplay,
         src => FormatStatus(src.Status))
    .Map(dest => dest.ShippingAddress,
         src => FormatAddress(src.Street, src.City, src.State, src.Zip));

private static string FormatStatus(OrderStatus status) => status switch
{
    OrderStatus.Pending => "Pending",
    OrderStatus.Processing => "In Progress",
    OrderStatus.Shipped => "Shipped",
    OrderStatus.Delivered => "Delivered",
    _ => "Unknown"
};

private static string FormatAddress(string street, string city, string state, string zip)
    => $"{street}, {city}, {state} {zip}";
```

---

## Constructor Mapping

Mapster supports mapping to records and types with constructor parameters:

```csharp
public record ProductDto(int Id, string Name, decimal Price);

// Mapster maps to constructor parameters by name automatically
var dto = product.Adapt<ProductDto>();  // Works with records out of the box

// Explicit constructor mapping
TypeAdapterConfig<Product, ProductDto>.NewConfig()
    .MapToConstructor(true);
```

---

## Performance Comparison

| Library    | Simple Map (ops/sec) | Complex Map (ops/sec) |
|-----------|---------------------|-----------------------|
| Mapster    | ~8,000,000          | ~3,500,000           |
| AutoMapper | ~3,000,000          | ~1,200,000           |
| Manual     | ~12,000,000         | ~5,000,000           |

Mapster is **2-3x faster** than AutoMapper in most benchmarks.

---

## Summary

| Feature                 | Description                                        |
|------------------------|----------------------------------------------------|
| `.Adapt<T>()`           | Map source to new instance of T                   |
| `.Adapt(destination)`   | Map onto existing object                          |
| `ProjectToType<T>()`    | IQueryable projection (SQL-level)                 |
| `TypeAdapterConfig`     | Configure mappings (ignore, custom, conditional)  |
| `IRegister`             | Organize configs into profile classes             |
| `IMapper`               | DI-friendly interface for testable code           |
| Constructor mapping     | Works with records and constructor parameters     |
| Flattening              | `Category.Name` → `CategoryName` automatically   |
