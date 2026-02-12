# AutoMapper

## What Is AutoMapper?

AutoMapper is the **most widely used** object mapping library in .NET. It maps objects by convention (matching property names) and supports complex configurations via profiles.

```bash
dotnet add package AutoMapper
```

> **Note:** As of AutoMapper 13+, the DI extensions are included in the main package. No separate `AutoMapper.Extensions.Microsoft.DependencyInjection` package is needed.

---

## Setup and Registration

```csharp
// Program.cs
builder.Services.AddAutoMapper(typeof(Program).Assembly);

// This scans the assembly for all classes that inherit from Profile
// and registers IMapper as a singleton
```

---

## Mapping Profiles

Profiles organize your mapping configurations:

```csharp
// Mappings/ProductProfile.cs
public class ProductProfile : Profile
{
    public ProductProfile()
    {
        // Simple mapping — properties matched by name
        CreateMap<Product, ProductListDto>();

        // Custom member mapping
        CreateMap<Product, ProductDetailDto>()
            .ForMember(dest => dest.CategoryName,
                       opt => opt.MapFrom(src => src.Category.Name))
            .ForMember(dest => dest.ReviewCount,
                       opt => opt.MapFrom(src => src.Reviews.Count))
            .ForMember(dest => dest.AverageRating,
                       opt => opt.MapFrom(src =>
                           src.Reviews.Any() ? src.Reviews.Average(r => r.Rating) : 0));

        // Request → Entity
        CreateMap<CreateProductRequest, Product>()
            .ForMember(dest => dest.Id, opt => opt.Ignore())
            .ForMember(dest => dest.CreatedAt, opt => opt.Ignore());

        CreateMap<UpdateProductRequest, Product>()
            .ForMember(dest => dest.Id, opt => opt.Ignore())
            .ForAllMembers(opt => opt.Condition((src, dest, srcMember) =>
                srcMember != null));  // Skip null values
    }
}
```

```csharp
// Mappings/UserProfile.cs
public class UserProfile : Profile
{
    public UserProfile()
    {
        CreateMap<User, UserDto>()
            .ForMember(dest => dest.FullName,
                       opt => opt.MapFrom(src => $"{src.FirstName} {src.LastName}"))
            .ForMember(dest => dest.Age,
                       opt => opt.MapFrom(src =>
                           DateTime.Today.Year - src.DateOfBirth.Year));

        CreateMap<RegisterRequest, User>()
            .ForMember(dest => dest.Id, opt => opt.Ignore())
            .ForMember(dest => dest.PasswordHash, opt => opt.Ignore())
            .ForMember(dest => dest.CreatedAt, opt => opt.Ignore());
    }
}
```

---

## Using IMapper in Services

```csharp
public class ProductService : IProductService
{
    private readonly AppDbContext _context;
    private readonly IMapper _mapper;

    public ProductService(AppDbContext context, IMapper mapper)
    {
        _context = context;
        _mapper = mapper;
    }

    public async Task<List<ProductListDto>> GetAllAsync()
    {
        var products = await _context.Products
            .Include(p => p.Category)
            .ToListAsync();

        return _mapper.Map<List<ProductListDto>>(products);
    }

    public async Task<ProductDetailDto?> GetByIdAsync(int id)
    {
        var product = await _context.Products
            .Include(p => p.Category)
            .Include(p => p.Reviews)
            .FirstOrDefaultAsync(p => p.Id == id);

        return product is null ? null : _mapper.Map<ProductDetailDto>(product);
    }

    public async Task<ProductDto> CreateAsync(CreateProductRequest request)
    {
        var product = _mapper.Map<Product>(request);
        _context.Products.Add(product);
        await _context.SaveChangesAsync();
        return _mapper.Map<ProductDto>(product);
    }

    public async Task UpdateAsync(int id, UpdateProductRequest request)
    {
        var product = await _context.Products.FindAsync(id)
            ?? throw new NotFoundException("Product not found");

        _mapper.Map(request, product);  // Map onto existing entity
        await _context.SaveChangesAsync();
    }
}
```

---

## Queryable Projections (ProjectTo)

Use `ProjectTo` for efficient SQL — only selects the columns needed:

```csharp
using AutoMapper.QueryableExtensions;

public async Task<List<ProductListDto>> GetAllAsync()
{
    return await _context.Products
        .ProjectTo<ProductListDto>(_mapper.ConfigurationProvider)
        .ToListAsync();
}

// Generated SQL:
// SELECT p.Id, p.Name, p.Price, c.Name AS CategoryName
// FROM Products p
// JOIN Categories c ON p.CategoryId = c.Id
```

```csharp
// With filtering and pagination
public async Task<PagedResult<ProductListDto>> GetPagedAsync(
    ProductFilter filter)
{
    var query = _context.Products.AsQueryable();

    if (!string.IsNullOrEmpty(filter.Search))
        query = query.Where(p => p.Name.Contains(filter.Search));

    if (filter.CategoryId.HasValue)
        query = query.Where(p => p.CategoryId == filter.CategoryId);

    var totalCount = await query.CountAsync();

    var items = await query
        .OrderBy(p => p.Name)
        .Skip((filter.Page - 1) * filter.PageSize)
        .Take(filter.PageSize)
        .ProjectTo<ProductListDto>(_mapper.ConfigurationProvider)
        .ToListAsync();

    return new PagedResult<ProductListDto>(items, totalCount, filter.Page, filter.PageSize);
}
```

