# API Versioning

## Why Version Your API?

When you change your API (modify responses, rename fields, remove endpoints), existing clients might break. Versioning lets you **evolve your API** while keeping old versions working for existing consumers.

```
v1 clients ──→ /api/v1/products ──→ Old format (still works)
v2 clients ──→ /api/v2/products ──→ New format (improved)
```

---

## Setup

```bash
dotnet add package Asp.Versioning.Http          # For Minimal APIs
dotnet add package Asp.Versioning.Mvc           # For Controllers
dotnet add package Asp.Versioning.Mvc.ApiExplorer  # For Swagger integration
```

```csharp
// Program.cs
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true;  // Adds api-supported-versions header

    // Choose versioning strategy (can combine multiple):
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),           // /api/v1/products
        new HeaderApiVersionReader("X-Api-Version"), // Header: X-Api-Version: 2
        new QueryStringApiVersionReader("v")         // ?v=2
    );
})
.AddApiExplorer(options =>
{
    options.GroupNameFormat = "'v'VVV";
    options.SubstituteApiVersionInUrl = true;
});
```

---

## Versioning Strategies

### 1. URL Path Versioning (Most Common)

```csharp
// /api/v1/products
// /api/v2/products

[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok(new[] { new { Id = 1, Name = "Laptop", Price = 999.99 } });
    }
}

[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("2.0")]
public class ProductsV2Controller : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        // v2 returns a different shape
        return Ok(new[]
        {
            new
            {
                Id = 1,
                Name = "Laptop",
                Price = new { Amount = 999.99, Currency = "USD" },
                Category = "Electronics"
            }
        });
    }
}
```

### 2. Query String Versioning

```csharp
// /api/products?v=1
// /api/products?v=2

options.ApiVersionReader = new QueryStringApiVersionReader("v");
```

### 3. Header Versioning

```csharp
// Header: X-Api-Version: 1
// Header: X-Api-Version: 2

options.ApiVersionReader = new HeaderApiVersionReader("X-Api-Version");
```

### 4. Media Type Versioning

```csharp
// Accept: application/json;v=1
// Accept: application/json;v=2

options.ApiVersionReader = new MediaTypeApiVersionReader("v");
```

---

## Multiple Versions in One Controller

```csharp
[ApiController]
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class ProductsController : ControllerBase
{
    // Available in both v1 and v2
    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        return Ok(new { Id = id, Name = "Laptop" });
    }

    // Only in v1
    [HttpGet]
    [MapToApiVersion("1.0")]
    public IActionResult GetAllV1()
    {
        return Ok(new[] { "Simple format" });
    }

    // Only in v2
    [HttpGet]
    [MapToApiVersion("2.0")]
    public IActionResult GetAllV2()
    {
        return Ok(new[] { new { Name = "Rich format", Extra = "data" } });
    }
}
```

---

## Deprecating Versions

```csharp
[ApiVersion("1.0", Deprecated = true)]  // Marked as deprecated
[ApiVersion("2.0")]
public class ProductsController : ControllerBase { }

// Response headers will include:
// api-supported-versions: 2.0
// api-deprecated-versions: 1.0
```

---

## Versioning with Minimal APIs

```csharp
var versionSet = app.NewApiVersionSet()
    .HasApiVersion(new ApiVersion(1, 0))
    .HasApiVersion(new ApiVersion(2, 0))
    .HasDeprecatedApiVersion(new ApiVersion(1, 0))
    .ReportApiVersions()
    .Build();

// v1 endpoint
app.MapGet("/api/v{version:apiVersion}/products", () =>
{
    return Results.Ok(new[] { "Product A", "Product B" });
})
.WithApiVersionSet(versionSet)
.MapToApiVersion(new ApiVersion(1, 0));

// v2 endpoint
app.MapGet("/api/v{version:apiVersion}/products", () =>
{
    return Results.Ok(new[]
    {
        new { Name = "Product A", Price = 10.99 },
        new { Name = "Product B", Price = 20.99 }
    });
})
.WithApiVersionSet(versionSet)
.MapToApiVersion(new ApiVersion(2, 0));
```

---

## Swagger with Multiple Versions

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo { Title = "API", Version = "v1" });
    options.SwaggerDoc("v2", new OpenApiInfo { Title = "API", Version = "v2" });
});

app.UseSwaggerUI(options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "API v1 (Deprecated)");
    options.SwaggerEndpoint("/swagger/v2/swagger.json", "API v2 (Current)");
});
```

---

## Best Practices

1. **Start with v1** — version from day one, even if you think you won't need it
2. **URL path versioning** is the most explicit and commonly used
3. **Don't break existing versions** — only add new versions when breaking changes are needed
4. **Deprecate before removing** — give clients time to migrate
5. **Document version differences** — explain what changed between versions
6. **Keep version count low** — support 2-3 versions max, sunset old ones

### What Requires a New Version?

| Change                             | New Version Needed? |
|------------------------------------|---------------------|
| Adding a new endpoint              | No                  |
| Adding an optional field to response | No                |
| Removing a field from response     | Yes                 |
| Renaming a field                   | Yes                 |
| Changing a field type              | Yes                 |
| Changing response structure        | Yes                 |
| Removing an endpoint               | Yes                 |
| Adding a required field to request | Yes                 |

---

## Summary

| Strategy         | Example                          | Best For                     |
|-----------------|----------------------------------|------------------------------|
| URL path         | `/api/v1/products`              | Most APIs (most explicit)    |
| Query string     | `/api/products?v=1`             | Simple versioning            |
| Header           | `X-Api-Version: 1`             | Clean URLs                   |
| Media type       | `Accept: application/json;v=1` | Strict REST purists          |
| Package          | `Asp.Versioning.Mvc`            | Controllers                  |
| Deprecation      | `[ApiVersion("1.0", Deprecated = true)]` | Sunsetting old versions |
