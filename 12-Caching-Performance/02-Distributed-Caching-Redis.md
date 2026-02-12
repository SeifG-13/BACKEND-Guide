# Distributed Caching (Redis)

## What Is Distributed Caching?

A distributed cache lives **outside your application** on a shared server (like Redis). All application instances read and write to the same cache, so data is consistent across servers.

```
In-Memory Cache (per server):
  Server 1: cache = { "products": [...] }
  Server 2: cache = { }  ← doesn't have it!
  Server 3: cache = { "products": [stale data] }

Distributed Cache (shared):
  Server 1 ──┐
  Server 2 ──┼──→ Redis: { "products": [...] }
  Server 3 ──┘
  All servers share the same cache
```

---

## Why Redis?

| Feature           | In-Memory Cache      | Redis                         |
|------------------|----------------------|-------------------------------|
| Speed             | Fastest (~ns)       | Very fast (~1ms network)      |
| Shared            | No (per process)    | Yes (all servers)             |
| Survives restart  | No                  | Yes (persisted)               |
| Data structures   | Key-value only      | Strings, lists, sets, hashes  |
| Size limit        | Server RAM          | Redis server RAM              |
| Pub/Sub           | No                  | Yes                           |

---

## Setup

### Install Packages

```bash
# For IDistributedCache with Redis
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis

# For direct Redis access (advanced)
dotnet add package StackExchange.Redis
```

### Configuration

```json
// appsettings.json
{
  "Redis": {
    "ConnectionString": "localhost:6379",
    "InstanceName": "MyApp_"
  }
}
```

### Register in Program.cs

```csharp
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration["Redis:ConnectionString"];
    options.InstanceName = builder.Configuration["Redis:InstanceName"];
});
```

---

## IDistributedCache (Standard Interface)

ASP.NET Core provides `IDistributedCache` — works with Redis, SQL Server, or NCache:

```csharp
public class ProductService
{
    private readonly AppDbContext _context;
    private readonly IDistributedCache _cache;

    public ProductService(AppDbContext context, IDistributedCache cache)
    {
        _context = context;
        _cache = cache;
    }

    public async Task<List<ProductDto>> GetAllAsync()
    {
        var cacheKey = "products_all";

        // Try cache first
        var cached = await _cache.GetStringAsync(cacheKey);
        if (cached is not null)
            return JsonSerializer.Deserialize<List<ProductDto>>(cached)!;

        // Fetch from database
        var products = await _context.Products
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .ToListAsync();

        // Store in cache
        await _cache.SetStringAsync(cacheKey,
            JsonSerializer.Serialize(products),
            new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10),
                SlidingExpiration = TimeSpan.FromMinutes(2)
            });

        return products;
    }

    public async Task<ProductDto?> GetByIdAsync(int id)
    {
        var cacheKey = $"product_{id}";
        var cached = await _cache.GetStringAsync(cacheKey);

        if (cached is not null)
            return JsonSerializer.Deserialize<ProductDto>(cached);

        var product = await _context.Products
            .Where(p => p.Id == id)
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .FirstOrDefaultAsync();

        if (product is not null)
        {
            await _cache.SetStringAsync(cacheKey,
                JsonSerializer.Serialize(product),
                new DistributedCacheEntryOptions
                {
                    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
                });
        }

        return product;
    }
}
```

---

## Cache Helper Extension

Reduce boilerplate with a helper:

```csharp
public static class DistributedCacheExtensions
{
    public static async Task<T?> GetOrSetAsync<T>(
        this IDistributedCache cache,
        string key,
        Func<Task<T>> factory,
        TimeSpan? absoluteExpiration = null,
        TimeSpan? slidingExpiration = null)
    {
        var cached = await cache.GetStringAsync(key);

        if (cached is not null)
            return JsonSerializer.Deserialize<T>(cached);

        var data = await factory();

        if (data is not null)
        {
            await cache.SetStringAsync(key,
                JsonSerializer.Serialize(data),
                new DistributedCacheEntryOptions
                {
                    AbsoluteExpirationRelativeToNow = absoluteExpiration ?? TimeSpan.FromMinutes(10),
                    SlidingExpiration = slidingExpiration
                });
        }

        return data;
    }
}
```

```csharp
// Usage — clean and simple
public async Task<List<ProductDto>> GetAllAsync()
{
    return await _cache.GetOrSetAsync(
        "products_all",
        async () => await _context.Products
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .ToListAsync(),
        absoluteExpiration: TimeSpan.FromMinutes(10)
    ) ?? [];
}
```

---

## Cache Invalidation

```csharp
public async Task<Product> CreateAsync(CreateProductDto dto)
{
    var product = new Product { Name = dto.Name, Price = dto.Price };
    _context.Products.Add(product);
    await _context.SaveChangesAsync();

    // Invalidate
    await _cache.RemoveAsync("products_all");

    return product;
}

public async Task UpdateAsync(int id, UpdateProductDto dto)
{
    var product = await _context.Products.FindAsync(id)
        ?? throw new NotFoundException();

    product.Name = dto.Name;
    product.Price = dto.Price;
    await _context.SaveChangesAsync();

    // Invalidate both list and individual cache
    await _cache.RemoveAsync("products_all");
    await _cache.RemoveAsync($"product_{id}");
}
```

