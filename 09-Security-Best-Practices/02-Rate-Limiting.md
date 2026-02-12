# Rate Limiting

## What Is Rate Limiting?

Rate limiting controls **how many requests** a client can make in a given time window. It protects your API from abuse, brute force attacks, and resource exhaustion.

```
Without Rate Limiting:
  Attacker → 10,000 login attempts/second → Server overwhelmed

With Rate Limiting:
  Attacker → 5 attempts/minute → 429 Too Many Requests
```

---

## Built-In Rate Limiting (.NET 7+)

ASP.NET Core includes a built-in rate limiting middleware:

```csharp
using System.Threading.RateLimiting;

// Program.cs
builder.Services.AddRateLimiter(options =>
{
    // Global settings
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    // Fixed Window: N requests per time window
    options.AddFixedWindowLimiter("Fixed", opt =>
    {
        opt.PermitLimit = 100;                        // Max 100 requests
        opt.Window = TimeSpan.FromMinutes(1);         // Per minute
        opt.QueueProcessingOrder = QueueProcessingOrder.OldestFirst;
        opt.QueueLimit = 10;                          // Queue up to 10 extra
    });

    // Sliding Window: smoother distribution
    options.AddSlidingWindowLimiter("Sliding", opt =>
    {
        opt.PermitLimit = 100;
        opt.Window = TimeSpan.FromMinutes(1);
        opt.SegmentsPerWindow = 4;                    // 4 segments of 15 seconds
        opt.QueueLimit = 10;
    });

    // Token Bucket: burst-friendly
    options.AddTokenBucketLimiter("TokenBucket", opt =>
    {
        opt.TokenLimit = 100;                         // Max tokens in bucket
        opt.ReplenishmentPeriod = TimeSpan.FromSeconds(10);
        opt.TokensPerPeriod = 20;                     // Add 20 tokens every 10s
        opt.QueueLimit = 10;
        opt.AutoReplenishment = true;
    });

    // Concurrency: limit simultaneous requests
    options.AddConcurrencyLimiter("Concurrency", opt =>
    {
        opt.PermitLimit = 50;                         // Max 50 concurrent requests
        opt.QueueLimit = 25;
    });
});

// Add middleware (before UseAuthorization)
app.UseRateLimiter();
```

---

## Rate Limiting Algorithms

| Algorithm       | How It Works                                          | Best For                    |
|----------------|-------------------------------------------------------|-----------------------------|
| Fixed Window    | Reset counter every N seconds                        | Simple, general purpose     |
| Sliding Window  | Rolling window, smoother than fixed                  | Even distribution           |
| Token Bucket    | Tokens refill over time, allows bursts               | APIs with burst traffic     |
| Concurrency     | Limits simultaneous active requests                  | Resource-intensive endpoints|

```
Fixed Window (100 req/min):
  [Minute 1: 0→100 allowed] [Minute 2: reset to 0→100]
  Problem: 100 requests at 0:59 + 100 at 1:00 = 200 in 2 seconds

Sliding Window (100 req/min, 4 segments):
  [Seg1: 25] [Seg2: 25] [Seg3: 25] [Seg4: 25]
  Smoother distribution across the window

Token Bucket (100 tokens, 20/10s refill):
  Start: 100 tokens → Burst of 100 allowed
  Then: 20 tokens every 10 seconds → Steady rate of 2/sec
```

---

## Applying Rate Limits

### Per Endpoint

```csharp
// Apply to specific endpoints
app.MapGet("/api/products", GetProducts)
    .RequireRateLimiting("Fixed");

app.MapPost("/api/auth/login", Login)
    .RequireRateLimiting("Strict");  // Stricter for auth endpoints
```

### Per Controller / Action

```csharp
[EnableRateLimiting("Fixed")]
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() => Ok();

    [HttpPost]
    [EnableRateLimiting("Strict")]     // Override with stricter limit
    public IActionResult Create() => Ok();

    [HttpGet("health")]
    [DisableRateLimiting]              // No rate limit for health checks
    public IActionResult Health() => Ok("Healthy");
}
```

### Global Rate Limit

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
    {
        return RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1)
            });
    });
});
```

---

## Per-User / Per-IP Rate Limiting

### Partition by IP Address

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("PerIp", context =>
    {
        var ip = context.Connection.RemoteIpAddress?.ToString() ?? "unknown";

        return RateLimitPartition.GetFixedWindowLimiter(ip, _ =>
            new FixedWindowRateLimiterOptions
            {
                PermitLimit = 60,
                Window = TimeSpan.FromMinutes(1)
            });
    });
});
```

