# In-Memory Caching

## What Is In-Memory Caching?

In-memory caching stores data **in the application's memory (RAM)** so you don't have to recompute or re-fetch it from the database on every request. It's the fastest caching option because there's no network call — just a dictionary lookup.

```
Without Caching:
  Request 1 → Query Database (50ms) → Return data
  Request 2 → Query Database (50ms) → Return data
  Request 3 → Query Database (50ms) → Return data
  Total: 150ms for 3 requests

With In-Memory Cache:
  Request 1 → Query Database (50ms) → Store in cache → Return data
  Request 2 → Read from cache (0.01ms) → Return data
  Request 3 → Read from cache (0.01ms) → Return data
  Total: ~50ms for 3 requests
```

---

## Setup

```csharp
// Program.cs
builder.Services.AddMemoryCache();
```

That's it. `IMemoryCache` is now available for injection.

---

## Basic Usage

```csharp
public class ProductService
{
    private readonly AppDbContext _context;
    private readonly IMemoryCache _cache;

    public ProductService(AppDbContext context, IMemoryCache cache)
    {
        _context = context;
        _cache = cache;
    }

    public async Task<List<ProductDto>> GetAllAsync()
    {
        var cacheKey = "products_all";

        // Try to get from cache first
        if (_cache.TryGetValue(cacheKey, out List<ProductDto>? products))
            return products!;

        // Not in cache — fetch from database
        products = await _context.Products
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .ToListAsync();

        // Store in cache with expiration
        _cache.Set(cacheKey, products, TimeSpan.FromMinutes(10));

        return products;
    }
}
```

---

## GetOrCreate (Recommended Pattern)

Combines the check-and-set into a single call:

```csharp
public async Task<List<ProductDto>> GetAllAsync()
{
    return await _cache.GetOrCreateAsync("products_all", async entry =>
    {
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10);
        entry.SlidingExpiration = TimeSpan.FromMinutes(2);

        return await _context.Products
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .ToListAsync();
    }) ?? [];
}

public async Task<ProductDto?> GetByIdAsync(int id)
{
    return await _cache.GetOrCreateAsync($"product_{id}", async entry =>
    {
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);

        return await _context.Products
            .Where(p => p.Id == id)
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .FirstOrDefaultAsync();
    });
}
```

---

## Cache Expiration Strategies

```csharp
_cache.Set("key", data, new MemoryCacheEntryOptions
{
    // Absolute: expires after X time regardless of access
    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30),

    // Sliding: expires after X time of NO access
    // Resets every time the item is read
    SlidingExpiration = TimeSpan.FromMinutes(5),

    // Both: sliding resets on access, but absolute is the hard limit
    // "Cache for up to 30 min, but expire after 5 min of no access"

    // Priority: what to evict first under memory pressure
    Priority = CacheItemPriority.Normal,

    // Size: for memory-limited caches
    Size = 1
});
```

| Strategy           | Behavior                                         | Use When                          |
|-------------------|--------------------------------------------------|-----------------------------------|
| Absolute           | Expires at a fixed time                         | Data changes on a schedule        |
| Sliding            | Expires after period of inactivity              | Frequently accessed data          |
| Both               | Sliding with an absolute cap                    | Most common — best of both worlds |
| Never expire       | Stays until evicted by memory pressure          | Static/config data                |

---

## Cache Invalidation

When data changes, remove the stale cache:

```csharp
public class ProductService
{
    private readonly AppDbContext _context;
    private readonly IMemoryCache _cache;
    private const string AllProductsKey = "products_all";

    public async Task<Product> CreateAsync(CreateProductDto dto)
    {
        var product = new Product { Name = dto.Name, Price = dto.Price };
        _context.Products.Add(product);
        await _context.SaveChangesAsync();

        // Invalidate the cache — next read will re-fetch
        _cache.Remove(AllProductsKey);
        _cache.Remove($"product_{product.Id}");

        return product;
    }

    public async Task UpdateAsync(int id, UpdateProductDto dto)
    {
        var product = await _context.Products.FindAsync(id)
            ?? throw new NotFoundException("Product not found");

        product.Name = dto.Name;
        product.Price = dto.Price;
        await _context.SaveChangesAsync();

        // Invalidate related caches
        _cache.Remove(AllProductsKey);
        _cache.Remove($"product_{id}");
    }

    public async Task DeleteAsync(int id)
    {
        var product = await _context.Products.FindAsync(id)
            ?? throw new NotFoundException("Product not found");

        _context.Products.Remove(product);
        await _context.SaveChangesAsync();

        _cache.Remove(AllProductsKey);
        _cache.Remove($"product_{id}");
    }
}
```

---

## Cache Key Patterns

```csharp
// Static keys
private const string AllProductsKey = "products_all";
private const string CategoriesKey = "categories_all";

// Dynamic keys with parameters
private static string ProductKey(int id) => $"product_{id}";
private static string UserProductsKey(string userId) => $"products_user_{userId}";
private static string PagedKey(int page, int size) => $"products_page_{page}_size_{size}";
private static string FilteredKey(string? category, decimal? minPrice)
    => $"products_cat_{category ?? "all"}_min_{minPrice ?? 0}";
```

---

## Eviction Callbacks

Run code when a cache entry is removed:

```csharp
var options = new MemoryCacheEntryOptions()
    .SetAbsoluteExpiration(TimeSpan.FromMinutes(10))
    .RegisterPostEvictionCallback((key, value, reason, state) =>
    {
        var logger = (ILogger)state!;
        logger.LogInformation(
            "Cache entry '{Key}' was evicted. Reason: {Reason}",
            key, reason);
    }, _logger);

_cache.Set("products_all", products, options);
```

Eviction reasons: `Expired`, `Removed` (manual), `Replaced`, `Capacity` (memory pressure).

---

## Memory Limits

```csharp
builder.Services.AddMemoryCache(options =>
{
    options.SizeLimit = 1000;  // Max 1000 "units" in cache
});

// Each entry must declare its size
_cache.Set("key", data, new MemoryCacheEntryOptions
{
    Size = 1,  // This entry counts as 1 unit
    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)
});
```

---

## When to Use In-Memory Cache

```
Good for:
  ✓ Single-server applications
  ✓ Data that doesn't change often (categories, settings, lookup tables)
  ✓ Computed results that are expensive to recalculate
  ✓ Session-like data on a single instance

Not good for:
  ✗ Multi-server deployments (each server has its own cache)
  ✗ Large datasets (eats RAM)
  ✗ Data that needs to survive app restarts
  ✗ Data that must be consistent across instances
  → Use Distributed Cache (Redis) instead
```

---

## Summary

| Concept                        | Description                                    |
|-------------------------------|------------------------------------------------|
| `IMemoryCache`                 | In-process dictionary-based cache             |
| `AddMemoryCache()`             | Registers the cache service                   |
| `GetOrCreateAsync()`           | Get from cache or create if missing           |
| `TryGetValue()` / `Set()`     | Manual check and store                        |
| `Remove()`                     | Invalidate a cache entry                      |
| Absolute expiration            | Fixed TTL regardless of access                |
| Sliding expiration             | Resets on each access                         |
| Cache invalidation             | Remove stale data when source changes         |
| `SizeLimit`                    | Cap total cache entries                       |
| Single-server only             | Use Redis for multi-server                    |
