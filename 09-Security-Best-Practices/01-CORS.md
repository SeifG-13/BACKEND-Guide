# CORS (Cross-Origin Resource Sharing)

## What Is CORS?

CORS is a browser security mechanism that controls which **origins** (domains) can call your API. By default, browsers block requests from a different origin than the server — CORS lets you explicitly allow them.

```
Same Origin:     https://myapp.com → https://myapp.com/api     ✅ Allowed
Cross Origin:    https://myapp.com → https://api.myapp.com     ❌ Blocked by default
With CORS:       https://myapp.com → https://api.myapp.com     ✅ Allowed (if configured)
```

### What Is an "Origin"?

An origin = **scheme + host + port**

```
https://example.com:443     ← Origin
  │       │          │
  scheme   host      port

Different origins:
  http://example.com   vs  https://example.com    (different scheme)
  https://example.com  vs  https://api.example.com (different host)
  https://example.com  vs  https://example.com:8080 (different port)
```

---

## How CORS Works

### Simple Requests

```
Browser → GET /api/products (Origin: https://myapp.com)
Server  → Response + Access-Control-Allow-Origin: https://myapp.com
Browser → ✅ Shows response to JavaScript
```

### Preflight Requests (Complex Requests)

For PUT, DELETE, custom headers, etc., the browser sends an OPTIONS request first:

```
Browser → OPTIONS /api/products (preflight check)
           Origin: https://myapp.com
           Access-Control-Request-Method: DELETE
           Access-Control-Request-Headers: Authorization

Server  → 204 No Content
           Access-Control-Allow-Origin: https://myapp.com
           Access-Control-Allow-Methods: GET, POST, PUT, DELETE
           Access-Control-Allow-Headers: Authorization, Content-Type

Browser → DELETE /api/products/1 (actual request)
Server  → 200 OK + Access-Control-Allow-Origin: https://myapp.com
Browser → ✅ Shows response
```

---

## CORS Configuration in ASP.NET Core

### Named Policy (Recommended)

```csharp
// Program.cs
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
    {
        policy.WithOrigins(
                "https://myapp.com",
                "https://www.myapp.com")
              .WithMethods("GET", "POST", "PUT", "DELETE", "PATCH")
              .WithHeaders("Authorization", "Content-Type", "X-Requested-With")
              .AllowCredentials()       // Allow cookies/auth headers
              .SetPreflightMaxAge(TimeSpan.FromMinutes(10));  // Cache preflight
    });
});

var app = builder.Build();

// Apply CORS middleware — MUST be before routing
app.UseCors("AllowFrontend");

app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

### Multiple Policies

```csharp
builder.Services.AddCors(options =>
{
    // Frontend app
    options.AddPolicy("Frontend", policy =>
        policy.WithOrigins("https://myapp.com")
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials());

    // Public API (read-only)
    options.AddPolicy("PublicApi", policy =>
        policy.AllowAnyOrigin()
              .WithMethods("GET")
              .WithHeaders("Content-Type"));

    // Partner integration
    options.AddPolicy("Partners", policy =>
        policy.WithOrigins(
                "https://partner1.com",
                "https://partner2.com")
              .AllowAnyMethod()
              .AllowAnyHeader());
});
```

```csharp
// Apply different policies to different controllers
[EnableCors("PublicApi")]
[ApiController]
[Route("api/public/products")]
public class PublicProductsController : ControllerBase { }

[EnableCors("Frontend")]
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase { }
```

### Default Policy

```csharp
builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy =>
        policy.WithOrigins("https://myapp.com")
              .AllowAnyMethod()
              .AllowAnyHeader());
});

// Apply default policy
app.UseCors();  // No policy name needed
```

---

## Per-Endpoint CORS

```csharp
// Enable CORS on a specific action
[EnableCors("PublicApi")]
[HttpGet]
public IActionResult GetAll() => Ok();

// Disable CORS on a specific action
[DisableCors]
[HttpPost("internal")]
public IActionResult InternalAction() => Ok();
```

---

## Development vs Production

```csharp
builder.Services.AddCors(options =>
{
    if (builder.Environment.IsDevelopment())
    {
        options.AddDefaultPolicy(policy =>
            policy.WithOrigins(
                    "http://localhost:3000",      // React dev server
                    "http://localhost:5173",      // Vite dev server
                    "http://localhost:4200")      // Angular dev server
                  .AllowAnyMethod()
                  .AllowAnyHeader()
                  .AllowCredentials());
    }
    else
    {
        options.AddDefaultPolicy(policy =>
            policy.WithOrigins("https://myapp.com")
                  .AllowAnyMethod()
                  .AllowAnyHeader()
                  .AllowCredentials());
    }
});
```

### Origins from Configuration

```json
// appsettings.json
{
  "Cors": {
    "AllowedOrigins": ["https://myapp.com", "https://admin.myapp.com"]
  }
}
```

```csharp
var allowedOrigins = builder.Configuration
    .GetSection("Cors:AllowedOrigins")
    .Get<string[]>() ?? [];

builder.Services.AddCors(options =>
{
    options.AddDefaultPolicy(policy =>
        policy.WithOrigins(allowedOrigins)
              .AllowAnyMethod()
              .AllowAnyHeader()
              .AllowCredentials());
});
```

---

## Common Mistakes

```csharp
// ❌ AllowAnyOrigin + AllowCredentials — not allowed together
policy.AllowAnyOrigin()
      .AllowCredentials();  // Throws exception!

// ✅ Use SetIsOriginAllowed for dynamic origin validation with credentials
policy.SetIsOriginAllowed(origin => true)  // Or custom validation
      .AllowCredentials();

// ❌ Wildcard origin allows any website to call your API
policy.AllowAnyOrigin();  // Only for truly public, read-only APIs

// ✅ Specify allowed origins explicitly
policy.WithOrigins("https://myapp.com");
```

---

## CORS Response Headers

| Header                             | Description                              |
|-----------------------------------|------------------------------------------|
| `Access-Control-Allow-Origin`      | Which origin is allowed                 |
| `Access-Control-Allow-Methods`     | Which HTTP methods are allowed          |
| `Access-Control-Allow-Headers`     | Which headers are allowed               |
| `Access-Control-Allow-Credentials` | Whether cookies/auth can be sent        |
| `Access-Control-Max-Age`           | How long to cache preflight (seconds)   |
| `Access-Control-Expose-Headers`    | Which headers the client can read       |

---

## Expose Custom Headers

By default, the browser only exposes standard headers. To expose custom headers:

```csharp
policy.WithExposedHeaders(
    "X-Pagination",
    "X-Request-Id",
    "Token-Expired");
```

---

## Summary

| Concept                  | Description                                        |
|-------------------------|----------------------------------------------------|
| CORS                     | Browser security controlling cross-origin requests|
| Origin                   | Scheme + Host + Port                              |
| Preflight (OPTIONS)      | Browser check before complex requests             |
| `WithOrigins()`          | Specify allowed origins (recommended)             |
| `AllowAnyOrigin()`       | Allow all origins (use cautiously)                |
| `AllowCredentials()`     | Allow cookies/auth headers                        |
| `[EnableCors]`           | Per-controller/action CORS                        |
| `[DisableCors]`          | Disable CORS for specific endpoint                |
| Middleware order          | UseCors before UseAuth                            |