---

## Advanced Configurations

### Value Resolvers

For complex mapping logic, extract it into a resolver class:

```csharp
public class OrderTotalResolver : IValueResolver<Order, OrderDto, decimal>
{
    public decimal Resolve(Order source, OrderDto destination,
                           decimal destMember, ResolutionContext context)
    {
        return source.Items.Sum(i => i.Quantity * i.UnitPrice)
             - source.DiscountAmount
             + source.ShippingCost;
    }
}

// In profile
CreateMap<Order, OrderDto>()
    .ForMember(dest => dest.Total,
               opt => opt.MapFrom<OrderTotalResolver>());
```

### Type Converters

For mapping between unrelated types:

```csharp
public class DateTimeToStringConverter : ITypeConverter<DateTime, string>
{
    public string Convert(DateTime source, string destination,
                          ResolutionContext context)
    {
        return source.ToString("yyyy-MM-dd HH:mm");
    }
}

// In profile
CreateMap<DateTime, string>().ConvertUsing<DateTimeToStringConverter>();
```

### Conditional Mapping

```csharp
CreateMap<Product, ProductDto>()
    .ForMember(dest => dest.DiscountedPrice,
               opt => opt.MapFrom(src =>
                   src.Discount > 0
                       ? src.Price * (1 - src.Discount / 100m)
                       : src.Price))
    .ForMember(dest => dest.Badge,
               opt => opt.MapFrom(src =>
                   src.CreatedAt > DateTime.UtcNow.AddDays(-7) ? "New" : null));
```

### Nested Mapping

```csharp
CreateMap<Order, OrderDto>();
CreateMap<OrderItem, OrderItemDto>()
    .ForMember(dest => dest.ProductName,
               opt => opt.MapFrom(src => src.Product.Name));

// AutoMapper automatically maps List<OrderItem> → List<OrderItemDto>
// if both CreateMaps are defined
```

---

## Reverse Mapping

```csharp
CreateMap<Product, ProductDto>()
    .ReverseMap()                              // Creates ProductDto → Product
    .ForMember(dest => dest.CreatedAt,
               opt => opt.Ignore())            // Customize the reverse
    .ForMember(dest => dest.Category,
               opt => opt.Ignore());
```

---

## Flattening and Unflattening

```csharp
// Entity with nested objects
public class Order
{
    public int Id { get; set; }
    public Customer Customer { get; set; } = null!;
    public Address ShippingAddress { get; set; } = null!;
}

// Flat DTO
public record OrderDto(
    int Id,
    string CustomerName,              // ← Order.Customer.Name (auto-flattened)
    string CustomerEmail,             // ← Order.Customer.Email
    string ShippingAddressStreet,     // ← Order.ShippingAddress.Street
    string ShippingAddressCity);      // ← Order.ShippingAddress.City

// AutoMapper flattens by convention: CustomerName → Customer.Name
CreateMap<Order, OrderDto>();  // No extra config needed!
```

---

## Configuration Validation

Catch missing mappings at startup instead of runtime:

```csharp
// In Program.cs — validate all profiles
var mapper = app.Services.GetRequiredService<IMapper>();
mapper.ConfigurationProvider.AssertConfigurationIsValid();

// Or in a unit test
[Fact]
public void AutoMapper_Configuration_IsValid()
{
    var config = new MapperConfiguration(cfg =>
        cfg.AddMaps(typeof(Program).Assembly));

    config.AssertConfigurationIsValid();
}
```

---

## AutoMapper vs Mapster Comparison

| Feature                | AutoMapper            | Mapster                |
|-----------------------|-----------------------|------------------------|
| Performance            | Good                 | 2-3x faster            |
| Configuration          | Profile classes       | TypeAdapterConfig      |
| DI integration         | Built-in (.NET 8+)   | Separate package       |
| Queryable projection   | `ProjectTo<T>()`     | `ProjectToType<T>()`   |
| Community/ecosystem    | Larger, more mature   | Growing                |
| Code generation        | No                   | Yes (compile-time)     |
| Learning curve         | Moderate             | Lower                  |
| Flattening             | Automatic             | Automatic              |
| Record support         | Full                 | Full                   |

---

## Summary

| Concept                | Description                                     |
|-----------------------|-------------------------------------------------|
| `Profile`              | Organize related mappings in a class            |
| `CreateMap<S, D>()`    | Define a mapping from source to destination     |
| `ForMember()`          | Customize individual property mapping           |
| `MapFrom()`            | Specify the source expression                   |
| `Ignore()`             | Skip a property during mapping                  |
| `ProjectTo<T>()`       | IQueryable projection for efficient SQL         |
| `ReverseMap()`          | Create bidirectional mapping                   |
| `IValueResolver`       | Complex mapping logic in a separate class       |
| `AssertConfigurationIsValid()` | Validate all mappings at startup        |
