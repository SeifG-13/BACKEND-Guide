# DTOs (Data Transfer Objects) and Why

## What Is a DTO?

A DTO (Data Transfer Object) is a simple object used to **transfer data between layers** without exposing internal entities or database structure. DTOs define the **shape of data** sent to or received from the client.

```
Without DTOs:
  Client ←→ Controller ←→ Entity (exposes everything)

With DTOs:
  Client ←→ Controller ←→ DTO ←→ Service ←→ Entity (controlled shape)
```

---

## Why Use DTOs?

### The Problem: Returning Entities Directly

```csharp
// ❌ Returning the entity directly
[HttpGet("{id}")]
public async Task<IActionResult> GetUser(int id)
{
    var user = await _context.Users.FindAsync(id);
    return Ok(user);  // Exposes EVERYTHING
}

// The response includes:
// {
//   "id": 1,
//   "name": "John",
//   "email": "john@test.com",
//   "passwordHash": "$2a$11$...",     ← SECURITY RISK
//   "refreshToken": "abc123...",       ← SECURITY RISK
//   "createdAt": "2024-01-15",
//   "internalNotes": "VIP customer",   ← INTERNAL DATA
//   "isDeleted": false                 ← IMPLEMENTATION DETAIL
// }
```

### The Solution: DTOs

```csharp
// ✅ Return a DTO — only what the client needs
public record UserDto(int Id, string Name, string Email);

[HttpGet("{id}")]
public async Task<IActionResult> GetUser(int id)
{
    var user = await _context.Users.FindAsync(id);
    if (user is null) return NotFound();

    var dto = new UserDto(user.Id, user.Name, user.Email);
    return Ok(dto);
}

// Response:
// {
//   "id": 1,
//   "name": "John",
//   "email": "john@test.com"
// }
```

---

## Benefits of DTOs

| Benefit                | Description                                              |
|-----------------------|----------------------------------------------------------|
| Security               | Hide sensitive fields (passwords, tokens, internal IDs) |
| Decoupling             | API shape is independent of database schema             |
| Versioning             | Change entities without breaking the API                |
| Performance            | Return only needed data, avoid over-fetching            |
| Validation             | Request DTOs define exactly what the client can send    |
| Documentation          | DTOs make the API contract explicit                     |
| Serialization control  | No circular references from navigation properties       |

---

## DTO Types by Purpose

### Response DTOs (What the client receives)

```csharp
// List item — minimal data for lists/tables
public record ProductListDto(
    int Id,
    string Name,
    decimal Price,
    string CategoryName);

// Detail — full data for a single item view
public record ProductDetailDto(
    int Id,
    string Name,
    string Description,
    decimal Price,
    string CategoryName,
    List<ReviewDto> Reviews,
    DateTime CreatedAt);

// Summary — aggregated data for dashboards
public record ProductStatsDto(
    int TotalProducts,
    decimal AveragePrice,
    int ActiveCount,
    int OutOfStockCount);
```

### Request DTOs (What the client sends)

```csharp
// Create — fields needed to create a resource
public record CreateProductRequest(
    string Name,
    string? Description,
    decimal Price,
    int CategoryId);

// Update — fields that can be changed
public record UpdateProductRequest(
    string Name,
    string? Description,
    decimal Price);

// Filter/Query — parameters for searching/filtering
public record ProductFilterRequest(
    string? Search,
    int? CategoryId,
    decimal? MinPrice,
    decimal? MaxPrice,
    int Page = 1,
    int PageSize = 10);
```

---

## Records vs Classes for DTOs

```csharp
// ✅ Records — preferred for DTOs (immutable, value equality, concise)
public record ProductDto(int Id, string Name, decimal Price);

// Records with optional properties
public record CreateProductRequest(
    string Name,
    decimal Price,
    int CategoryId)
{
    public string? Description { get; init; }
    public List<string> Tags { get; init; } = [];
}

// Classes — use when you need mutable DTOs (rare)
public class UpdateProductRequest
{
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string? Description { get; set; }
}
```