### Partition by Authenticated User

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("PerUser", context =>
    {
        var userId = context.User?.FindFirst(ClaimTypes.NameIdentifier)?.Value
            ?? context.Connection.RemoteIpAddress?.ToString()
            ?? "anonymous";

        return RateLimitPartition.GetTokenBucketLimiter(userId, _ =>
            new TokenBucketRateLimiterOptions
            {
                TokenLimit = 100,
                ReplenishmentPeriod = TimeSpan.FromMinutes(1),
                TokensPerPeriod = 100,
                AutoReplenishment = true
            });
    });
});
```

### Different Limits for Different Users

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddPolicy("Tiered", context =>
    {
        var isAdmin = context.User?.IsInRole("Admin") ?? false;
        var userId = context.User?.FindFirst(ClaimTypes.NameIdentifier)?.Value ?? "anon";

        if (isAdmin)
        {
            // Admins get higher limits
            return RateLimitPartition.GetFixedWindowLimiter(userId, _ =>
                new FixedWindowRateLimiterOptions
                {
                    PermitLimit = 1000,
                    Window = TimeSpan.FromMinutes(1)
                });
        }

        return RateLimitPartition.GetFixedWindowLimiter(userId, _ =>
            new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1)
            });
    });
});
```

---

## Custom Response on Rate Limit

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    options.OnRejected = async (context, cancellationToken) =>
    {
        context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        context.HttpContext.Response.ContentType = "application/json";

        var retryAfter = context.Lease.TryGetMetadata(
            MetadataName.RetryAfter, out var retryAfterValue)
            ? retryAfterValue.TotalSeconds
            : 60;

        context.HttpContext.Response.Headers.RetryAfter = retryAfter.ToString();

        await context.HttpContext.Response.WriteAsJsonAsync(new
        {
            Error = "Too many requests",
            Message = $"Rate limit exceeded. Try again in {retryAfter} seconds.",
            RetryAfterSeconds = retryAfter
        }, cancellationToken);
    };
});
```

---

## Endpoint-Specific Rate Limits

```csharp
builder.Services.AddRateLimiter(options =>
{
    // Login: very strict (brute force protection)
    options.AddFixedWindowLimiter("AuthStrict", opt =>
    {
        opt.PermitLimit = 5;
        opt.Window = TimeSpan.FromMinutes(5);
    });

    // Password reset: very strict
    options.AddFixedWindowLimiter("PasswordReset", opt =>
    {
        opt.PermitLimit = 3;
        opt.Window = TimeSpan.FromMinutes(15);
    });

    // Read endpoints: generous
    options.AddFixedWindowLimiter("ReadApi", opt =>
    {
        opt.PermitLimit = 200;
        opt.Window = TimeSpan.FromMinutes(1);
    });

    // Write endpoints: moderate
    options.AddFixedWindowLimiter("WriteApi", opt =>
    {
        opt.PermitLimit = 30;
        opt.Window = TimeSpan.FromMinutes(1);
    });

    // File uploads: strict
    options.AddConcurrencyLimiter("Upload", opt =>
    {
        opt.PermitLimit = 5;
        opt.QueueLimit = 10;
    });
});
```

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    [HttpPost("login")]
    [EnableRateLimiting("AuthStrict")]
    public async Task<IActionResult> Login() => Ok();

    [HttpPost("forgot-password")]
    [EnableRateLimiting("PasswordReset")]
    public async Task<IActionResult> ForgotPassword() => Ok();
}

[EnableRateLimiting("ReadApi")]
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    public async Task<IActionResult> GetAll() => Ok();

    [HttpPost]
    [EnableRateLimiting("WriteApi")]
    public async Task<IActionResult> Create() => Ok();
}
```

---

## Summary

| Concept                  | Description                                       |
|-------------------------|---------------------------------------------------|
| Rate limiting            | Control request frequency per client             |
| Fixed window             | Simple counter reset per time period             |
| Sliding window           | Smoother distribution across the window          |
| Token bucket             | Allows bursts, refills tokens over time          |
| Concurrency limiter      | Limits simultaneous requests                     |
| Partition key            | Rate limit by IP, user, API key, etc.            |
| 429 Too Many Requests    | Standard response for rate-limited requests      |
| `Retry-After` header     | Tell client when to retry                        |
| `[EnableRateLimiting]`   | Apply policy to controller/action                |
| `[DisableRateLimiting]`  | Exempt endpoint from rate limiting               |
