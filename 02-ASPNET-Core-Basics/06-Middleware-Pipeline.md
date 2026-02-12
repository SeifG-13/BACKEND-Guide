# Middleware Pipeline

## What Is Middleware?

Middleware is code that sits in the **HTTP request/response pipeline**. Each middleware component can:
- **Inspect or modify** the request before passing it down
- **Inspect or modify** the response before sending it back
- **Short-circuit** the pipeline (stop processing and return early)

```
       ┌──────────────────────────────────────────────────────┐
       │                    HTTP REQUEST                       │
       └───────────────────────┬──────────────────────────────┘
                               │
                               ▼
       ┌──────────────────────────────────────────────────────┐
       │  Middleware 1: Exception Handler                      │
       │  ┌──────────────────────────────────────────────────┐│
       │  │  Middleware 2: HTTPS Redirection                  ││
       │  │  ┌──────────────────────────────────────────────┐││
       │  │  │  Middleware 3: CORS                          │││
       │  │  │  ┌──────────────────────────────────────────┐│││
       │  │  │  │  Middleware 4: Authentication             ││││
       │  │  │  │  ┌──────────────────────────────────────┐││││
       │  │  │  │  │  Middleware 5: Authorization          │││││
       │  │  │  │  │  ┌──────────────────────────────────┐││││
       │  │  │  │  │  │  Middleware 6: Endpoint (Action)  │││││
       │  │  │  │  │  │         YOUR CODE HERE            │││││
       │  │  │  │  │  └──────────────────────────────────┘││││
       │  │  │  │  └──────────────────────────────────────┘│││
       │  │  │  └──────────────────────────────────────────┘││
       │  │  └──────────────────────────────────────────────┘│
       │  └──────────────────────────────────────────────────┘│
       └──────────────────────────────────────────────────────┘
                               │
                               ▼
       ┌──────────────────────────────────────────────────────┐
       │                    HTTP RESPONSE                      │
       └──────────────────────────────────────────────────────┘

  Request flows IN through each middleware (top → bottom)
  Response flows OUT through each middleware (bottom → top)
```

---

## Middleware Order Matters

The order you add middleware in `Program.cs` is the **exact order** requests pass through. This is critical:

```csharp
var app = builder.Build();

// ① Exception handling — FIRST (catches errors from everything below)
app.UseExceptionHandler("/error");

// ② HTTPS redirection
app.UseHttpsRedirection();

// ③ Static files (serves CSS, JS, images)
app.UseStaticFiles();

// ④ CORS — before auth
app.UseCors("MyPolicy");

// ⑤ Authentication — who are you?
app.UseAuthentication();

// ⑥ Authorization — are you allowed?
app.UseAuthorization();

// ⑦ Rate limiting
app.UseRateLimiter();

// ⑧ Endpoints — your controllers/actions
app.MapControllers();

app.Run();
```

### Common Ordering Mistakes

```csharp
// ❌ WRONG: Authorization before Authentication
app.UseAuthorization();
app.UseAuthentication();  // Too late! Auth check already happened

// ❌ WRONG: CORS after Authorization
app.UseAuthentication();
app.UseAuthorization();
app.UseCors();  // Preflight requests get blocked before CORS runs

// ✅ CORRECT ORDER
app.UseCors();
app.UseAuthentication();
app.UseAuthorization();
```

---

## Built-In Middleware

| Middleware                    | Purpose                            | Order Priority  |
|------------------------------|------------------------------------|-----------------|
| `UseExceptionHandler`        | Global error handling              | First           |
| `UseHsts`                    | HTTP Strict Transport Security     | Early           |
| `UseHttpsRedirection`        | Redirect HTTP → HTTPS              | Early           |
| `UseStaticFiles`             | Serve static files                 | Before routing  |
| `UseRouting`                 | Route matching (implicit in .NET 6+)| Middle         |
| `UseCors`                    | Cross-origin resource sharing      | Before auth     |
| `UseAuthentication`          | Identity/JWT verification          | Before authz    |
| `UseAuthorization`           | Permission checks                  | After authn     |
| `UseRateLimiter`             | Rate limiting                      | After auth      |
| `UseResponseCaching`         | Cache responses                    | Late            |
| `UseResponseCompression`     | Gzip/Brotli compression            | Late            |
| `MapControllers`             | Endpoint execution                 | Last            |

---

## Creating Custom Middleware

### Method 1: Inline Middleware (Quick & Simple)

```csharp
// In Program.cs
app.Use(async (context, next) =>
{
    // BEFORE the next middleware
    var startTime = DateTime.UtcNow;
    Console.WriteLine($"→ {context.Request.Method} {context.Request.Path}");

    await next(); // Call the next middleware

    // AFTER the next middleware (response is coming back)
    var duration = DateTime.UtcNow - startTime;
    Console.WriteLine($"← {context.Response.StatusCode} ({duration.TotalMilliseconds}ms)");
});
```

### Method 2: Middleware Class (Recommended)

