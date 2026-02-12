# Output Caching (.NET 7+)

## What Is Output Caching?

Output caching is the **modern replacement for Response Caching** introduced in .NET 7. It caches HTTP responses on the server side with much more control — it works with authenticated requests, supports tag-based invalidation, and is more flexible.

```
Response Caching:
  ✗ Doesn't work with Authorization header
  ✗ No server-side invalidation
  ✗ Limited control

Output Caching (.NET 7+):
  ✓ Works with authenticated requests
  ✓ Tag-based invalidation (evict groups of cached responses)
  ✓ Custom policies
  ✓ Server-side cache store (in-memory or Redis)
```

---

## Setup

```csharp
// Program.cs
builder.Services.AddOutputCache(options =>
{
    // Default: cache all GET/HEAD responses for 60 seconds
    options.AddBasePolicy(builder => builder.Expire(TimeSpan.FromSeconds(60)));
});

var app = builder.Build();

app.UseOutputCache();  // Add after UseRouting, before UseEndpoints
```

---

## Basic Usage

### Minimal APIs

```csharp
// Cache this endpoint
app.MapGet("/api/products", async (AppDbContext db) =>
{
    return await db.Products.ToListAsync();
})
.CacheOutput();

// Cache with custom duration
app.MapGet("/api/categories", async (AppDbContext db) =>
{
    return await db.Categories.ToListAsync();
})
.CacheOutput(policy => policy.Expire(TimeSpan.FromMinutes(10)));

// No caching
app.MapPost("/api/products", async (Product p, AppDbContext db) =>
{
    db.Products.Add(p);
    await db.SaveChangesAsync();
    return Results.Created($"/api/products/{p.Id}", p);
})
.CacheOutput(policy => policy.NoCache());
```

### Controllers

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [OutputCache(Duration = 60)]
    public async Task<IActionResult> GetAll()
    {
        var products = await _productService.GetAllAsync();
        return Ok(products);
    }

    [HttpGet("{id}")]
    [OutputCache(Duration = 30)]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        return product is null ? NotFound() : Ok(product);
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductDto dto)
    {
        // POST/PUT/DELETE are never cached by default
        var product = await _productService.CreateAsync(dto);
        return Ok(product);
    }
}
```

---

## VaryBy — Different Cache Per Context

```csharp
// Vary by query string
app.MapGet("/api/products", (int page, int size) => { })
    .CacheOutput(policy => policy
        .Expire(TimeSpan.FromMinutes(5))
        .SetVaryByQuery("page", "size", "sort"));

// Vary by header
app.MapGet("/api/localized", () => { })
    .CacheOutput(policy => policy
        .SetVaryByHeader("Accept-Language"));

// Vary by route value
app.MapGet("/api/products/{id}", (int id) => { })
    .CacheOutput(policy => policy
        .SetVaryByRouteValue("id"));
```

With controllers:

```csharp
[HttpGet]
[OutputCache(Duration = 60, VaryByQueryKeys = ["page", "size"])]
public IActionResult GetPaged(int page = 1, int size = 10) => Ok();

[HttpGet("{id}")]
[OutputCache(Duration = 30, VaryByRouteValueNames = ["id"])]
public IActionResult GetById(int id) => Ok();
```

---

## Tag-Based Invalidation

The killer feature of output caching — invalidate groups of cached responses by tag:

```csharp
// Tag cached responses
app.MapGet("/api/products", async (AppDbContext db) =>
{
    return await db.Products.ToListAsync();
})
.CacheOutput(policy => policy
    .Expire(TimeSpan.FromMinutes(10))
    .Tag("products"));                    // Tag this cache entry

app.MapGet("/api/products/{id}", async (int id, AppDbContext db) =>
{
    return await db.Products.FindAsync(id);
})
.CacheOutput(policy => policy
    .Expire(TimeSpan.FromMinutes(5))
    .Tag("products"));                    // Same tag

// Invalidate all "products" caches when data changes
app.MapPost("/api/products", async (
    Product product,
    AppDbContext db,
    IOutputCacheStore cacheStore) =>
{
    db.Products.Add(product);
    await db.SaveChangesAsync();

    // Evict ALL cached responses tagged "products"
    await cacheStore.EvictByTagAsync("products", default);

    return Results.Created($"/api/products/{product.Id}", product);
});
```

With controllers:

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IOutputCacheStore _cacheStore;
    private readonly IProductService _productService;

    public ProductsController(
        IOutputCacheStore cacheStore,
        IProductService productService)
    {
        _cacheStore = cacheStore;
        _productService = productService;
    }

    [HttpGet]
    [OutputCache(Duration = 600, Tags = ["products"])]
    public async Task<IActionResult> GetAll()
        => Ok(await _productService.GetAllAsync());

    [HttpGet("{id}")]
    [OutputCache(Duration = 300, Tags = ["products"])]
    public async Task<IActionResult> GetById(int id)
        => Ok(await _productService.GetByIdAsync(id));

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductDto dto)
    {
        var product = await _productService.CreateAsync(dto);

        // Invalidate all product caches
        await _cacheStore.EvictByTagAsync("products", default);

        return Ok(product);
    }

    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, UpdateProductDto dto)
    {
        await _productService.UpdateAsync(id, dto);
        await _cacheStore.EvictByTagAsync("products", default);
        return Ok();
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        await _productService.DeleteAsync(id);
        await _cacheStore.EvictByTagAsync("products", default);
        return NoContent();
    }
}
```

