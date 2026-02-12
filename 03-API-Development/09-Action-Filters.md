# Action Filters

## What Are Filters?

Filters run code **before or after** specific stages in the request pipeline. They let you apply cross-cutting concerns (logging, validation, caching, authorization) without repeating code in every action.

```
Request
  │
  ▼
┌──────────────────────────┐
│  Authorization Filters   │  → Check permissions
├──────────────────────────┤
│  Resource Filters        │  → Short-circuit (caching)
├──────────────────────────┤
│  Action Filters          │  → Before/after action execution
├──────────────────────────┤
│  ══ ACTION EXECUTES ══   │  → Your controller method
├──────────────────────────┤
│  Result Filters          │  → Before/after result execution
├──────────────────────────┤
│  Exception Filters       │  → Handle unhandled exceptions
└──────────────────────────┘
  │
  ▼
Response
```

---

## Filter Types

| Filter Type          | Interface                      | Purpose                                |
|---------------------|--------------------------------|----------------------------------------|
| Authorization       | `IAuthorizationFilter`         | Check if user is authorized            |
| Resource            | `IResourceFilter`              | Short-circuit before model binding     |
| Action              | `IActionFilter`                | Run code before/after the action       |
| Result              | `IResultFilter`                | Run code before/after result execution |
| Exception           | `IExceptionFilter`             | Handle exceptions globally             |

---

## Action Filters

The most commonly used filter type. Runs before and after your action method:

### Synchronous Action Filter

```csharp
public class LogActionFilter : IActionFilter
{
    private readonly ILogger<LogActionFilter> _logger;

    public LogActionFilter(ILogger<LogActionFilter> logger) => _logger = logger;

    public void OnActionExecuting(ActionExecutingContext context)
    {
        // BEFORE the action executes
        var actionName = context.ActionDescriptor.DisplayName;
        var parameters = context.ActionArguments;

        _logger.LogInformation("→ Executing {Action} with {Params}",
            actionName, parameters);
    }

    public void OnActionExecuted(ActionExecutedContext context)
    {
        // AFTER the action executes
        var actionName = context.ActionDescriptor.DisplayName;
        var statusCode = (context.Result as ObjectResult)?.StatusCode;

        _logger.LogInformation("← Executed {Action} → {StatusCode}",
            actionName, statusCode);
    }
}
```

### Async Action Filter

```csharp
public class TimingFilter : IAsyncActionFilter
{
    private readonly ILogger<TimingFilter> _logger;

    public TimingFilter(ILogger<TimingFilter> logger) => _logger = logger;

    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        // BEFORE
        var stopwatch = Stopwatch.StartNew();

        var result = await next();  // Execute the action

        // AFTER
        stopwatch.Stop();
        var actionName = context.ActionDescriptor.DisplayName;

        _logger.LogInformation("{Action} completed in {Duration}ms",
            actionName, stopwatch.ElapsedMilliseconds);

        if (stopwatch.ElapsedMilliseconds > 500)
            _logger.LogWarning("SLOW ACTION: {Action} took {Duration}ms",
                actionName, stopwatch.ElapsedMilliseconds);
    }
}
```

---

## Applying Filters

### Method 1: On a Specific Action

```csharp
[HttpPost]
[ServiceFilter(typeof(ValidationFilter))]
public IActionResult Create(CreateProductRequest request) { }
```

### Method 2: On a Controller

```csharp
[ServiceFilter(typeof(LogActionFilter))]
public class ProductsController : ControllerBase { }
```

### Method 3: Globally (All Controllers)

```csharp
builder.Services.AddControllers(options =>
{
    options.Filters.Add<LogActionFilter>();       // Type-based
    options.Filters.Add<ExceptionFilter>();
});

// If the filter has DI dependencies, register it:
builder.Services.AddScoped<LogActionFilter>();
builder.Services.AddScoped<ValidationFilter>();
```

### Method 4: As an Attribute

```csharp
public class LogAttribute : ActionFilterAttribute
{
    public override void OnActionExecuting(ActionExecutingContext context)
    {
        Console.WriteLine($"Executing: {context.ActionDescriptor.DisplayName}");
    }

    public override void OnActionExecuted(ActionExecutedContext context)
    {
        Console.WriteLine($"Executed: {context.ActionDescriptor.DisplayName}");
    }
}

// Usage as attribute (no DI support)
[Log]
[HttpGet]
public IActionResult GetAll() { }
```

---

## Practical Filter Examples

### Validation Filter