---

## Direct Redis Access (StackExchange.Redis)

For advanced features beyond `IDistributedCache`:

```csharp
// Register connection
builder.Services.AddSingleton<IConnectionMultiplexer>(
    ConnectionMultiplexer.Connect(builder.Configuration["Redis:ConnectionString"]!));

// Usage
public class RedisService
{
    private readonly IDatabase _db;

    public RedisService(IConnectionMultiplexer redis)
        => _db = redis.GetDatabase();

    // Simple key-value
    public async Task SetAsync(string key, string value, TimeSpan? expiry = null)
        => await _db.StringSetAsync(key, value, expiry);

    public async Task<string?> GetAsync(string key)
        => await _db.StringGetAsync(key);

    // Counter (atomic increment)
    public async Task<long> IncrementAsync(string key)
        => await _db.StringIncrementAsync(key);

    // Hash (object fields)
    public async Task SetHashAsync(string key, Dictionary<string, string> fields)
    {
        var entries = fields.Select(f =>
            new HashEntry(f.Key, f.Value)).ToArray();
        await _db.HashSetAsync(key, entries);
    }

    public async Task<Dictionary<string, string>> GetHashAsync(string key)
    {
        var entries = await _db.HashGetAllAsync(key);
        return entries.ToDictionary(
            e => e.Name.ToString(),
            e => e.Value.ToString());
    }

    // Set (unique values)
    public async Task AddToSetAsync(string key, string value)
        => await _db.SetAddAsync(key, value);

    public async Task<bool> IsInSetAsync(string key, string value)
        => await _db.SetContainsAsync(key, value);

    // Sorted set (leaderboard)
    public async Task AddToSortedSetAsync(string key, string member, double score)
        => await _db.SortedSetAddAsync(key, member, score);

    public async Task<SortedSetEntry[]> GetTopAsync(string key, int count)
        => await _db.SortedSetRangeByRankWithScoresAsync(key, 0, count - 1, Order.Descending);

    // Key expiry
    public async Task<bool> KeyExistsAsync(string key)
        => await _db.KeyExistsAsync(key);

    public async Task DeleteAsync(string key)
        => await _db.KeyDeleteAsync(key);
}
```

---

## Redis Pub/Sub for Cache Invalidation

Notify all servers when cache should be cleared:

```csharp
public class RedisCacheInvalidator
{
    private readonly ISubscriber _subscriber;
    private readonly IMemoryCache _localCache;

    public RedisCacheInvalidator(
        IConnectionMultiplexer redis,
        IMemoryCache localCache)
    {
        _subscriber = redis.GetSubscriber();
        _localCache = localCache;

        // Subscribe to invalidation messages
        _subscriber.Subscribe(
            RedisChannel.Literal("cache_invalidation"),
            (channel, message) =>
            {
                _localCache.Remove(message.ToString());
            });
    }

    public async Task InvalidateAsync(string cacheKey)
    {
        // Notify all servers to clear this key
        await _subscriber.PublishAsync(
            RedisChannel.Literal("cache_invalidation"),
            cacheKey);
    }
}
```

---

## Caching Patterns

| Pattern            | Description                                            |
|-------------------|--------------------------------------------------------|
| Cache-Aside        | App checks cache → miss → load from DB → store in cache |
| Write-Through      | Write to cache AND DB simultaneously                   |
| Write-Behind       | Write to cache, async write to DB later                |
| Cache Stampede     | Many requests miss cache at same time → all hit DB     |

### Preventing Cache Stampede

```csharp
private static readonly SemaphoreSlim _lock = new(1, 1);

public async Task<List<ProductDto>> GetAllAsync()
{
    var cached = await _cache.GetStringAsync("products_all");
    if (cached is not null)
        return JsonSerializer.Deserialize<List<ProductDto>>(cached)!;

    // Only one request fetches from DB
    await _lock.WaitAsync();
    try
    {
        // Double-check after acquiring lock
        cached = await _cache.GetStringAsync("products_all");
        if (cached is not null)
            return JsonSerializer.Deserialize<List<ProductDto>>(cached)!;

        var products = await _context.Products
            .Select(p => new ProductDto(p.Id, p.Name, p.Price))
            .ToListAsync();

        await _cache.SetStringAsync("products_all",
            JsonSerializer.Serialize(products),
            new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10)
            });

        return products;
    }
    finally
    {
        _lock.Release();
    }
}
```

---

## Summary

| Concept                      | Description                                    |
|-----------------------------|------------------------------------------------|
| `IDistributedCache`          | Standard interface for distributed caching    |
| Redis                        | In-memory data store used as cache            |
| `GetStringAsync` / `SetStringAsync` | Read/write string values              |
| `RemoveAsync`                | Invalidate a cache entry                      |
| `StackExchange.Redis`        | Direct Redis access (hashes, sets, pub/sub)   |
| Cache-Aside                  | Most common pattern: check → miss → load → store |
| Cache stampede               | Prevent with locking (SemaphoreSlim)          |
| Pub/Sub                      | Notify all servers of cache invalidation      |
| Serialization                | JSON serialize objects for Redis storage      |
| Use when                     | Multi-server, data survives restarts          |
