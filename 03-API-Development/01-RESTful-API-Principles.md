# RESTful API Principles

## What Is REST?

REST (Representational State Transfer) is an **architectural style** for designing networked applications. A RESTful API uses HTTP methods to perform operations on **resources** identified by URLs.

```
REST = Resources + HTTP Methods + Status Codes + Stateless Communication
```

---

## The 6 REST Constraints

| Constraint            | Description                                                  |
|----------------------|--------------------------------------------------------------|
| **Client-Server**     | Client and server are separate; they communicate via HTTP    |
| **Stateless**         | Each request contains ALL information needed; no server-side sessions |
| **Cacheable**         | Responses should indicate if they can be cached              |
| **Uniform Interface** | Consistent URL patterns, HTTP methods, and response formats  |
| **Layered System**    | Client doesn't know if it's talking to the server or a proxy |
| **Code on Demand**    | (Optional) Server can send executable code to client         |

---

## Resources & URIs

Everything in REST is a **resource** — a noun, not a verb. Resources are identified by URIs.

### URI Design Rules

```
✅ GOOD (nouns, plural):
GET    /api/users
GET    /api/users/42
GET    /api/users/42/orders
POST   /api/products
DELETE /api/orders/15

❌ BAD (verbs, actions in URL):
GET    /api/getUsers
GET    /api/getUserById?id=42
POST   /api/createProduct
POST   /api/deleteOrder/15
GET    /api/fetchAllOrders
```

### URI Naming Conventions

```
✅ Use kebab-case for multi-word resources:
/api/order-items
/api/user-profiles
/api/shipping-addresses

❌ Avoid camelCase or snake_case in URLs:
/api/orderItems
/api/order_items

✅ Use plural nouns for collections:
/api/products          (collection)
/api/products/5        (single item)

❌ Avoid singular nouns for collections:
/api/product           (unclear: one or many?)

✅ Nest related resources:
/api/users/42/orders              (orders belonging to user 42)
/api/orders/15/items              (items in order 15)
/api/categories/3/products        (products in category 3)

⚠️ Don't nest deeper than 2 levels:
❌ /api/users/42/orders/15/items/3/reviews  (too deep)
✅ /api/order-items/3/reviews               (flatten it)
```

---

## HTTP Methods (CRUD Mapping)

| HTTP Method | CRUD Operation | Description              | Request Body | Idempotent |
|-------------|---------------|--------------------------|--------------|------------|
| `GET`       | Read           | Retrieve resource(s)     | No           | Yes        |
| `POST`      | Create         | Create a new resource    | Yes          | No         |
| `PUT`       | Update (full)  | Replace entire resource  | Yes          | Yes        |
| `PATCH`     | Update (partial)| Update specific fields  | Yes          | Yes        |
| `DELETE`    | Delete         | Remove a resource        | No           | Yes        |

### What "Idempotent" Means

Calling the same request multiple times produces the **same result**:

```
GET /api/users/42      → Same user every time ✅ Idempotent
PUT /api/users/42      → Same update every time ✅ Idempotent
DELETE /api/users/42   → Deleted (or already deleted) ✅ Idempotent
POST /api/users        → Creates a NEW user each time ❌ NOT Idempotent
```

---

## HTTP Status Codes

### Success (2xx)

| Code | Name            | When to Use                                      |
|------|-----------------|--------------------------------------------------|
| 200  | OK              | GET succeeded, PUT/PATCH updated                 |
| 201  | Created         | POST created a new resource                      |
| 204  | No Content      | DELETE succeeded, or PUT with no response body   |
| 202  | Accepted        | Request accepted for async processing            |

### Client Error (4xx)

| Code | Name                | When to Use                                    |
|------|---------------------|------------------------------------------------|
| 400  | Bad Request         | Invalid input, validation errors               |
| 401  | Unauthorized        | Not authenticated (no token or invalid token)  |
| 403  | Forbidden           | Authenticated but not authorized               |
| 404  | Not Found           | Resource doesn't exist                         |
| 405  | Method Not Allowed  | HTTP method not supported for this endpoint    |
| 409  | Conflict            | Duplicate resource, state conflict             |
| 422  | Unprocessable Entity| Semantically invalid request                   |
| 429  | Too Many Requests   | Rate limit exceeded                            |

### Server Error (5xx)

| Code | Name                  | When to Use                               |
|------|-----------------------|-------------------------------------------|
| 500  | Internal Server Error | Unhandled exception                       |
| 502  | Bad Gateway           | Upstream service failed                   |
| 503  | Service Unavailable   | Server overloaded or in maintenance       |
| 504  | Gateway Timeout       | Upstream service timed out                |

---