---

## Named Policies

Define reusable cache policies:

```csharp
builder.Services.AddOutputCache(options =>
{
    // Default policy
    options.AddBasePolicy(policy => policy
        .Expire(TimeSpan.FromSeconds(30)));

    // Named policies
    options.AddPolicy("ShortCache", policy => policy
        .Expire(TimeSpan.FromSeconds(10)));

    options.AddPolicy("LongCache", policy => policy
        .Expire(TimeSpan.FromHours(1))
        .Tag("long-cache"));

    options.AddPolicy("ByUser", policy => policy
        .SetVaryByHeader("Authorization")
        .Expire(TimeSpan.FromMinutes(5)));

    options.AddPolicy("ProductsCache", policy => policy
        .Expire(TimeSpan.FromMinutes(10))
        .Tag("products")
        .SetVaryByQuery("page", "size", "category"));
});
```

```csharp
// Use named policy
app.MapGet("/api/products", GetProducts)
    .CacheOutput("ProductsCache");

[HttpGet]
[OutputCache(PolicyName = "LongCache")]
public IActionResult GetStaticData() => Ok();
```

---

## Custom Cache Policy

```csharp
public class AuthenticatedCachePolicy : IOutputCachePolicy
{
    public ValueTask CacheRequestAsync(
        OutputCacheContext context, CancellationToken ct)
    {
        // Only cache GET requests
        var request = context.HttpContext.Request;
        context.EnableOutputCaching = request.Method == "GET";
        context.AllowCacheLookup = true;
        context.AllowCacheStorage = true;
        context.AllowLocking = true;

        return ValueTask.CompletedTask;
    }

    public ValueTask ServeFromCacheAsync(
        OutputCacheContext context, CancellationToken ct)
    {
        return ValueTask.CompletedTask;
    }

    public ValueTask ServeResponseAsync(
        OutputCacheContext context, CancellationToken ct)
    {
        context.AllowCacheStorage = true;

        // Set expiration
        context.ResponseExpirationTimeSpan = TimeSpan.FromMinutes(5);

        // Add tags for invalidation
        context.Tags.Add("api-data");

        return ValueTask.CompletedTask;
    }
}

// Register
builder.Services.AddOutputCache(options =>
{
    options.AddPolicy("AuthCache", new AuthenticatedCachePolicy());
});
```

---

## Output Cache with Redis (.NET 8+)

For multi-server deployments, use Redis as the cache store:

```bash
dotnet add package Microsoft.AspNetCore.OutputCaching.StackExchangeRedis
```

```csharp
builder.Services.AddStackExchangeRedisOutputCache(options =>
{
    options.Configuration = builder.Configuration["Redis:ConnectionString"];
    options.InstanceName = "OutputCache_";
});

builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(policy => policy.Expire(TimeSpan.FromMinutes(5)));
});
```

---

## Output Cache vs Response Cache

| Feature                  | Response Cache         | Output Cache (.NET 7+)    |
|-------------------------|------------------------|---------------------------|
| Server-side storage      | Yes (limited)         | Yes (full control)        |
| Works with auth          | No                    | Yes                       |
| Tag invalidation         | No                    | Yes                       |
| Custom policies          | No                    | Yes                       |
| VaryBy support           | Query, Header         | Query, Header, Route, Custom |
| Redis backing store      | No                    | Yes (.NET 8+)             |
| Cache-Control headers    | Sets automatically    | Sets automatically        |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Output caching             | Server-side HTTP response caching (.NET 7+)      |
| `AddOutputCache()`         | Register output caching services                 |
| `CacheOutput()`            | Enable caching on minimal API endpoint           |
| `[OutputCache]`            | Enable caching on controller action              |
| `Tag()`                    | Group cached responses for bulk invalidation     |
| `EvictByTagAsync()`        | Invalidate all responses with a specific tag     |
| Named policies             | Reusable cache configurations                    |
| VaryBy                     | Different cache per query/header/route           |
| Redis store                | Shared output cache across servers (.NET 8+)     |
| Replaces Response Cache    | More powerful, works with auth                   |
