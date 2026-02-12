# Caching & Performance — Quick Revision Cheat Sheet

## In-Memory Caching
```csharp
builder.Services.AddMemoryCache();

// Get or create
var product = await _cache.GetOrCreateAsync($"product:{id}", async entry => {
    entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5);
    entry.SlidingExpiration = TimeSpan.FromMinutes(1);
    return await _db.Products.FindAsync(id);
});

// Manual
_cache.Set("key", value, TimeSpan.FromMinutes(5));
_cache.TryGetValue("key", out var cached);
_cache.Remove("key");                              // Invalidate

// ⚠ Per-server only — each instance has its own cache
```

## Distributed Caching (Redis)
```csharp
builder.Services.AddStackExchangeRedisCache(o => {
    o.Configuration = "localhost:6379";
    o.InstanceName = "myapp:";
});

// IDistributedCache (string-based)
await _cache.SetStringAsync("key", JsonSerializer.Serialize(data),
    new DistributedCacheEntryOptions { AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10) });
var json = await _cache.GetStringAsync("key");

// Direct Redis (IConnectionMultiplexer) for advanced ops
var db = _redis.GetDatabase();
await db.StringSetAsync("key", "value");
await db.KeyDeleteAsync("key");
```

## Response Caching
```csharp
builder.Services.AddResponseCaching();
app.UseResponseCaching();

[ResponseCache(Duration = 60, VaryByQueryKeys = new[] { "page" })]
// Adds Cache-Control header → browser/CDN caches the response
// Only works for GET/HEAD, non-authenticated, no Set-Cookie
```

## Output Caching (.NET 7+)
```csharp
builder.Services.AddOutputCache(o => {
    o.AddPolicy("products", p => p.Expire(TimeSpan.FromMinutes(5)).Tag("products"));
});
app.UseOutputCache();

[OutputCache(PolicyName = "products")]

// Tag-based invalidation
await _outputCache.EvictByTagAsync("products", ct);   // Invalidate all with this tag
```

## Compression (Gzip/Brotli)
```csharp
builder.Services.AddResponseCompression(o => {
    o.EnableForHttps = true;
    o.Providers.Add<BrotliCompressionProvider>();       // Better ratio
    o.Providers.Add<GzipCompressionProvider>();         // Wider support
});
app.UseResponseCompression();                           // Before static files
```

## Lazy vs Eager Loading (EF Core)
```csharp
// Eager Loading — load upfront with Include
var orders = await _db.Orders.Include(o => o.Items).ThenInclude(i => i.Product).ToListAsync();

// Lazy Loading — loads on property access (causes N+1!)
// Requires: UseLazyLoadingProxies() + virtual navigation properties

// Projection — best performance
var dtos = await _db.Orders.Select(o => new { o.Id, o.Total }).ToListAsync();

// Split Query — separate SQL per Include (avoids cartesian explosion)
var orders = await _db.Orders.Include(o => o.Items).AsSplitQuery().ToListAsync();
```

## N+1 Problem
```
BAD:  1 query for orders + 1 query per order for items = N+1 queries
FIX:  .Include(o => o.Items)        → 1 query with JOIN
      .Select(o => new { ... })     → 1 optimized query
      .AsSplitQuery()               → 2 queries instead of N+1
```

## Cache Strategy Summary
```
In-Memory         → Single server, fast, simple, volatile
Redis              → Multi-server, shared, persistent, pub/sub
Response Cache     → HTTP Cache-Control headers (browser/CDN)
Output Cache       → Server-side response cache with tag invalidation
```

## Expiration Strategies
```
Absolute:   Expires after X minutes regardless of access
Sliding:    Expires after X minutes of no access (resets on each read)
Combined:   Sliding within an absolute max (prevent indefinite caching)
```
