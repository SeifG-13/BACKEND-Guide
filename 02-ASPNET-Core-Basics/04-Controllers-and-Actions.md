# Controllers & Actions

## What Is a Controller?

A controller is a class that handles **incoming HTTP requests** and returns **responses**. Each public method in a controller is an **action** that maps to an endpoint.

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    // Each method = an action = an endpoint
    [HttpGet]           // GET    /api/users
    [HttpGet("{id}")]   // GET    /api/users/5
    [HttpPost]          // POST   /api/users
    [HttpPut("{id}")]   // PUT    /api/users/5
    [HttpDelete("{id}")] // DELETE /api/users/5
}
```

---

## ControllerBase vs Controller

| Base Class       | Use For     | Features                                   |
|-----------------|-------------|---------------------------------------------|
| `ControllerBase` | **APIs**    | OK(), NotFound(), BadRequest(), etc.       |
| `Controller`     | MVC + Views | Everything above + View(), Redirect(), etc.|

**For APIs, always inherit from `ControllerBase`.**

---

## The `[ApiController]` Attribute

Adding `[ApiController]` gives you several automatic behaviors:

```csharp
[ApiController] // ← This enables the features below
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    // 1. Automatic model validation
    //    Returns 400 automatically if model is invalid
    //    No need for: if (!ModelState.IsValid) return BadRequest();

    // 2. Automatic binding source inference
    //    [FromBody] for complex types
    //    [FromRoute] for route parameters
    //    [FromQuery] for query string parameters

    // 3. Problem details for error responses
    //    Returns RFC 7807 standardized error format
}
```

---

## Creating a Full CRUD Controller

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

    // GET /api/products
    [HttpGet]
    public async Task<IActionResult> GetAll([FromQuery] int page = 1, [FromQuery] int pageSize = 10)
    {
        var products = await _productService.GetAllAsync(page, pageSize);
        return Ok(products);
    }

    // GET /api/products/5
    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        if (product is null)
            return NotFound(new { Message = $"Product with id {id} not found" });

        return Ok(product);
    }

    // GET /api/products/search?name=laptop&minPrice=500
    [HttpGet("search")]
    public async Task<IActionResult> Search(
        [FromQuery] string? name,
        [FromQuery] decimal? minPrice,
        [FromQuery] decimal? maxPrice)
    {
        var results = await _productService.SearchAsync(name, minPrice, maxPrice);
        return Ok(results);
    }

    // POST /api/products
    [HttpPost]
    public async Task<IActionResult> Create([FromBody] CreateProductRequest request)
    {
        var product = await _productService.CreateAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }

    // PUT /api/products/5
    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateProductRequest request)
    {
        var exists = await _productService.ExistsAsync(id);
        if (!exists)
            return NotFound();

        var product = await _productService.UpdateAsync(id, request);
        return Ok(product);
    }

    // PATCH /api/products/5
    [HttpPatch("{id}")]
    public async Task<IActionResult> PartialUpdate(int id, [FromBody] PatchProductRequest request)
    {
        var product = await _productService.PatchAsync(id, request);
        if (product is null)
            return NotFound();

        return Ok(product);
    }

    // DELETE /api/products/5
    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        var deleted = await _productService.DeleteAsync(id);
        if (!deleted)
            return NotFound();

        return NoContent();
    }
}
```

---

## Action Parameters & Binding Sources

### Where Parameters Come From

```csharp
[HttpGet("{id}")]                              // FROM ROUTE: /api/users/5
public IActionResult Get(int id) { }

[HttpGet]                                      // FROM QUERY: /api/users?name=Ahmed&age=25
public IActionResult Search(string name, int age) { }

[HttpPost]                                     // FROM BODY: JSON in request body
public IActionResult Create(CreateUserRequest request) { }

[HttpGet]                                      // FROM HEADER
public IActionResult Get([FromHeader(Name = "X-Api-Key")] string apiKey) { }

[HttpPost("upload")]                           // FROM FORM
public IActionResult Upload([FromForm] IFormFile file) { }
```

### Explicit Binding Attributes

```csharp
public async Task<IActionResult> GetFiltered(
    [FromRoute] int categoryId,                // /api/categories/{categoryId}/products
    [FromQuery] string? search,                // ?search=laptop
    [FromQuery] int page = 1,                  // ?page=2
    [FromQuery] int pageSize = 10,             // ?pageSize=20
    [FromHeader(Name = "Accept-Language")] string? language = "en",
    [FromServices] ILogger<ProductsController> logger  // From DI container
)
{
    logger.LogInformation("Filtering products in category {CategoryId}", categoryId);
    // ...
}
```