```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();

        // Add correlation ID
        var correlationId = context.Request.Headers["X-Correlation-Id"].FirstOrDefault()
            ?? Guid.NewGuid().ToString();
        context.Response.Headers["X-Correlation-Id"] = correlationId;

        try
        {
            await _next(context); // Pass to next middleware
        }
        finally
        {
            stopwatch.Stop();
            _logger.LogInformation(
                "{Method} {Path} responded {StatusCode} in {Duration}ms [CorrelationId: {CorrelationId}]",
                context.Request.Method,
                context.Request.Path,
                context.Response.StatusCode,
                stopwatch.ElapsedMilliseconds,
                correlationId);
        }
    }
}

// Register in Program.cs
app.UseMiddleware<RequestTimingMiddleware>();

// Or with an extension method (cleaner)
public static class MiddlewareExtensions
{
    public static IApplicationBuilder UseRequestTiming(this IApplicationBuilder app)
        => app.UseMiddleware<RequestTimingMiddleware>();
}

// Usage
app.UseRequestTiming();
```

---

## Global Exception Handling Middleware

One of the most important custom middleware pieces:

```csharp
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;

    public ExceptionHandlingMiddleware(RequestDelegate next, ILogger<ExceptionHandlingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }

    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        _logger.LogError(exception, "An unhandled exception occurred");

        var (statusCode, message) = exception switch
        {
            NotFoundException e     => (StatusCodes.Status404NotFound, e.Message),
            ValidationException e   => (StatusCodes.Status400BadRequest, e.Message),
            UnauthorizedAccessException => (StatusCodes.Status401Unauthorized, "Unauthorized"),
            ArgumentException e     => (StatusCodes.Status400BadRequest, e.Message),
            _                       => (StatusCodes.Status500InternalServerError, "An internal error occurred")
        };

        context.Response.StatusCode = statusCode;
        context.Response.ContentType = "application/json";

        var response = new
        {
            status = statusCode,
            message,
            timestamp = DateTime.UtcNow
        };

        await context.Response.WriteAsJsonAsync(response);
    }
}

// Custom exceptions
public class NotFoundException : Exception
{
    public NotFoundException(string message) : base(message) { }
}

public class ValidationException : Exception
{
    public List<string> Errors { get; }
    public ValidationException(List<string> errors) : base("Validation failed")
    {
        Errors = errors;
    }
}

// Register FIRST in the pipeline
app.UseMiddleware<ExceptionHandlingMiddleware>();
```

---

## Short-Circuiting Middleware

Middleware can **stop the pipeline** and return immediately:

```csharp
public class ApiKeyMiddleware
{
    private readonly RequestDelegate _next;
    private const string ApiKeyHeader = "X-Api-Key";

    public ApiKeyMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context, IConfiguration config)
    {
        // Skip for non-API routes
        if (!context.Request.Path.StartsWithSegments("/api"))
        {
            await _next(context);
            return;
        }

        // Check for API key
        if (!context.Request.Headers.TryGetValue(ApiKeyHeader, out var apiKey))
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            await context.Response.WriteAsJsonAsync(new { message = "API Key is missing" });
            return; // ← SHORT-CIRCUIT: don't call _next
        }

        var validKey = config["ApiKey"];
        if (apiKey != validKey)
        {
            context.Response.StatusCode = StatusCodes.Status403Forbidden;
            await context.Response.WriteAsJsonAsync(new { message = "Invalid API Key" });
            return; // ← SHORT-CIRCUIT
        }

        await _next(context); // Key is valid, continue
    }
}
```

---

## Conditional Middleware

### Map (Branch by Path)

```csharp
// Different pipeline for /api and /health
app.Map("/api", apiApp =>
{
    apiApp.UseAuthentication();
    apiApp.UseAuthorization();
    apiApp.UseMiddleware<RateLimitingMiddleware>();
});

app.Map("/health", healthApp =>
{
    healthApp.Run(async context =>
    {
        await context.Response.WriteAsync("Healthy");
    });
});
```

### MapWhen (Branch by Condition)

```csharp
// Only apply middleware when condition is true
app.MapWhen(
    context => context.Request.Headers.ContainsKey("X-Debug"),
    debugApp =>
    {
        debugApp.UseMiddleware<DebugLoggingMiddleware>();
    });
```

### UseWhen (Rejoin Pipeline)

```csharp
// Apply middleware conditionally, but continue the main pipeline
app.UseWhen(
    context => context.Request.Path.StartsWithSegments("/api"),
    appBuilder => appBuilder.UseMiddleware<ApiKeyMiddleware>());
```

---

## Summary

| Concept                | Description                                           |
|-----------------------|-------------------------------------------------------|
| Middleware             | Code in the request/response pipeline                 |
| `app.Use()`           | Inline middleware with `next()` call                  |
| `app.UseMiddleware<T>`| Class-based middleware                                |
| `app.Map()`           | Branch pipeline by path                               |
| `app.Run()`           | Terminal middleware (no next)                          |
| Order                 | Critical: ExceptionHandler → CORS → Auth → Endpoints |
| Short-circuit         | Return early without calling `next()`                 |
| `RequestDelegate`     | The `next` middleware in the pipeline                 |