```csharp
public class ValidationFilter : IAsyncActionFilter
{
    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        if (!context.ModelState.IsValid)
        {
            var errors = context.ModelState
                .Where(e => e.Value?.Errors.Count > 0)
                .ToDictionary(
                    e => e.Key,
                    e => e.Value!.Errors.Select(x => x.ErrorMessage).ToArray());

            context.Result = new BadRequestObjectResult(new
            {
                Success = false,
                Message = "Validation failed",
                Errors = errors
            });
            return; // Short-circuit, don't execute the action
        }

        await next();
    }
}
```

### Exception Filter

```csharp
public class GlobalExceptionFilter : IExceptionFilter
{
    private readonly ILogger<GlobalExceptionFilter> _logger;

    public GlobalExceptionFilter(ILogger<GlobalExceptionFilter> logger)
        => _logger = logger;

    public void OnException(ExceptionContext context)
    {
        _logger.LogError(context.Exception, "Unhandled exception occurred");

        var (statusCode, message) = context.Exception switch
        {
            NotFoundException e => (404, e.Message),
            ValidationException e => (400, e.Message),
            UnauthorizedAccessException => (401, "Unauthorized"),
            _ => (500, "An internal error occurred")
        };

        context.Result = new ObjectResult(new
        {
            Success = false,
            Message = message,
            StatusCode = statusCode
        })
        {
            StatusCode = statusCode
        };

        context.ExceptionHandled = true;  // Mark as handled
    }
}
```

### Audit Log Filter

```csharp
public class AuditLogFilter : IAsyncActionFilter
{
    private readonly AppDbContext _context;

    public AuditLogFilter(AppDbContext context) => _context = context;

    public async Task OnActionExecutionAsync(
        ActionExecutingContext context,
        ActionExecutionDelegate next)
    {
        var result = await next();

        // Only log successful write operations
        if (result.Exception is null && context.HttpContext.Request.Method != "GET")
        {
            var userId = context.HttpContext.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;

            _context.AuditLogs.Add(new AuditLog
            {
                UserId = userId,
                Action = context.ActionDescriptor.DisplayName ?? "Unknown",
                Method = context.HttpContext.Request.Method,
                Path = context.HttpContext.Request.Path,
                Timestamp = DateTime.UtcNow,
                StatusCode = (result.Result as ObjectResult)?.StatusCode ?? 200
            });

            await _context.SaveChangesAsync();
        }
    }
}
```

### Response Wrapping Filter

```csharp
public class ResponseWrapperFilter : IAsyncResultFilter
{
    public async Task OnResultExecutionAsync(
        ResultExecutingContext context,
        ResultExecutionDelegate next)
    {
        if (context.Result is ObjectResult objectResult
            && objectResult.StatusCode >= 200
            && objectResult.StatusCode < 300)
        {
            objectResult.Value = new
            {
                Success = true,
                Data = objectResult.Value,
                Timestamp = DateTime.UtcNow
            };
        }

        await next();
    }
}
```

---

## Filter Order

Filters execute in a specific order. You can control priority:

```csharp
// Lower Order runs first
[ServiceFilter(typeof(LogFilter), Order = 1)]     // Runs first
[ServiceFilter(typeof(ValidationFilter), Order = 2)] // Runs second
[ServiceFilter(typeof(AuditFilter), Order = 3)]    // Runs third
public class ProductsController : ControllerBase { }

// Global filters
builder.Services.AddControllers(options =>
{
    options.Filters.Add<ExceptionFilter>(order: 1);
    options.Filters.Add<LogFilter>(order: 2);
});
```

### Default Execution Order
```
Global → Controller → Action (on the way in)
Action → Controller → Global (on the way out)
```

---

## ServiceFilter vs TypeFilter

```csharp
// ServiceFilter: filter is resolved from DI container
// Must be registered: builder.Services.AddScoped<MyFilter>();
[ServiceFilter(typeof(MyFilter))]

// TypeFilter: filter is created with DI but doesn't need pre-registration
// Can pass arguments
[TypeFilter(typeof(MyFilter), Arguments = new object[] { "arg1" })]
```

---

## Summary

| Filter Type     | When It Runs                        | Common Use Cases                |
|----------------|-------------------------------------|---------------------------------|
| Authorization  | First, before everything            | Permission checks               |
| Resource       | After auth, before model binding    | Caching, short-circuit          |
| Action         | Before/after action method          | Logging, validation, timing     |
| Result         | Before/after result formatting      | Response wrapping               |
| Exception      | When action throws                  | Global error handling           |

| Registration    | Syntax                                         | DI Support |
|----------------|------------------------------------------------|------------|
| Global          | `options.Filters.Add<T>()`                     | Yes        |
| Controller      | `[ServiceFilter(typeof(T))]`                   | Yes        |
| Action          | `[ServiceFilter(typeof(T))]`                   | Yes        |
| Attribute       | `[MyCustomAttribute]`                          | No         |
| TypeFilter      | `[TypeFilter(typeof(T))]`                      | Yes        |