---

## Action Return Types

### IActionResult (Flexible)

```csharp
// Can return different status codes
[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id)
{
    var product = await _service.GetByIdAsync(id);
    if (product is null) return NotFound();     // 404
    return Ok(product);                          // 200
}
```

### ActionResult\<T\> (Typed + Flexible)

```csharp
// Swagger knows the return type AND you can return different status codes
[HttpGet("{id}")]
[ProducesResponseType(typeof(ProductResponse), StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
public async Task<ActionResult<ProductResponse>> GetById(int id)
{
    var product = await _service.GetByIdAsync(id);
    if (product is null) return NotFound();

    return product; // Implicit Ok(product)
}
```

### Common Return Helpers

```csharp
// Success responses
return Ok(data);                    // 200 + data
return Created(uri, data);          // 201 + Location header + data
return CreatedAtAction(action, routeValues, data); // 201 + Location
return NoContent();                 // 204
return Accepted();                  // 202

// Client error responses
return BadRequest(errors);          // 400
return Unauthorized();              // 401
return Forbid();                    // 403
return NotFound();                  // 404
return Conflict(message);           // 409
return UnprocessableEntity(errors); // 422

// Server error
return StatusCode(500, message);    // 500
return Problem("detail", "instance", 500, "title"); // RFC 7807
```

---

## Model Validation

With `[ApiController]`, validation happens automatically:

```csharp
public class CreateProductRequest
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(100, MinimumLength = 2)]
    public string Name { get; set; } = string.Empty;

    [Range(0.01, 999999.99, ErrorMessage = "Price must be between 0.01 and 999999.99")]
    public decimal Price { get; set; }

    [Required]
    public string Category { get; set; } = string.Empty;

    [Url(ErrorMessage = "Must be a valid URL")]
    public string? ImageUrl { get; set; }

    [EmailAddress]
    public string? ContactEmail { get; set; }
}

// If validation fails, ASP.NET Core automatically returns:
// 400 Bad Request
// {
//   "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
//   "title": "One or more validation errors occurred.",
//   "status": 400,
//   "errors": {
//     "Name": ["Name is required"],
//     "Price": ["Price must be between 0.01 and 999999.99"]
//   }
// }
```

### Custom Validation

```csharp
public class FutureDateAttribute : ValidationAttribute
{
    protected override ValidationResult? IsValid(object? value, ValidationContext context)
    {
        if (value is DateTime date && date <= DateTime.UtcNow)
            return new ValidationResult("Date must be in the future");

        return ValidationResult.Success;
    }
}

// Usage
public class CreateEventRequest
{
    [Required]
    public string Title { get; set; } = string.Empty;

    [FutureDate]
    public DateTime StartDate { get; set; }
}
```

---

## Controller Organization Patterns

### By Feature/Resource

```
Controllers/
├── UsersController.cs       ← CRUD for users
├── OrdersController.cs      ← CRUD for orders
├── ProductsController.cs    ← CRUD for products
├── AuthController.cs        ← Login, register, refresh
└── ReportsController.cs     ← Report endpoints
```

### Nested Routes

```csharp
// /api/users/{userId}/orders
[ApiController]
[Route("api/users/{userId}/orders")]
public class UserOrdersController : ControllerBase
{
    [HttpGet]
    public async Task<IActionResult> GetUserOrders(int userId) { ... }

    [HttpGet("{orderId}")]
    public async Task<IActionResult> GetUserOrder(int userId, int orderId) { ... }

    [HttpPost]
    public async Task<IActionResult> CreateOrder(int userId, CreateOrderRequest request) { ... }
}
```

---

## Summary

| Concept              | Description                                        |
|----------------------|----------------------------------------------------|
| `ControllerBase`     | Base class for API controllers                     |
| `[ApiController]`    | Enables auto-validation, binding inference          |
| `[Route]`            | Defines the URL pattern                            |
| `[HttpGet/Post/...]` | Maps action to HTTP method                         |
| `[FromRoute]`        | Parameter from URL path                            |
| `[FromQuery]`        | Parameter from query string                        |
| `[FromBody]`         | Parameter from request body (JSON)                 |
| `[FromHeader]`       | Parameter from HTTP header                         |
| `IActionResult`      | Flexible return type for multiple status codes     |
| `ActionResult<T>`    | Typed return with status code flexibility          |
