# API Development — Quick Revision Cheat Sheet

## RESTful Principles
```
GET    /api/products       → List (200)
GET    /api/products/5     → Get by ID (200 or 404)
POST   /api/products       → Create (201 + Location header)
PUT    /api/products/5     → Replace (204)
PATCH  /api/products/5     → Partial update (200)
DELETE /api/products/5     → Remove (204)

Rules: plural nouns, no verbs, lowercase, hyphens
```

## Minimal APIs vs Controllers
```csharp
// Minimal API
app.MapGet("/api/products", (AppDbContext db) => db.Products.ToListAsync());
app.MapPost("/api/products", (Product p, AppDbContext db) => { ... });

// Minimal API with Carter (grouped)
public class ProductModule : ICarterModule {
    public void AddRoutes(IEndpointRouteBuilder app) {
        app.MapGet("/api/products", GetAll);
    }
}

// Controller
[ApiController] [Route("api/[controller]")]
public class ProductsController : ControllerBase { ... }
```

## Swagger / OpenAPI
```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
app.UseSwagger();
app.UseSwaggerUI();                              // → /swagger
```

## API Versioning
```csharp
builder.Services.AddApiVersioning(o => {
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.ReportApiVersions = true;
});
// URL: /api/v1/products  |  Header: X-Api-Version: 2  |  Query: ?api-version=2
```

## Model Binding
```csharp
public IActionResult Get(
    [FromRoute] int id,                           // /api/products/{id}
    [FromQuery] string? search,                   // ?search=test
    [FromHeader(Name = "X-Api-Key")] string key,  // Header
    [FromBody] CreateProductDto dto)               // JSON body
```

## Validation (FluentValidation)
```csharp
public class CreateProductValidator : AbstractValidator<CreateProductDto> {
    public CreateProductValidator() {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(100);
        RuleFor(x => x.Price).GreaterThan(0);
        RuleFor(x => x.Email).EmailAddress();
    }
}
```

## Action Filters
```csharp
// Order: Authorization → Resource → Action → Exception → Result
public class LoggingFilter : IActionFilter {
    public void OnActionExecuting(ActionExecutingContext ctx) { }   // Before
    public void OnActionExecuted(ActionExecutedContext ctx) { }    // After
}
[ServiceFilter(typeof(LoggingFilter))]
```

## Content Negotiation
```
Client sends:  Accept: application/json → JSON response
Client sends:  Accept: application/xml  → XML response
builder.Services.AddControllers().AddXmlSerializerFormatters();
```

## Response Formatting
```csharp
return Ok(data);                                  // 200
return CreatedAtAction(nameof(Get), new {id}, data); // 201
return NoContent();                               // 204
return BadRequest(ModelState);                     // 400
return NotFound();                                // 404
return Problem("Error", statusCode: 500);         // ProblemDetails
```
