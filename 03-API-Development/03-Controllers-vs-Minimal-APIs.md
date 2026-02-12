# Controllers vs Minimal APIs

## Side-by-Side Comparison

### Same Endpoint — Two Approaches

```csharp
// ============ CONTROLLER APPROACH ============
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    private readonly IProductService _service;

    public ProductsController(IProductService service) => _service = service;

    [HttpGet]
    public async Task<IActionResult> GetAll([FromQuery] int page = 1)
    {
        var products = await _service.GetAllAsync(page);
        return Ok(products);
    }

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var product = await _service.GetByIdAsync(id);
        return product is not null ? Ok(product) : NotFound();
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateProductRequest request)
    {
        var product = await _service.CreateAsync(request);
        return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
    }
}

// ============ MINIMAL API APPROACH ============
var products = app.MapGroup("/api/products");

products.MapGet("/", async (int page, IProductService service) =>
{
    var result = await service.GetAllAsync(page);
    return Results.Ok(result);
});

products.MapGet("/{id}", async (int id, IProductService service) =>
{
    var product = await service.GetByIdAsync(id);
    return product is not null ? Results.Ok(product) : Results.NotFound();
});

products.MapPost("/", async (CreateProductRequest request, IProductService service) =>
{
    var product = await service.CreateAsync(request);
    return Results.Created($"/api/products/{product.Id}", product);
});
```

---

## Feature Comparison

| Feature                        | Controllers                    | Minimal APIs                   |
|-------------------------------|--------------------------------|--------------------------------|
| **Boilerplate**               | More (class, inheritance, attributes) | Less (lambdas, direct)   |
| **Organization**              | One class per resource         | Route groups or Carter modules |
| **Model Validation**          | Automatic with `[ApiController]` | Manual or endpoint filters   |
| **Filters/Middleware**        | Action filters, result filters | Endpoint filters               |
| **Dependency Injection**      | Constructor injection          | Parameter injection            |
| **Model Binding**             | Rich (`[FromBody]`, `[FromForm]`, etc.) | Simpler, auto-inferred  |
| **Swagger/OpenAPI**           | Full support out of the box    | Supported with metadata        |
| **Testing**                   | Easy to unit test              | Slightly different setup       |
| **Performance**               | Slightly slower (more middleware) | Slightly faster              |
| **Learning Curve**            | Familiar MVC pattern           | Newer, simpler syntax          |
| **Large Projects**            | Better organization            | Can get messy without structure |
| **Content Negotiation**       | Built-in                       | Manual                         |

---

## When to Use Controllers

Choose controllers when:

- **Large API** with many endpoints and complex logic
- **Team familiarity** — team knows MVC pattern
- **Advanced features** needed: action filters, model binding, content negotiation
- **Consistent patterns** across a large codebase
- **Complex validation** with automatic model state handling

```csharp
// Controllers shine with complex scenarios:
[ApiController]
[Route("api/[controller]")]
[Authorize(Roles = "Admin")]                              // Auth at class level
[ServiceFilter(typeof(AuditLogFilter))]                   // Filters
[ResponseCache(Duration = 60)]                            // Caching
public class AdminProductsController : ControllerBase
{
    [HttpPost]
    [Consumes("application/json", "multipart/form-data")] // Content types
    [ProducesResponseType(typeof(ProductResponse), 201)]  // OpenAPI docs
    [ProducesResponseType(typeof(ValidationProblem), 400)]
    [RequestSizeLimit(10_000_000)]                        // Size limits
    public async Task<IActionResult> Create(
        [FromBody] CreateProductRequest request)
    {
        // Automatic model validation
        // Complex model binding
        // Rich ActionResult helpers
    }
}
```

---

## When to Use Minimal APIs

Choose Minimal APIs when:

- **Small to medium APIs** or microservices
- **Rapid prototyping** — get endpoints running fast
- **Performance-critical** — less overhead
- **Simple CRUD** with straightforward logic
- **Serverless functions** or lightweight services

```csharp
// Minimal APIs shine for simplicity:
var app = builder.Build();

app.MapGet("/api/health", () => Results.Ok(new { Status = "Healthy" }));

app.MapGet("/api/products", async (AppDbContext db) =>
    await db.Products.ToListAsync());

app.MapGet("/api/products/{id}", async (int id, AppDbContext db) =>
    await db.Products.FindAsync(id) is Product p
        ? Results.Ok(p)
        : Results.NotFound());
```

---

## Hybrid Approach (Best of Both)

You can use **both** in the same project:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddControllers();  // Enable controllers
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

app.UseSwagger();
app.UseSwaggerUI();
app.UseAuthorization();

// Controllers for complex resources
app.MapControllers();

// Minimal APIs for simple endpoints
app.MapGet("/api/health", () => Results.Ok(new { Status = "Healthy" }));
app.MapGet("/api/version", () => Results.Ok(new { Version = "1.0.0" }));

app.Run();
```

---

## Decision Matrix

```
Is your API large with 10+ resources?
├── YES → Controllers (or Carter for organized Minimal)
└── NO
    ├── Is it a microservice or simple CRUD?
    │   ├── YES → Minimal APIs
    │   └── NO → Controllers
    ├── Do you need advanced filters/model binding?
    │   ├── YES → Controllers
    │   └── NO → Minimal APIs
    └── Is performance critical (high-throughput)?
        ├── YES → Minimal APIs
        └── NO → Either works, choose based on team preference
```

---

## Summary

| Aspect           | Controllers                  | Minimal APIs                 |
|-----------------|------------------------------|------------------------------|
| Best for         | Large, complex APIs          | Small APIs, microservices    |
| Code style       | Class-based, OOP             | Functional, lambda-based     |
| Boilerplate      | More                         | Less                         |
| Performance      | Good                         | Slightly better              |
| Organization     | Built-in (one class = one resource) | Needs route groups/Carter |
| Validation       | Automatic                    | Manual setup needed          |
| Recommendation   | Default choice for most APIs | Great for simple services    |
