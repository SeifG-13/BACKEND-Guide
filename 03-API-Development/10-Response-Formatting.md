# Response Formatting

## Why Consistent Response Formatting?

Every API should return responses in a **consistent, predictable format**. This makes it easier for clients to parse responses, handle errors, and build reliable integrations.

```json
// ❌ Inconsistent - different shapes for different endpoints
GET  /api/users     → [{ "id": 1, "name": "Ahmed" }]
GET  /api/users/99  → "User not found"
POST /api/users     → { "id": 2 }
GET  /api/products  → { "products": [...], "total": 50 }

// ✅ Consistent - same wrapper for everything
GET  /api/users     → { "success": true,  "data": [...],  "message": null }
GET  /api/users/99  → { "success": false, "data": null,   "message": "User not found" }
POST /api/users     → { "success": true,  "data": {...},  "message": "User created" }
GET  /api/products  → { "success": true,  "data": {...},  "message": null }
```

---

## Standard API Response Wrapper

### The Response Classes

```csharp
public class ApiResponse
{
    public bool Success { get; set; }
    public string? Message { get; set; }
    public int StatusCode { get; set; }
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;

    public static ApiResponse Ok(string? message = null) => new()
    {
        Success = true,
        StatusCode = 200,
        Message = message
    };

    public static ApiResponse Fail(string message, int statusCode = 400) => new()
    {
        Success = false,
        StatusCode = statusCode,
        Message = message
    };
}

public class ApiResponse<T> : ApiResponse
{
    public T? Data { get; set; }

    public static ApiResponse<T> Ok(T data, string? message = null) => new()
    {
        Success = true,
        StatusCode = 200,
        Data = data,
        Message = message
    };

    public static new ApiResponse<T> Fail(string message, int statusCode = 400) => new()
    {
        Success = false,
        StatusCode = statusCode,
        Message = message
    };
}
```

### Usage in Controllers

```csharp
[HttpGet]
public async Task<IActionResult> GetAll()
{
    var products = await _service.GetAllAsync();
    return Ok(ApiResponse<List<ProductDto>>.Ok(products));
}

[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id)
{
    var product = await _service.GetByIdAsync(id);
    if (product is null)
        return NotFound(ApiResponse.Fail("Product not found", 404));

    return Ok(ApiResponse<ProductDto>.Ok(product));
}

[HttpPost]
public async Task<IActionResult> Create(CreateProductRequest request)
{
    var product = await _service.CreateAsync(request);
    return StatusCode(201, ApiResponse<ProductDto>.Ok(product, "Product created"));
}
```

---

## Paginated Response

```csharp
public class PaginatedResponse<T>
{
    public bool Success { get; set; } = true;
    public List<T> Data { get; set; } = new();
    public PaginationMeta Pagination { get; set; } = new();
}

public class PaginationMeta
{
    public int CurrentPage { get; set; }
    public int PageSize { get; set; }
    public int TotalCount { get; set; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasPrevious => CurrentPage > 1;
    public bool HasNext => CurrentPage < TotalPages;
}

// Usage
[HttpGet]
public async Task<IActionResult> GetAll([FromQuery] int page = 1, [FromQuery] int pageSize = 10)
{
    var (products, totalCount) = await _service.GetPagedAsync(page, pageSize);

    return Ok(new PaginatedResponse<ProductDto>
    {
        Data = products,
        Pagination = new PaginationMeta
        {
            CurrentPage = page,
            PageSize = pageSize,
            TotalCount = totalCount
        }
    });
}
```

```json
{
    "success": true,
    "data": [
        { "id": 1, "name": "Laptop", "price": 999.99 },
        { "id": 2, "name": "Phone", "price": 699.99 }
    ],
    "pagination": {
        "currentPage": 1,
        "pageSize": 10,
        "totalCount": 47,
        "totalPages": 5,
        "hasPrevious": false,
        "hasNext": true
    }
}
```

---

## Error Response Format

### Validation Errors