## Full CRUD Example

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _service;

    public ProductsController(IProductService service) => _service = service;

    // GET /api/products
    // GET /api/products?category=electronics&page=2&pageSize=10
    [HttpGet]
    [ProducesResponseType(typeof(PagedResult<ProductResponse>), 200)]
    public async Task<IActionResult> GetAll([FromQuery] ProductFilter filter)
    {
        var result = await _service.GetAllAsync(filter);
        return Ok(result);  // 200
    }

    // GET /api/products/5
    [HttpGet("{id}")]
    [ProducesResponseType(typeof(ProductResponse), 200)]
    [ProducesResponseType(404)]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _service.GetByIdAsync(id);
        if (product is null) return NotFound();  // 404
        return Ok(product);  // 200
    }

    // POST /api/products
    [HttpPost]
    [ProducesResponseType(typeof(ProductResponse), 201)]
    [ProducesResponseType(400)]
    public async Task<IActionResult> Create([FromBody] CreateProductRequest request)
    {
        var product = await _service.CreateAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);  // 201
    }

    // PUT /api/products/5
    [HttpPut("{id}")]
    [ProducesResponseType(typeof(ProductResponse), 200)]
    [ProducesResponseType(404)]
    public async Task<IActionResult> Update(int id, [FromBody] UpdateProductRequest request)
    {
        var product = await _service.UpdateAsync(id, request);
        if (product is null) return NotFound();  // 404
        return Ok(product);  // 200
    }

    // PATCH /api/products/5
    [HttpPatch("{id}")]
    [ProducesResponseType(typeof(ProductResponse), 200)]
    [ProducesResponseType(404)]
    public async Task<IActionResult> Patch(int id, [FromBody] PatchProductRequest request)
    {
        var product = await _service.PatchAsync(id, request);
        if (product is null) return NotFound();  // 404
        return Ok(product);  // 200
    }

    // DELETE /api/products/5
    [HttpDelete("{id}")]
    [ProducesResponseType(204)]
    [ProducesResponseType(404)]
    public async Task<IActionResult> Delete(int id)
    {
        var deleted = await _service.DeleteAsync(id);
        if (!deleted) return NotFound();  // 404
        return NoContent();  // 204
    }
}
```

---

## Filtering, Sorting, Pagination

### Query Parameters for Collections

```
GET /api/products?category=electronics              ← Filtering
GET /api/products?sort=price&order=desc             ← Sorting
GET /api/products?page=2&pageSize=20                ← Pagination
GET /api/products?search=laptop                     ← Searching
GET /api/products?fields=id,name,price              ← Field selection

Combined:
GET /api/products?category=electronics&sort=price&order=desc&page=1&pageSize=10
```

### Pagination Response Pattern

```json
{
    "data": [
        { "id": 1, "name": "Laptop", "price": 999.99 },
        { "id": 2, "name": "Phone", "price": 699.99 }
    ],
    "pagination": {
        "currentPage": 1,
        "pageSize": 10,
        "totalPages": 5,
        "totalCount": 47,
        "hasNext": true,
        "hasPrevious": false
    }
}
```

---

## Consistent Response Format

### Wrapper Pattern

```csharp
// Success
{
    "success": true,
    "data": { ... },
    "message": null
}

// Error
{
    "success": false,
    "data": null,
    "message": "Product not found"
}

// Validation errors
{
    "success": false,
    "data": null,
    "message": "Validation failed",
    "errors": {
        "Name": ["Name is required"],
        "Price": ["Price must be greater than 0"]
    }
}
```

```csharp
public class ApiResponse<T>
{
    public bool Success { get; set; }
    public T? Data { get; set; }
    public string? Message { get; set; }

    public static ApiResponse<T> Ok(T data, string? message = null)
        => new() { Success = true, Data = data, Message = message };

    public static ApiResponse<T> Fail(string message)
        => new() { Success = false, Message = message };
}

// Usage in controller
return Ok(ApiResponse<ProductResponse>.Ok(product));
return BadRequest(ApiResponse<object>.Fail("Validation failed"));
```

---

## HATEOAS (Hypermedia)

Responses include **links** to related actions (advanced REST):

```json
{
    "id": 42,
    "name": "Laptop",
    "price": 999.99,
    "_links": {
        "self": { "href": "/api/products/42", "method": "GET" },
        "update": { "href": "/api/products/42", "method": "PUT" },
        "delete": { "href": "/api/products/42", "method": "DELETE" },
        "reviews": { "href": "/api/products/42/reviews", "method": "GET" },
        "category": { "href": "/api/categories/5", "method": "GET" }
    }
}
```

---

## REST Best Practices Summary

| Practice                          | Example                                    |
|----------------------------------|--------------------------------------------|
| Use nouns, not verbs             | `/api/users` not `/api/getUsers`           |
| Use plural names                 | `/api/products` not `/api/product`         |
| Use kebab-case                   | `/api/order-items`                         |
| Use proper HTTP methods          | GET=read, POST=create, PUT=update, DELETE=delete |
| Use proper status codes          | 201 for created, 404 for not found         |
| Support filtering & pagination   | `?page=1&pageSize=10&sort=name`           |
| Version your API                 | `/api/v1/products`                         |
| Return consistent response shape | Same wrapper for all endpoints             |
| Be stateless                     | No server-side sessions                    |
| Use HTTPS always                 | Never expose API over plain HTTP           |
