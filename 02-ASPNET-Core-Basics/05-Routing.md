# Routing (Attribute Routing & Conventional Routing)

## What Is Routing?

Routing is how ASP.NET Core **maps incoming HTTP requests to controller actions**. When a request comes in, the routing system determines which controller and which action should handle it.

```
HTTP Request: GET /api/products/5
                    │
                    ▼
         Routing System matches:
         Route template: "api/products/{id}"
                    │
                    ▼
         ProductsController.GetById(int id = 5)
```

---

## Attribute Routing (Recommended for APIs)

Define routes directly on controllers and actions using attributes:

### Controller-Level Route

```csharp
[ApiController]
[Route("api/[controller]")]    // [controller] = "Products" (without "Controller" suffix)
public class ProductsController : ControllerBase
{
    // Resolves to: /api/products
}

[Route("api/users")]           // Explicit name instead of [controller] token
public class UsersController : ControllerBase
{
    // Resolves to: /api/users
}
```

### Action-Level Routes

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]                    // GET    /api/products
    public IActionResult GetAll() { }

    [HttpGet("{id}")]            // GET    /api/products/5
    public IActionResult GetById(int id) { }

    [HttpGet("{id}/reviews")]    // GET    /api/products/5/reviews
    public IActionResult GetReviews(int id) { }

    [HttpPost]                   // POST   /api/products
    public IActionResult Create() { }

    [HttpPut("{id}")]            // PUT    /api/products/5
    public IActionResult Update(int id) { }

    [HttpDelete("{id}")]         // DELETE /api/products/5
    public IActionResult Delete(int id) { }

    [HttpGet("search")]          // GET    /api/products/search?q=laptop
    public IActionResult Search([FromQuery] string q) { }

    [HttpGet("category/{name}")]  // GET   /api/products/category/electronics
    public IActionResult GetByCategory(string name) { }
}
```

---

## Route Parameters

### Basic Parameters

```csharp
[HttpGet("{id}")]               // /api/users/42
public IActionResult Get(int id) { }

[HttpGet("{name}")]             // /api/categories/electronics
public IActionResult Get(string name) { }

// Multiple parameters
[HttpGet("{year}/{month}")]     // /api/reports/2024/12
public IActionResult Get(int year, int month) { }
```

### Route Constraints

Restrict what values a route parameter accepts:

```csharp
[HttpGet("{id:int}")]           // Only matches integers: /api/products/5
public IActionResult GetById(int id) { }

[HttpGet("{slug:alpha}")]       // Only matches letters: /api/products/laptop
public IActionResult GetBySlug(string slug) { }

[HttpGet("{id:int:min(1)}")]    // Integer >= 1
public IActionResult GetById(int id) { }

[HttpGet("{name:minlength(3):maxlength(50)}")]  // String length 3-50
public IActionResult GetByName(string name) { }
```

### Common Constraints

| Constraint          | Example                        | Matches                      |
|--------------------|---------------------------------|------------------------------|
| `int`              | `{id:int}`                     | `123`, `-1`                  |
| `long`             | `{id:long}`                    | Large integers               |
| `guid`             | `{id:guid}`                    | GUID format                  |
| `bool`             | `{active:bool}`                | `true`, `false`              |
| `decimal`          | `{price:decimal}`              | `19.99`                      |
| `double`           | `{lat:double}`                 | `30.0444`                    |
| `alpha`            | `{name:alpha}`                 | Letters only                 |
| `min(n)`           | `{age:min(18)}`                | Value >= 18                  |
| `max(n)`           | `{age:max(120)}`               | Value <= 120                 |
| `range(n,m)`       | `{age:range(18,120)}`          | 18 <= value <= 120           |
| `minlength(n)`     | `{name:minlength(2)}`          | At least 2 chars             |
| `maxlength(n)`     | `{name:maxlength(50)}`         | At most 50 chars             |
| `length(n)`        | `{code:length(6)}`             | Exactly 6 chars              |
| `length(n,m)`      | `{code:length(4,8)}`           | 4-8 chars                    |
| `regex`            | `{code:regex(^[A-Z]{{3}}$)}`  | Regex match                  |

### Optional Parameters & Defaults

```csharp
// Optional parameter (with ?)
[HttpGet("{id?}")]
public IActionResult Get(int? id)
{
    if (id is null) return Ok(GetAll());
    return Ok(GetById(id.Value));
}

// Default value
[HttpGet("{page=1}")]
public IActionResult GetPaged(int page) { }