```csharp
public class ValidationErrorResponse
{
    public bool Success { get; set; } = false;
    public int StatusCode { get; set; } = 400;
    public string Message { get; set; } = "Validation failed";
    public Dictionary<string, string[]> Errors { get; set; } = new();
}

// Customize automatic validation response
builder.Services.AddControllers()
    .ConfigureApiBehaviorOptions(options =>
    {
        options.InvalidModelStateResponseFactory = context =>
        {
            var errors = context.ModelState
                .Where(e => e.Value?.Errors.Count > 0)
                .ToDictionary(
                    e => e.Key,
                    e => e.Value!.Errors.Select(x => x.ErrorMessage).ToArray()
                );

            return new BadRequestObjectResult(new ValidationErrorResponse
            {
                Errors = errors
            });
        };
    });
```

```json
{
    "success": false,
    "statusCode": 400,
    "message": "Validation failed",
    "errors": {
        "Name": ["Name is required", "Name must be at least 2 characters"],
        "Price": ["Price must be greater than 0"]
    }
}
```

---

## JSON Serialization Options

### Configuring JSON Formatting

```csharp
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        // camelCase property names (default)
        options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;

        // Enums as strings instead of numbers
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());

        // Ignore null properties in response
        options.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;

        // Pretty print in development
        options.JsonSerializerOptions.WriteIndented = true;

        // Handle circular references
        options.JsonSerializerOptions.ReferenceHandler = ReferenceHandler.IgnoreCycles;
    });
```

### Controlling Serialization Per Property

```csharp
public class UserResponse
{
    public int Id { get; set; }

    [JsonPropertyName("full_name")]          // Custom JSON name
    public string Name { get; set; } = string.Empty;

    public string Email { get; set; } = string.Empty;

    [JsonIgnore]                             // Never include in JSON
    public string PasswordHash { get; set; } = string.Empty;

    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]  // Skip if null
    public string? PhoneNumber { get; set; }

    [JsonConverter(typeof(JsonStringEnumConverter))]  // Enum as string
    public UserRole Role { get; set; }

    [JsonPropertyOrder(1)]                   // Control property order
    public DateTime CreatedAt { get; set; }
}
```

---

## Automatic Response Wrapping with a Result Filter

Wrap all successful responses automatically:

```csharp
public class ResponseWrapperFilter : IAsyncResultFilter
{
    public async Task OnResultExecutionAsync(
        ResultExecutingContext context,
        ResultExecutionDelegate next)
    {
        if (context.Result is ObjectResult objectResult)
        {
            var statusCode = objectResult.StatusCode ?? 200;

            // Don't wrap already-wrapped responses
            if (objectResult.Value is ApiResponse)
            {
                await next();
                return;
            }

            // Wrap success responses
            if (statusCode >= 200 && statusCode < 300)
            {
                objectResult.Value = new
                {
                    success = true,
                    statusCode,
                    data = objectResult.Value,
                    timestamp = DateTime.UtcNow
                };
            }
        }

        await next();
    }
}

// Register globally
builder.Services.AddControllers(options =>
{
    options.Filters.Add<ResponseWrapperFilter>();
});
```

---

## Problem Details (RFC 7807)

The standard error format recommended by the HTTP specification:

```csharp
// ASP.NET Core has built-in support
builder.Services.AddProblemDetails();

// Returns standardized error responses:
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
    "title": "Not Found",
    "status": 404,
    "detail": "Product with id 99 was not found",
    "instance": "/api/products/99"
}
```

```csharp
// Return Problem Details manually
[HttpGet("{id}")]
public IActionResult GetById(int id)
{
    var product = _service.GetById(id);
    if (product is null)
    {
        return Problem(
            detail: $"Product with id {id} was not found",
            statusCode: 404,
            title: "Product Not Found"
        );
    }
    return Ok(product);
}
```

---

## Summary

| Pattern                  | Purpose                                         |
|-------------------------|-------------------------------------------------|
| `ApiResponse<T>`        | Consistent wrapper for all responses            |
| `PaginatedResponse<T>`  | Paginated collection responses                  |
| `ValidationErrorResponse` | Structured validation errors                  |
| JSON options             | Control serialization (naming, nulls, enums)   |
| `[JsonIgnore]`           | Hide properties from JSON output               |
| `[JsonPropertyName]`     | Custom JSON property names                     |
| Response wrapper filter  | Auto-wrap all responses                        |
| Problem Details          | RFC 7807 standard error format                 |
