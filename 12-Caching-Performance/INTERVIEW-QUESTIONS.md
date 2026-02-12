# Caching & Performance — Interview Questions

## Caching Fundamentals

**Q: What is the difference between In-Memory cache and Distributed cache?**
> In-Memory (`IMemoryCache`): stored in the application's memory, per-server, fastest access, lost on restart. Distributed (Redis, `IDistributedCache`): shared across servers, survives restarts, slightly slower (network hop). Use in-memory for single-server apps, distributed for scaled-out deployments.

**Q: What is a cache stampede and how do you prevent it?**
> When a popular cache entry expires, many concurrent requests hit the database simultaneously. Prevention: use `GetOrCreateAsync` (only one thread fetches), lock with `SemaphoreSlim`, or use early expiration (refresh before it expires). Redis supports atomic `SET IF NOT EXISTS` for distributed locks.

**Q: Explain absolute vs sliding expiration.**
> Absolute: entry expires at a fixed time regardless of usage (good for data freshness). Sliding: entry expires after a period of no access, resets on each read (good for frequently accessed data). Combine both: sliding within an absolute max to prevent indefinite caching.

## Redis

**Q: Why use Redis for caching?**
> Fast (in-memory, 100K+ ops/sec), shared across server instances, supports data structures (strings, lists, sets, sorted sets), pub/sub for cache invalidation, persistence options, built-in expiration. It's the standard for distributed caching in .NET.

**Q: How do you invalidate cache across multiple servers?**
> With in-memory cache, each server has its own copy — they go stale. Solutions: Redis pub/sub (publish invalidation message, all servers listen and remove), Output Cache tags (`EvictByTagAsync`), or use Redis as the sole cache (always consistent).

## Response & Output Caching

**Q: What is the difference between Response Caching and Output Caching?**
> Response Caching adds `Cache-Control` HTTP headers — the browser/CDN decides whether to cache. Output Caching (.NET 7+) caches on the server side with programmatic invalidation via tags. Output Caching gives you more control (tag-based eviction, server-side logic).

**Q: When does Response Caching NOT work?**
> When: the response has `Set-Cookie` headers, the request has `Authorization` header, the method isn't GET/HEAD, `Cache-Control: no-store` is set. It's designed for public, non-personalized content only.

## EF Core Performance

**Q: What is the N+1 query problem and how do you fix it?**
> Loading a list (1 query) then lazy-loading related data for each item (N queries). Fix: `Include()` for eager loading (1 JOIN query), `Select()` for projection (1 optimized query), `AsSplitQuery()` (2 separate queries). Always check generated SQL with `ToQueryString()`.

**Q: What is the difference between Lazy Loading and Eager Loading?**
> Eager Loading (`Include`): loads related data upfront in the initial query. Lazy Loading: loads related data on first access (transparent, but causes N+1). Explicit Loading: manually load related data with `Entry().Collection().LoadAsync()`. Eager or Projection is preferred for APIs.

**Q: What is `AsSplitQuery` and when should you use it?**
> Splits a query with multiple `Include()` calls into separate SQL queries instead of one big JOIN. Use when JOINs cause cartesian explosion (many-to-many, multiple collections). Trade-off: multiple round trips vs one large query.

## Compression

**Q: What is the difference between Gzip and Brotli compression?**
> Both compress HTTP responses. Brotli achieves 15-25% better compression ratios but is slower to compress. Gzip has wider browser support and is faster. Best practice: offer both — the browser chooses via `Accept-Encoding` header. Enable with `AddResponseCompression()`.

**Q: Should you compress responses over HTTPS?**
> There's a theoretical risk (BREACH attack) where compression over HTTPS can leak information. In practice, enable it for APIs returning JSON (not user-secret-containing pages). ASP.NET Core disables HTTPS compression by default — set `EnableForHttps = true` explicitly.

## General

**Q: What caching strategy would you use for a high-traffic product catalog?**
> Multi-layer: Output Cache with tags for product listing pages (invalidate on product update). Redis for individual product data (share across servers). In-memory for rarely-changing data (categories). CDN for static assets. Cache-aside pattern: check cache → miss → load from DB → store in cache.
