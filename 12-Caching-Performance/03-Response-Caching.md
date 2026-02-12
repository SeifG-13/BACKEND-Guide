# Response Caching

## What Is Response Caching?

Response caching stores **entire HTTP responses** so subsequent identical requests can be served without re-executing the action. It uses standard HTTP cache headers (`Cache-Control`, `ETag`, `Expires`) to tell browsers and proxies to cache responses.

```
Without Response Caching:
  GET /api/products → Execute action → Query DB → Serialize → 200 OK (50ms)
  GET /api/products → Execute action → Query DB → Serialize → 200 OK (50ms)
  GET /api/products → Execute action → Query DB → Serialize → 200 OK (50ms)

With Response Caching:
  GET /api/products → Execute action → Query DB → 200 OK (50ms) + Cache-Control header
  GET /api/products → Served from cache → 200 OK (1ms)
  GET /api/products → Served from cache → 200 OK (1ms)
```

---

## How It Works

```
                    Cache-Control: public, max-age=60
Client ←────────────────────────────────────────────── Server
  │                                                       │
  │  Next request within 60 seconds:                     │
  │  Browser serves from local cache (no request sent)   │
  │                                                       │
  │  Or with Response Caching Middleware:                 │
  │  ────── GET /api/products ──────→                    │
  │  ←───── Cached response (middleware) ──              │
  │         (action not executed)                         │
```

Two levels of caching:
1. **Client-side**: Browser caches the response locally (via `Cache-Control` headers)
2. **Server-side**: Response Caching Middleware stores responses in memory

---

## Setup

```csharp
// Program.cs

// Add services
builder.Services.AddResponseCaching();

// Add middleware (before UseEndpoints, after UseCors)
app.UseCors();
app.UseResponseCaching();
app.UseAuthorization();
```

---

## Using [ResponseCache] Attribute

### On Actions

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    // Cache for 60 seconds
    [HttpGet]
    [ResponseCache(Duration = 60)]
    public async Task<IActionResult> GetAll()
    {
        var products = await _productService.GetAllAsync();
        return Ok(products);
    }

    // Cache for 5 minutes, vary by query parameter
    [HttpGet("search")]
    [ResponseCache(Duration = 300, VaryByQueryKeys = ["q", "category"])]
    public async Task<IActionResult> Search(string q, string? category)
    {
        var results = await _productService.SearchAsync(q, category);
        return Ok(results);
    }

    // No caching for this action
    [HttpGet("{id}")]
    [ResponseCache(NoStore = true)]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        return Ok(product);
    }
}
```

### On Controllers

```csharp
[ResponseCache(Duration = 120)]    // All actions cached for 2 minutes
[ApiController]
[Route("api/[controller]")]
public class CategoriesController : ControllerBase
{
    [HttpGet]                      // Cached (inherits from controller)
    public IActionResult GetAll() => Ok();

    [HttpPost]
    [ResponseCache(NoStore = true)]  // Override: no caching for writes
    public IActionResult Create() => Ok();
}
```

---

## Cache-Control Headers

The `[ResponseCache]` attribute sets HTTP cache headers:

```csharp
// Duration = 60
// → Cache-Control: public, max-age=60

// Duration = 60, Location = ResponseCacheLocation.Client
// → Cache-Control: private, max-age=60

// Duration = 60, Location = ResponseCacheLocation.None
// → Cache-Control: no-cache, max-age=60

// NoStore = true
// → Cache-Control: no-store
```

| Parameter              | Effect                                              |
|-----------------------|-----------------------------------------------------|
| `Duration`             | `max-age` in seconds                               |
| `Location.Any`         | `public` — browser + proxy can cache (default)     |
| `Location.Client`      | `private` — only browser can cache                 |
| `Location.None`        | `no-cache` — must revalidate each time             |
| `NoStore = true`       | `no-store` — never cache                           |
| `VaryByHeader`         | Different cache per header value                   |
| `VaryByQueryKeys`      | Different cache per query string combination       |

---

## Cache Profiles

Define reusable cache configurations:

```csharp
// Program.cs
builder.Services.AddControllers(options =>
{
    options.CacheProfiles.Add("Default", new CacheProfile
    {
        Duration = 60,
        Location = ResponseCacheLocation.Any
    });

    options.CacheProfiles.Add("LongCache", new CacheProfile
    {
        Duration = 3600,  // 1 hour
        Location = ResponseCacheLocation.Any
    });

    options.CacheProfiles.Add("NoCache", new CacheProfile
    {
        NoStore = true,
        Location = ResponseCacheLocation.None
    });
});
```

```csharp
[HttpGet]
[ResponseCache(CacheProfileName = "Default")]
public IActionResult GetAll() => Ok();

[HttpGet("static-data")]
[ResponseCache(CacheProfileName = "LongCache")]
public IActionResult GetStaticData() => Ok();

[HttpGet("sensitive")]
[ResponseCache(CacheProfileName = "NoCache")]
public IActionResult GetSensitive() => Ok();
```

---

## VaryBy — Different Cache Per Context

```csharp
// Different cache for each query string combination
[ResponseCache(Duration = 60, VaryByQueryKeys = ["page", "pageSize", "sort"])]
[HttpGet]
public IActionResult GetPaged(int page = 1, int pageSize = 10, string? sort = null)
    => Ok();

// Different cache per Accept-Language header
[ResponseCache(Duration = 300, VaryByHeader = "Accept-Language")]
[HttpGet]
public IActionResult GetLocalized() => Ok();
```

---

## ETag-Based Caching

ETags let the server tell the client "the data hasn't changed — use your cached copy":

```csharp
[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id)
{
    var product = await _productService.GetByIdAsync(id);
    if (product is null) return NotFound();

    // Generate ETag from data hash
    var json = JsonSerializer.Serialize(product);
    var etag = $"\"{Convert.ToBase64String(MD5.HashData(Encoding.UTF8.GetBytes(json)))}\"";

    // Check if client has current version
    if (Request.Headers.IfNoneMatch == etag)
        return StatusCode(StatusCodes.Status304NotModified);

    Response.Headers.ETag = etag;
    Response.Headers.CacheControl = "private, max-age=0";

    return Ok(product);
}
```

```
First request:
  GET /api/products/1
  → 200 OK + ETag: "abc123"

Second request:
  GET /api/products/1
  If-None-Match: "abc123"
  → 304 Not Modified (no body sent — saves bandwidth)
```

---

## Important Limitations

```
Response Caching does NOT work when:
  ✗ Request has Authorization header (authenticated requests)
  ✗ Response has Set-Cookie header
  ✗ Request method is not GET or HEAD
  ✗ Response status is not 200
  ✗ Cache-Control contains no-store or no-cache

→ For authenticated APIs, use application-level caching (IMemoryCache, Redis) instead
→ Response caching is best for public, read-only endpoints
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Response caching           | Cache entire HTTP responses                      |
| `[ResponseCache]`          | Attribute to set cache headers                   |
| `Cache-Control`            | HTTP header controlling cache behavior           |
| `max-age`                  | How long the response is valid (seconds)         |
| `public` / `private`       | Who can cache (proxy + browser vs browser only)  |
| `no-store`                 | Never cache this response                        |
| `VaryByQueryKeys`          | Separate cache per query string                  |
| ETag                       | Content hash for conditional requests            |
| 304 Not Modified           | "Use your cached copy" (saves bandwidth)         |
| Cache profiles             | Reusable cache configurations                    |
| Doesn't work with auth     | Use IMemoryCache/Redis for authenticated data    |
