# REST (Representational State Transfer)

## What Is REST?

REST is an **architectural style** for designing networked applications. It uses standard HTTP methods to perform CRUD operations on resources identified by URLs. REST is the most common API style for web services.

```
REST Core Idea:
  Everything is a Resource → identified by a URL
  Actions on Resources    → expressed by HTTP methods
  Representations         → JSON, XML, or other formats

  GET    /api/products       → List all products
  GET    /api/products/5     → Get product with ID 5
  POST   /api/products       → Create a new product
  PUT    /api/products/5     → Replace product 5
  PATCH  /api/products/5     → Partially update product 5
  DELETE /api/products/5     → Delete product 5
```

---

## REST Constraints

REST defines 6 architectural constraints:

| Constraint           | Description                                              |
|---------------------|----------------------------------------------------------|
| Client-Server        | Client and server are separate — independent evolution   |
| Stateless            | Each request contains all info needed — no server sessions |
| Cacheable            | Responses must define if they're cacheable               |
| Uniform Interface    | Consistent URL structure, HTTP methods, status codes     |
| Layered System       | Client doesn't know if it's talking to proxy or server   |
| Code on Demand       | Server can send executable code (optional, rarely used)  |

```
Stateless means:
  ✗ Server does NOT store: "User X is logged in" in memory
  ✓ Client sends auth token with EVERY request
  ✓ Any server instance can handle any request
```

---

## RESTful API Design in ASP.NET Core

### Resource-Based Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _productService;

    public ProductsController(IProductService productService)
        => _productService = productService;

    // GET /api/products
    [HttpGet]
    public async Task<ActionResult<PagedResult<ProductDto>>> GetAll(
        [FromQuery] int page = 1,
        [FromQuery] int pageSize = 10)
    {
        var result = await _productService.GetAllAsync(page, pageSize);
        return Ok(result);
    }

    // GET /api/products/5
    [HttpGet("{id}")]
    public async Task<ActionResult<ProductDto>> GetById(int id)
    {
        var product = await _productService.GetByIdAsync(id);
        if (product is null)
            return NotFound();
        return Ok(product);
    }

    // POST /api/products
    [HttpPost]
    public async Task<ActionResult<ProductDto>> Create(CreateProductDto dto)
    {
        var product = await _productService.CreateAsync(dto);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }

    // PUT /api/products/5
    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, UpdateProductDto dto)
    {
        var exists = await _productService.ExistsAsync(id);
        if (!exists)
            return NotFound();

        await _productService.UpdateAsync(id, dto);
        return NoContent();
    }

    // DELETE /api/products/5
    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        var exists = await _productService.ExistsAsync(id);
        if (!exists)
            return NotFound();

        await _productService.DeleteAsync(id);
        return NoContent();
    }
}
```

---

## HTTP Methods and Status Codes

### Methods

| Method  | Purpose          | Idempotent | Safe | Request Body |
|---------|-----------------|------------|------|--------------|
| GET     | Read resource    | Yes        | Yes  | No           |
| POST    | Create resource  | No         | No   | Yes          |
| PUT     | Replace resource | Yes        | No   | Yes          |
| PATCH   | Partial update   | No         | No   | Yes          |
| DELETE  | Remove resource  | Yes        | No   | No           |

```
Idempotent = calling it multiple times has the same effect as calling it once
  PUT /api/products/5 { name: "Widget" }  ← always sets name to "Widget"
  DELETE /api/products/5                   ← first call deletes, subsequent calls are no-ops

Safe = doesn't modify server state
  GET /api/products  ← only reads, never changes data
```

### Status Codes

| Code | Meaning                | When to Use                              |
|------|------------------------|------------------------------------------|
| 200  | OK                     | Successful GET, PUT, PATCH               |
| 201  | Created                | Successful POST (return Location header) |
| 204  | No Content             | Successful DELETE or PUT with no body     |
| 400  | Bad Request            | Invalid input / validation failure       |
| 401  | Unauthorized           | Missing or invalid authentication        |
| 403  | Forbidden              | Authenticated but not authorized         |
| 404  | Not Found              | Resource doesn't exist                   |
| 409  | Conflict               | Duplicate or state conflict              |
| 422  | Unprocessable Entity   | Validation error (semantic)              |
| 500  | Internal Server Error  | Unhandled exception                      |

---

## URL Design Best Practices

```
Good:
  GET    /api/products                    → List products
  GET    /api/products/5                  → Get product 5
  GET    /api/products/5/reviews          → Reviews for product 5
  GET    /api/users/123/orders            → Orders for user 123
  POST   /api/products/5/reviews          → Add review to product 5