| Aspect          | Record                       | Class                      |
|----------------|------------------------------|----------------------------|
| Immutability    | Immutable by default        | Mutable by default         |
| Equality        | Value-based                 | Reference-based            |
| Syntax          | Concise (positional)        | Verbose                    |
| Best for        | Response DTOs, commands     | Complex mutable requests   |

---

## DTO Naming Conventions

```
Entity:       Product
List DTO:     ProductListDto / ProductSummaryDto
Detail DTO:   ProductDetailDto / ProductDto
Create DTO:   CreateProductRequest / CreateProductCommand
Update DTO:   UpdateProductRequest / UpdateProductCommand
Filter DTO:   ProductFilter / ProductFilterRequest / GetProductsQuery
```

---

## Different DTOs for Different Endpoints

```csharp
public class Product  // Entity
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Description { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public decimal Cost { get; set; }           // Internal — never expose
    public int CategoryId { get; set; }
    public Category Category { get; set; } = null!;
    public List<Review> Reviews { get; set; } = [];
    public bool IsActive { get; set; }
    public DateTime CreatedAt { get; set; }
    public string CreatedBy { get; set; } = string.Empty;  // Internal
}

// GET /api/products → List view (minimal)
public record ProductListDto(int Id, string Name, decimal Price, string Category);

// GET /api/products/{id} → Detail view (rich)
public record ProductDetailDto(
    int Id,
    string Name,
    string Description,
    decimal Price,
    string Category,
    double AverageRating,
    int ReviewCount,
    DateTime CreatedAt);

// GET /api/admin/products/{id} → Admin view (more fields)
public record AdminProductDto(
    int Id,
    string Name,
    decimal Price,
    decimal Cost,
    decimal Margin,
    bool IsActive,
    DateTime CreatedAt,
    string CreatedBy);
```

---

## Nested DTOs

```csharp
// Avoid deep nesting — flatten where possible
public record OrderDto(
    int Id,
    DateTime OrderDate,
    string Status,
    string CustomerName,          // Flattened from Customer.Name
    string CustomerEmail,         // Flattened from Customer.Email
    List<OrderItemDto> Items,     // Nested collection
    decimal Total);

public record OrderItemDto(
    int ProductId,
    string ProductName,
    int Quantity,
    decimal UnitPrice,
    decimal LineTotal);
```

---

## DTO Validation with Data Annotations

```csharp
public record CreateProductRequest(
    [Required]
    [StringLength(200, MinimumLength = 2)]
    string Name,

    [Range(0.01, 999999.99)]
    decimal Price,

    [Required]
    [Range(1, int.MaxValue)]
    int CategoryId)
{
    [StringLength(2000)]
    public string? Description { get; init; }
}
```

---

## Common Patterns

### Pagination Wrapper

```csharp
public record PagedResult<T>(
    List<T> Items,
    int TotalCount,
    int Page,
    int PageSize)
{
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);
    public bool HasPreviousPage => Page > 1;
    public bool HasNextPage => Page < TotalPages;
}

// Usage: PagedResult<ProductListDto>
```

### API Response Wrapper

```csharp
public record ApiResponse<T>(
    bool Success,
    T? Data,
    string? Message = null,
    List<string>? Errors = null)
{
    public static ApiResponse<T> Ok(T data, string? message = null)
        => new(true, data, message);

    public static ApiResponse<T> Fail(string error)
        => new(false, default, Errors: [error]);

    public static ApiResponse<T> Fail(List<string> errors)
        => new(false, default, Errors: errors);
}
```

---

## Summary

| Concept               | Description                                      |
|----------------------|--------------------------------------------------|
| DTO                   | Object for transferring data between layers     |
| Request DTO           | What the client sends (Create/Update)           |
| Response DTO          | What the client receives (List/Detail)          |
| Record                | Preferred C# type for DTOs                      |
| Never return entities | Always map to DTOs at the API boundary          |
| One entity, many DTOs | Different views need different shapes            |
| Flat over nested      | Flatten related data where possible             |
