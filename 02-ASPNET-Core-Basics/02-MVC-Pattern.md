# MVC Pattern (Model-View-Controller)

## What Is MVC?

MVC is an **architectural pattern** that separates an application into three interconnected components:

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT REQUEST                        │
│                     (HTTP GET /products)                      │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌───────────────────────────────────────────────────────────────┐
│  CONTROLLER                                                    │
│  ─────────────────────────────────────────────                 │
│  • Receives the request                                        │
│  • Calls the appropriate service/model                         │
│  • Returns a response (View or JSON)                           │
│  • Does NOT contain business logic                             │
│                                                                │
│  [ProductsController] → GetAll() → calls ProductService        │
└───────────────────┬──────────────────────┬────────────────────┘
                    │                      │
                    ▼                      ▼
┌──────────────────────────┐  ┌──────────────────────────┐
│  MODEL                   │  │  VIEW                    │
│  ──────────────────────  │  │  ──────────────────────  │
│  • Data + Business logic │  │  • Presentation layer    │
│  • Entities, DTOs        │  │  • HTML/Razor (MVC apps) │
│  • Validation rules      │  │  • JSON (API apps)       │
│  • Database interaction  │  │  • What the user sees    │
│                          │  │                          │
│  Product { Name, Price } │  │  { "name": "...", ... }  │
└──────────────────────────┘  └──────────────────────────┘
```

---

## MVC in ASP.NET Core

### For Web APIs (No Views)

In API development, the "View" is just the **JSON response**. The pattern becomes:

```
Request → Controller → Service/Model → JSON Response
```

### Model

The data that your application works with:

```csharp
// Entity Model (database representation)
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public string Category { get; set; } = string.Empty;
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}

// DTO Model (what the API returns)
public record ProductResponse(int Id, string Name, decimal Price, string Category);

// Request Model (what the API receives)
public record CreateProductRequest(string Name, decimal Price, string Category);
```

### Controller

Handles HTTP requests and returns responses:

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;

    public ProductsController(IProductService productService)
    {
        _productService = productService;
    }

    [HttpGet]
    public async Task<IActionResult> GetAll()
    {
        var products = await _productService.GetAllAsync();
        return Ok(products);
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        if (product is null) return NotFound();
        return Ok(product);
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductRequest request)
    {
        var product = await _productService.CreateAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }

    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, UpdateProductRequest request)
    {
        var result = await _productService.UpdateAsync(id, request);
        if (!result) return NotFound();
        return NoContent();
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        var result = await _productService.DeleteAsync(id);
        if (!result) return NotFound();
        return NoContent();
    }
}
```

### View (JSON Response)

For APIs, the "view" is the serialized response:

```json
// GET /api/products
[
    { "id": 1, "name": "Laptop", "price": 999.99, "category": "Electronics" },
    { "id": 2, "name": "Book", "price": 19.99, "category": "Education" }
]

// GET /api/products/1
{ "id": 1, "name": "Laptop", "price": 999.99, "category": "Electronics" }
```

---

## MVC vs MVC with Service Layer

### Basic MVC (Controller → Model directly)

```csharp
// ❌ Not recommended: business logic in controller
[HttpGet]
public async Task<IActionResult> GetActiveProducts()
{
    var products = await _context.Products
        .Where(p => p.IsActive && !p.IsDeleted)
        .OrderBy(p => p.Name)
        .Select(p => new ProductResponse(p.Id, p.Name, p.Price, p.Category))
        .ToListAsync();

    return Ok(products);
}
```

### MVC + Service Layer (Recommended)

```csharp
// ✅ Recommended: controller is thin, logic is in service
[HttpGet]
public async Task<IActionResult> GetActiveProducts()
{
    var products = await _productService.GetActiveProductsAsync();
    return Ok(products);
}

// Business logic lives in the service
public class ProductService : IProductService
{
    private readonly AppDbContext _context;

    public ProductService(AppDbContext context) => _context = context;

    public async Task<List<ProductResponse>> GetActiveProductsAsync()
    {
        return await _context.Products
            .Where(p => p.IsActive && !p.IsDeleted)
            .OrderBy(p => p.Name)
            .Select(p => new ProductResponse(p.Id, p.Name, p.Price, p.Category))
            .ToListAsync();
    }
}
```

---

## Controller Responsibilities (Do's and Don'ts)

### Controllers SHOULD:
- Receive HTTP requests
- Validate model state
- Call services
- Return appropriate HTTP responses
- Handle route parameters

### Controllers SHOULD NOT:
- Contain business logic
- Access the database directly (use services/repositories)
- Perform complex transformations
- Handle cross-cutting concerns (use middleware)

```csharp
// ✅ Good controller - thin and focused
[HttpPost]
public async Task<IActionResult> Register(RegisterRequest request)
{
    var result = await _authService.RegisterAsync(request);

    return result.Success
        ? CreatedAtAction(nameof(GetUser), new { id = result.Data!.Id }, result.Data)
        : BadRequest(result.Error);
}

// ❌ Bad controller - too much logic
[HttpPost]
public async Task<IActionResult> Register(RegisterRequest request)
{
    // Validation logic that belongs in a service
    if (await _context.Users.AnyAsync(u => u.Email == request.Email))
        return BadRequest("Email already exists");

    // Business logic that belongs in a service
    var hashedPassword = BCrypt.HashPassword(request.Password);
    var user = new User
    {
        Name = request.Name,
        Email = request.Email,
        PasswordHash = hashedPassword,
        CreatedAt = DateTime.UtcNow
    };

    _context.Users.Add(user);
    await _context.SaveChangesAsync();

    // Token generation that belongs in a service
    var token = GenerateJwtToken(user);

    return Ok(new { user.Id, Token = token });
}
```

---

## Common Action Results

```csharp
// 200 OK - with data
return Ok(data);

// 201 Created - resource created
return CreatedAtAction(nameof(GetById), new { id = resource.Id }, resource);

// 204 No Content - success with no body
return NoContent();

// 400 Bad Request - client error
return BadRequest("Invalid input");
return BadRequest(new { Error = "Validation failed", Details = errors });

// 401 Unauthorized - not authenticated
return Unauthorized();

// 403 Forbidden - authenticated but not authorized
return Forbid();

// 404 Not Found - resource doesn't exist
return NotFound();
return NotFound(new { Message = $"User {id} not found" });

// 409 Conflict - duplicate or state conflict
return Conflict("Email already registered");

// 500 Internal Server Error
return StatusCode(500, "An unexpected error occurred");
```

---

## Summary

| Component    | Responsibility                                    | ASP.NET Core        |
|-------------|---------------------------------------------------|---------------------|
| **Model**    | Data structure + business rules                  | Entity classes, DTOs |
| **View**     | Presentation (what client sees)                  | JSON responses       |
| **Controller** | Request handling + routing                     | `ControllerBase`     |
| **Service**  | Business logic (added layer)                     | Custom service classes|

**Key Principle:** Keep controllers thin. They should only coordinate — receive request, call service, return response.
