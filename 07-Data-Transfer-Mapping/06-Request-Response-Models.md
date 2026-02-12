# Request/Response Models

## Overview

Request and Response models define the **API contract** — what the client sends and what it receives. Separating these from entities and from each other gives you full control over validation, versioning, and security.

```
Client → [Request Model] → Controller → Service → Entity → DB
DB → Entity → Service → [Response Model] → Controller → Client
```

---

## Request Models

### Create Requests

```csharp
public record CreateProductRequest
{
    [Required]
    [StringLength(200, MinimumLength = 2)]
    public string Name { get; init; } = string.Empty;

    [StringLength(2000)]
    public string? Description { get; init; }

    [Required]
    [Range(0.01, 999999.99)]
    public decimal Price { get; init; }

    [Required]
    [Range(1, int.MaxValue, ErrorMessage = "CategoryId must be a positive number")]
    public int CategoryId { get; init; }

    public List<string> Tags { get; init; } = [];
}

// Usage in controller
[HttpPost]
public async Task<IActionResult> Create(CreateProductRequest request)
{
    var result = await _productService.CreateAsync(request);
    return CreatedAtAction(nameof(GetById), new { id = result.Id }, result);
}
```

### Update Requests

```csharp
// Full update (PUT) — all fields required
public record UpdateProductRequest
{
    [Required]
    [StringLength(200, MinimumLength = 2)]
    public string Name { get; init; } = string.Empty;

    [StringLength(2000)]
    public string? Description { get; init; }

    [Required]
    [Range(0.01, 999999.99)]
    public decimal Price { get; init; }
}

// Partial update (PATCH) — all fields optional
public record PatchProductRequest
{
    public string? Name { get; init; }
    public string? Description { get; init; }
    public decimal? Price { get; init; }
    public bool? IsActive { get; init; }
}

// Service applies only non-null fields
public async Task PatchAsync(int id, PatchProductRequest request)
{
    var product = await _context.Products.FindAsync(id)
        ?? throw new NotFoundException("Product not found");

    if (request.Name is not null) product.Name = request.Name;
    if (request.Description is not null) product.Description = request.Description;
    if (request.Price.HasValue) product.Price = request.Price.Value;
    if (request.IsActive.HasValue) product.IsActive = request.IsActive.Value;

    product.UpdatedAt = DateTime.UtcNow;
    await _context.SaveChangesAsync();
}
```

### Filter / Query Requests

```csharp
public record ProductFilterRequest
{
    public string? Search { get; init; }
    public int? CategoryId { get; init; }

    [Range(0, double.MaxValue)]
    public decimal? MinPrice { get; init; }

    [Range(0, double.MaxValue)]
    public decimal? MaxPrice { get; init; }

    public bool? IsActive { get; init; }

    [Range(1, int.MaxValue)]
    public int Page { get; init; } = 1;

    [Range(1, 100)]
    public int PageSize { get; init; } = 10;

    public string? SortBy { get; init; }        // "name", "price", "createdAt"
    public bool SortDescending { get; init; }
}

// Usage: GET /api/products?search=phone&minPrice=100&page=2&pageSize=20
[HttpGet]
public async Task<IActionResult> GetAll([FromQuery] ProductFilterRequest filter)
{
    var result = await _productService.GetFilteredAsync(filter);
    return Ok(result);
}
```

### Auth Requests

```csharp
public record LoginRequest
{
    [Required]
    [EmailAddress]
    public string Email { get; init; } = string.Empty;

    [Required]
    [MinLength(8)]
    public string Password { get; init; } = string.Empty;
}

public record RegisterRequest
{
    [Required]
    [StringLength(50, MinimumLength = 2)]
    public string FirstName { get; init; } = string.Empty;

    [Required]
    [StringLength(50, MinimumLength = 2)]
    public string LastName { get; init; } = string.Empty;

    [Required]
    [EmailAddress]
    public string Email { get; init; } = string.Empty;

    [Required]
    [MinLength(8)]
    [RegularExpression(@"^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&]).{8,}$",
        ErrorMessage = "Password must contain uppercase, lowercase, number, and special character")]
    public string Password { get; init; } = string.Empty;

    [Required]
    [Compare(nameof(Password))]
    public string ConfirmPassword { get; init; } = string.Empty;
}
```

---

## Response Models

### Standard Response Wrapper

```csharp
public record ApiResponse<T>
{
    public bool Success { get; init; }
    public T? Data { get; init; }
    public string? Message { get; init; }
    public List<string> Errors { get; init; } = [];

    public static ApiResponse<T> Ok(T data, string? message = null)
        => new() { Success = true, Data = data, Message = message };

    public static ApiResponse<T> Fail(string error)
        => new() { Success = false, Errors = [error] };

    public static ApiResponse<T> Fail(List<string> errors)
        => new() { Success = false, Errors = errors };
}

// Usage
[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id)
{
    var product = await _productService.GetByIdAsync(id);
    if (product is null)
        return NotFound(ApiResponse<ProductDto>.Fail("Product not found"));

    return Ok(ApiResponse<ProductDto>.Ok(product));
}
```