// Catch-all parameter
[HttpGet("{**path}")]            // Matches: /api/files/images/photo.jpg
public IActionResult GetFile(string path) { }
```

---

## Query String Parameters

Query strings are NOT part of the route template — they're separate:

```csharp
// GET /api/products?page=2&pageSize=10&sort=name&order=asc
[HttpGet]
public IActionResult GetAll(
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 10,
    [FromQuery] string? sort = null,
    [FromQuery] string order = "asc")
{
    // Use parameters to filter/sort/paginate
}

// Complex query object
public class ProductFilter
{
    public string? Search { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public string? Category { get; set; }
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
}

// GET /api/products?search=laptop&minPrice=500&category=electronics&page=1
[HttpGet]
public IActionResult GetAll([FromQuery] ProductFilter filter)
{
    // All query params are bound to the filter object
}
```

---

## Conventional Routing

Used primarily for **MVC apps with views**, not typically for APIs:

```csharp
// Program.cs
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");

// Matches:
// /                    → HomeController.Index()
// /Products            → ProductsController.Index()
// /Products/Details/5  → ProductsController.Details(5)
// /Products/Create     → ProductsController.Create()
```

> **For APIs:** Always use **attribute routing**. It's more explicit and easier to maintain.

---

## Route Naming & URL Generation

### Named Routes

```csharp
[HttpGet("{id}", Name = "GetProduct")]
public IActionResult GetById(int id)
{
    var product = _service.GetById(id);
    return Ok(product);
}

[HttpPost]
public IActionResult Create(CreateProductRequest request)
{
    var product = _service.Create(request);

    // Generate URL using route name
    return CreatedAtRoute("GetProduct", new { id = product.Id }, product);
}
```

### CreatedAtAction

```csharp
[HttpGet("{id}")]
public IActionResult GetById(int id) { ... }

[HttpPost]
public IActionResult Create(CreateProductRequest request)
{
    var product = _service.Create(request);

    // Generates: Location: /api/products/5
    return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
}
```

---

## Advanced Routing Patterns

### Area Routing

```csharp
// Organize controllers by area
[Area("Admin")]
[Route("api/admin/[controller]")]
public class DashboardController : ControllerBase
{
    [HttpGet("stats")]   // GET /api/admin/dashboard/stats
    public IActionResult GetStats() { }
}
```

### API Versioning via Routes

```csharp
[Route("api/v1/[controller]")]
public class ProductsV1Controller : ControllerBase
{
    [HttpGet]   // GET /api/v1/products
    public IActionResult GetAll() { }
}

[Route("api/v2/[controller]")]
public class ProductsV2Controller : ControllerBase
{
    [HttpGet]   // GET /api/v2/products
    public IActionResult GetAll() { }
}
```

### Multiple Routes on One Action

```csharp
[HttpGet]
[HttpGet("list")]
[HttpGet("all")]
// All these work: /api/products, /api/products/list, /api/products/all
public IActionResult GetAll() { }
```

### Route Order & Priority

When multiple routes could match, ASP.NET Core uses this priority:
1. **Literal segments** over parameters (`products` > `{name}`)
2. **Constrained parameters** over unconstrained (`{id:int}` > `{id}`)
3. **More specific** routes first

```csharp
[HttpGet("featured")]        // Matches: /api/products/featured (literal)
public IActionResult GetFeatured() { }

[HttpGet("{id:int}")]        // Matches: /api/products/5 (int constraint)
public IActionResult GetById(int id) { }

[HttpGet("{slug}")]          // Matches: /api/products/laptop-pro (catch-all)
public IActionResult GetBySlug(string slug) { }
```

---

## Summary

| Feature                | Syntax                                    | Example URL                    |
|-----------------------|-------------------------------------------|--------------------------------|
| Controller route      | `[Route("api/[controller]")]`            | `/api/products`               |
| HTTP method           | `[HttpGet]`, `[HttpPost]`, etc.          | GET, POST, PUT, DELETE, PATCH |
| Route parameter       | `[HttpGet("{id}")]`                      | `/api/products/5`             |
| Constraint            | `[HttpGet("{id:int}")]`                  | Only integers                  |
| Optional              | `[HttpGet("{id?}")]`                     | Parameter can be missing       |
| Query string          | `[FromQuery] int page`                   | `?page=2&size=10`            |
| Nested route          | `[HttpGet("{id}/reviews")]`              | `/api/products/5/reviews`     |
| Named route           | `[HttpGet("{id}", Name = "GetProduct")]` | For URL generation             |
| Catch-all             | `[HttpGet("{**path}")]`                  | `/api/files/any/path/here`    |
