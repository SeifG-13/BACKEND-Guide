# Data Transfer & Mapping — Quick Revision Cheat Sheet

## Why DTOs?
```
Entity (database)  →  DTO (API response)
- Hide sensitive fields (PasswordHash, internal IDs)
- Shape data for the client (flatten, rename)
- Decouple API contract from database schema
- Different DTOs for Create vs Read vs Update
```

## DTO Naming Convention
```csharp
public record ProductDto(int Id, string Name, decimal Price);           // Response
public record CreateProductDto(string Name, decimal Price);              // Create (no Id)
public record UpdateProductDto(string? Name, decimal? Price);            // Update (nullable)
public record ProductListDto(int Id, string Name);                       // List (fewer fields)
```

## Mapster (Recommended)
```csharp
dotnet add package Mapster
dotnet add package Mapster.DependencyInjection

// Simple mapping
var dto = product.Adapt<ProductDto>();
var product = dto.Adapt<Product>();
var dtos = products.Adapt<List<ProductDto>>();

// Configuration
TypeAdapterConfig<Product, ProductDto>.NewConfig()
    .Map(dest => dest.CategoryName, src => src.Category.Name)
    .Ignore(dest => dest.InternalField);

// DI registration
builder.Services.AddMapster();
// Inject: IMapper mapper; var dto = mapper.Map<ProductDto>(product);
```

## AutoMapper
```csharp
dotnet add package AutoMapper.Extensions.Microsoft.DependencyInjection

// Profile
public class ProductProfile : Profile {
    public ProductProfile() {
        CreateMap<Product, ProductDto>()
            .ForMember(d => d.CategoryName, o => o.MapFrom(s => s.Category.Name));
        CreateMap<CreateProductDto, Product>();
    }
}

// Registration
builder.Services.AddAutoMapper(typeof(Program));
// Inject: IMapper mapper; var dto = mapper.Map<ProductDto>(product);
```

## Manual Mapping
```csharp
// Extension method
public static class ProductMappings {
    public static ProductDto ToDto(this Product p) => new(p.Id, p.Name, p.Price);
    public static Product ToEntity(this CreateProductDto d) => new() { Name = d.Name, Price = d.Price };
}
// Usage: var dto = product.ToDto();
```

## Projection (Best for EF Core)
```csharp
// Maps in the SQL query — only fetches needed columns
var dtos = await _db.Products
    .Select(p => new ProductDto(p.Id, p.Name, p.Price))
    .ToListAsync();

// With Mapster ProjectToType
var dtos = await _db.Products.ProjectToType<ProductDto>().ToListAsync();

// With AutoMapper ProjectTo
var dtos = await _db.Products.ProjectTo<ProductDto>(_mapper.ConfigurationProvider).ToListAsync();
```

## Request/Response Models
```csharp
// API endpoint
[HttpPost]
public async Task<ActionResult<ProductResponse>> Create(CreateProductRequest request) {
    // request → entity → save → response
}

// Wrapper response
public record ApiResponse<T>(T Data, string Message, bool Success);
public record PagedResponse<T>(List<T> Items, int TotalCount, int Page, int PageSize);
```

## Mapping Comparison
```
Mapster      → Fast, less config, Adapt<T>(), modern
AutoMapper   → Mature, Profiles, widely used, ProjectTo
Manual       → Full control, no magic, best for simple cases
Projection   → Best performance (SQL-level mapping)
```