**Response JSON:**

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Wireless Mouse",
    "price": 29.99,
    "categoryName": "Electronics"
  },
  "message": null,
  "errors": []
}
```

### Paginated Response

```csharp
public record PagedResponse<T>
{
    public List<T> Items { get; init; } = [];
    public int Page { get; init; }
    public int PageSize { get; init; }
    public int TotalCount { get; init; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasPreviousPage => Page > 1;
    public bool HasNextPage => Page < TotalPages;
}

// Usage
[HttpGet]
public async Task<IActionResult> GetAll([FromQuery] ProductFilterRequest filter)
{
    var result = await _productService.GetPagedAsync(filter);
    return Ok(ApiResponse<PagedResponse<ProductListDto>>.Ok(result));
}
```

**Response JSON:**

```json
{
  "success": true,
  "data": {
    "items": [
      { "id": 1, "name": "Mouse", "price": 29.99 },
      { "id": 2, "name": "Keyboard", "price": 59.99 }
    ],
    "page": 1,
    "pageSize": 10,
    "totalCount": 42,
    "totalPages": 5,
    "hasPreviousPage": false,
    "hasNextPage": true
  },
  "message": null,
  "errors": []
}
```

### Auth Response

```csharp
public record AuthResponse(
    string AccessToken,
    string RefreshToken,
    DateTime ExpiresAt,
    UserDto User);

public record UserDto(
    int Id,
    string FullName,
    string Email,
    List<string> Roles);
```

### Error Response (Problem Details)

```csharp
// ASP.NET Core built-in Problem Details (RFC 7807)
[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id)
{
    var product = await _productService.GetByIdAsync(id);
    if (product is null)
    {
        return Problem(
            title: "Product Not Found",
            detail: $"No product found with ID {id}",
            statusCode: StatusCodes.Status404NotFound);
    }
    return Ok(product);
}

// Response:
// {
//   "type": "https://tools.ietf.org/html/rfc7231#section-6.5.4",
//   "title": "Product Not Found",
//   "status": 404,
//   "detail": "No product found with ID 42"
// }
```

### Validation Error Response

```csharp
// Automatic with [ApiController] — returns 400 with details
// {
//   "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
//   "title": "One or more validation errors occurred.",
//   "status": 400,
//   "errors": {
//     "Name": ["The Name field is required."],
//     "Price": ["The field Price must be between 0.01 and 999999.99."]
//   }
// }
```

---

## FluentValidation with Request Models

```bash
dotnet add package FluentValidation.AspNetCore
```

```csharp
public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    private readonly AppDbContext _context;

    public CreateProductRequestValidator(AppDbContext context)
    {
        _context = context;

        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Product name is required")
            .MaximumLength(200).WithMessage("Name cannot exceed 200 characters")
            .MustAsync(BeUniqueName).WithMessage("A product with this name already exists");

        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be greater than zero")
            .LessThanOrEqualTo(999999.99m);

        RuleFor(x => x.CategoryId)
            .GreaterThan(0)
            .MustAsync(CategoryExists).WithMessage("Category does not exist");

        RuleForEach(x => x.Tags)
            .NotEmpty()
            .MaximumLength(50);
    }

    private async Task<bool> BeUniqueName(string name, CancellationToken ct)
        => !await _context.Products.AnyAsync(p => p.Name == name, ct);

    private async Task<bool> CategoryExists(int categoryId, CancellationToken ct)
        => await _context.Categories.AnyAsync(c => c.Id == categoryId, ct);
}
```

---

## Naming Conventions

| Purpose              | Naming Pattern                                  | Example                      |
|---------------------|------------------------------------------------|------------------------------|
| Create              | `Create{Entity}Request`                         | `CreateProductRequest`       |
| Update (full)       | `Update{Entity}Request`                         | `UpdateProductRequest`       |
| Update (partial)    | `Patch{Entity}Request`                          | `PatchProductRequest`        |
| Filter/query        | `{Entity}FilterRequest` or `Get{Entity}sQuery`  | `ProductFilterRequest`       |
| List response       | `{Entity}ListDto`                               | `ProductListDto`             |
| Detail response     | `{Entity}DetailDto` or `{Entity}Dto`            | `ProductDetailDto`           |
| Auth                | `LoginRequest`, `AuthResponse`                  | —                            |
| Wrapper             | `ApiResponse<T>`, `PagedResponse<T>`            | —                            |

---

## Folder Organization

```
DTOs/
├── Common/
│   ├── ApiResponse.cs
│   └── PagedResponse.cs
├── Products/
│   ├── CreateProductRequest.cs
│   ├── UpdateProductRequest.cs
│   ├── ProductFilterRequest.cs
│   ├── ProductListDto.cs
│   └── ProductDetailDto.cs
├── Orders/
│   ├── CreateOrderRequest.cs
│   ├── OrderDto.cs
│   └── OrderItemDto.cs
└── Auth/
    ├── LoginRequest.cs
    ├── RegisterRequest.cs
    └── AuthResponse.cs
```

---

## Summary

| Model Type           | Purpose                              | Direction          |
|---------------------|--------------------------------------|--------------------|
| Create Request       | Data to create a new resource       | Client → Server    |
| Update Request       | Data to fully update a resource     | Client → Server    |
| Patch Request        | Data to partially update            | Client → Server    |
| Filter Request       | Query parameters for searching      | Client → Server    |
| Response DTO         | Resource data returned to client    | Server → Client    |
| ApiResponse<T>       | Standard wrapper with success/error | Server → Client    |
| PagedResponse<T>     | Paginated list with metadata        | Server → Client    |
| Problem Details      | Standardized error format (RFC7807) | Server → Client    |