Bad:
  GET    /api/getProducts                 → Don't put verbs in URLs
  GET    /api/product                     → Use plural nouns
  POST   /api/products/create             → HTTP method already says "create"
  GET    /api/Products                    → Use lowercase
  GET    /api/product_reviews             → Use hyphens, not underscores
```

| Rule                     | Example                              |
|-------------------------|--------------------------------------|
| Use plural nouns         | /api/products (not /api/product)     |
| Use hyphens              | /api/order-items (not /api/order_items) |
| Lowercase only           | /api/products (not /api/Products)    |
| No verbs in URLs         | POST /api/products (not /api/createProduct) |
| Nest related resources   | /api/products/5/reviews              |
| Use query strings for filtering | /api/products?category=electronics |

---

## Filtering, Sorting, and Pagination

```csharp
// GET /api/products?category=electronics&minPrice=10&sort=price&order=desc&page=2&pageSize=20
[HttpGet]
public async Task<ActionResult<PagedResult<ProductDto>>> GetAll(
    [FromQuery] string? category,
    [FromQuery] decimal? minPrice,
    [FromQuery] decimal? maxPrice,
    [FromQuery] string sort = "name",
    [FromQuery] string order = "asc",
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 10)
{
    var query = _db.Products.AsQueryable();

    // Filter
    if (!string.IsNullOrEmpty(category))
        query = query.Where(p => p.Category == category);
    if (minPrice.HasValue)
        query = query.Where(p => p.Price >= minPrice);
    if (maxPrice.HasValue)
        query = query.Where(p => p.Price <= maxPrice);

    // Sort
    query = sort.ToLower() switch
    {
        "price" => order == "desc" ? query.OrderByDescending(p => p.Price)
                                   : query.OrderBy(p => p.Price),
        "name"  => order == "desc" ? query.OrderByDescending(p => p.Name)
                                   : query.OrderBy(p => p.Name),
        _ => query.OrderBy(p => p.Name)
    };

    // Paginate
    var totalCount = await query.CountAsync();
    var items = await query
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(p => new ProductDto(p.Id, p.Name, p.Price, p.Category))
        .ToListAsync();

    return Ok(new PagedResult<ProductDto>
    {
        Items = items,
        TotalCount = totalCount,
        Page = page,
        PageSize = pageSize
    });
}
```

---

## HATEOAS (Hypermedia)

HATEOAS adds links to responses so clients can discover related actions:

```csharp
// Response with hypermedia links
{
    "id": 5,
    "name": "Laptop",
    "price": 999.99,
    "links": [
        { "rel": "self",    "href": "/api/products/5",         "method": "GET" },
        { "rel": "update",  "href": "/api/products/5",         "method": "PUT" },
        { "rel": "delete",  "href": "/api/products/5",         "method": "DELETE" },
        { "rel": "reviews", "href": "/api/products/5/reviews", "method": "GET" }
    ]
}
```

```
REST Maturity Model (Richardson):
  Level 0: Single URL, single method (RPC over HTTP)
  Level 1: Multiple resources (/products, /orders)
  Level 2: HTTP methods (GET, POST, PUT, DELETE) + status codes
  Level 3: HATEOAS — hypermedia links in responses

  Most APIs target Level 2. Level 3 is rarely used in practice.
```

---

## Content Negotiation

```csharp
// Client requests specific format via Accept header
// Accept: application/json  → JSON response
// Accept: application/xml   → XML response

builder.Services.AddControllers()
    .AddXmlSerializerFormatters();   // Support XML alongside JSON
```

---

## Versioning

```csharp
// URL versioning (most common)
[Route("api/v{version:apiVersion}/[controller]")]
[ApiVersion("1.0")]
[ApiVersion("2.0")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [MapToApiVersion("1.0")]
    public IActionResult GetV1() => Ok(new { Name = "Widget" });

    [HttpGet]
    [MapToApiVersion("2.0")]
    public IActionResult GetV2() => Ok(new { Name = "Widget", Sku = "W-001" });
}

// GET /api/v1/products → V1 response
// GET /api/v2/products → V2 response
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| REST                       | Architectural style using HTTP for resource operations |
| Resource                   | Entity identified by a URL (/api/products/5)     |
| HTTP methods               | GET (read), POST (create), PUT (replace), DELETE (remove) |
| Stateless                  | No server-side sessions — token sent with every request |
| Status codes               | 200 OK, 201 Created, 404 Not Found, etc.         |
| URL design                 | Plural nouns, lowercase, hyphens, no verbs       |
| Filtering / Pagination     | Query strings: ?page=2&sort=price                |
| HATEOAS                    | Hypermedia links in responses (Level 3 REST)     |
| Content negotiation        | Accept header determines response format         |
| Versioning                 | URL (/v1/), header, or query string              |
