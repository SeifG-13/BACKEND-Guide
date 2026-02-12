# Minimal APIs & Carter

## What Are Minimal APIs?

Minimal APIs (introduced in .NET 6) let you build HTTP endpoints **without controllers**. You define routes directly in `Program.cs` using a fluent syntax.

```csharp
// Traditional Controller approach
[ApiController]
[Route("api/[controller]")]
public class HelloController : ControllerBase
{
    [HttpGet]
    public IActionResult Get() => Ok("Hello World");
}

// Minimal API approach — same thing, much less code
app.MapGet("/api/hello", () => "Hello World");
```

---

## Basic Minimal API Setup

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

// Define endpoints
app.MapGet("/", () => "Welcome to the API");

app.MapGet("/api/hello/{name}", (string name) => $"Hello, {name}!");

app.Run();
```

---

## HTTP Methods

```csharp
app.MapGet("/api/products", GetAllProducts);        // GET
app.MapGet("/api/products/{id}", GetProductById);    // GET with param
app.MapPost("/api/products", CreateProduct);         // POST
app.MapPut("/api/products/{id}", UpdateProduct);     // PUT
app.MapPatch("/api/products/{id}", PatchProduct);    // PATCH
app.MapDelete("/api/products/{id}", DeleteProduct);  // DELETE
```

---

## Parameter Binding

Minimal APIs automatically bind parameters from different sources:

```csharp
// Route parameters
app.MapGet("/api/users/{id}", (int id) => $"User {id}");

// Query string
app.MapGet("/api/search", (string? q, int page, int pageSize) =>
    $"Search: {q}, Page: {page}, Size: {pageSize}");
// GET /api/search?q=laptop&page=1&pageSize=10

// Request body (POST/PUT)
app.MapPost("/api/products", (CreateProductRequest request) =>
{
    // request is deserialized from JSON body
    return Results.Created($"/api/products/{1}", request);
});

// Headers
app.MapGet("/api/check", ([FromHeader(Name = "X-Api-Key")] string apiKey) =>
    $"Key: {apiKey}");

// Services from DI
app.MapGet("/api/users", async (IUserService service) =>
{
    var users = await service.GetAllAsync();
    return Results.Ok(users);
});

// HttpContext
app.MapGet("/api/info", (HttpContext context) =>
{
    var ip = context.Connection.RemoteIpAddress;
    return Results.Ok(new { IP = ip?.ToString() });
});

// CancellationToken
app.MapGet("/api/data", async (IDataService service, CancellationToken ct) =>
{
    var data = await service.GetDataAsync(ct);
    return Results.Ok(data);
});
```

---

## Returning Results

```csharp
// Simple values (auto-serialized to JSON)
app.MapGet("/api/greeting", () => "Hello");                    // 200 + text
app.MapGet("/api/number", () => 42);                           // 200 + number
app.MapGet("/api/data", () => new { Name = "Ahmed", Age = 25 }); // 200 + JSON

// Using Results helper (for status codes)
app.MapGet("/api/users/{id}", async (int id, IUserService service) =>
{
    var user = await service.GetByIdAsync(id);
    return user is not null
        ? Results.Ok(user)          // 200
        : Results.NotFound();       // 404
});

app.MapPost("/api/users", async (CreateUserRequest req, IUserService service) =>
{
    var user = await service.CreateAsync(req);
    return Results.Created($"/api/users/{user.Id}", user);  // 201
});

// TypedResults (better for OpenAPI docs)
app.MapGet("/api/users/{id}", async Task<Results<Ok<UserResponse>, NotFound>>
    (int id, IUserService service) =>
{
    var user = await service.GetByIdAsync(id);
    return user is not null
        ? TypedResults.Ok(user)
        : TypedResults.NotFound();
});

// All Results helpers
Results.Ok(data);                    // 200
Results.Created(uri, data);          // 201
Results.NoContent();                 // 204
Results.BadRequest(errors);          // 400
Results.Unauthorized();              // 401
Results.Forbid();                    // 403
Results.NotFound();                  // 404
Results.Conflict(message);           // 409
Results.Problem("detail", null, 500); // 500
Results.File(bytes, "image/png");    // File download
Results.Redirect("/new-url");        // 302
```

---

## Route Groups

Organize related endpoints under a common prefix:

```csharp
var app = builder.Build();

// Group all product endpoints
var products = app.MapGroup("/api/products");

products.MapGet("/", GetAllProducts);           // GET /api/products
products.MapGet("/{id}", GetProductById);       // GET /api/products/5
products.MapPost("/", CreateProduct);           // POST /api/products
products.MapPut("/{id}", UpdateProduct);        // PUT /api/products/5
products.MapDelete("/{id}", DeleteProduct);     // DELETE /api/products/5

// Nested groups
var admin = app.MapGroup("/api/admin").RequireAuthorization("AdminPolicy");
var adminUsers = admin.MapGroup("/users");

adminUsers.MapGet("/", GetAllUsers);            // GET /api/admin/users
adminUsers.MapDelete("/{id}", DeleteUser);      // DELETE /api/admin/users/5

// Apply filters/metadata to entire group
var api = app.MapGroup("/api")
    .AddEndpointFilter<ValidationFilter>()
    .RequireAuthorization()
    .WithTags("API");
```

---

## Endpoint Filters

Middleware-like behavior for specific endpoints:

```csharp
// Inline filter
app.MapPost("/api/products", CreateProduct)
    .AddEndpointFilter(async (context, next) =>
    {
        var request = context.GetArgument<CreateProductRequest>(0);
        if (string.IsNullOrEmpty(request.Name))
            return Results.BadRequest("Name is required");

        return await next(context);
    });

// Reusable filter class
public class ValidationFilter<T> : IEndpointFilter where T : class
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context,
        EndpointFilterDelegate next)
    {
        var request = context.GetArgument<T>(0);

        var validationContext = new ValidationContext(request);
        var results = new List<ValidationResult>();

        if (!Validator.TryValidateObject(request, validationContext, results, true))
        {
            var errors = results.ToDictionary(
                r => r.MemberNames.First(),
                r => r.ErrorMessage ?? "Invalid");

            return Results.BadRequest(errors);
        }

        return await next(context);
    }
}

// Apply to endpoint
app.MapPost("/api/products", CreateProduct)
    .AddEndpointFilter<ValidationFilter<CreateProductRequest>>();
```

---

## Full Minimal API CRUD Example

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddDbContext<AppDbContext>(o => o.UseSqlServer(
    builder.Configuration.GetConnectionString("Default")));
builder.Services.AddScoped<IProductService, ProductService>();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

// --- Product Endpoints ---
var products = app.MapGroup("/api/products").WithTags("Products");

products.MapGet("/", async (IProductService service, [AsParameters] ProductFilter filter) =>
{
    var result = await service.GetAllAsync(filter);
    return Results.Ok(result);
})
.WithName("GetProducts")
.WithSummary("Get all products with optional filtering");

products.MapGet("/{id}", async (int id, IProductService service) =>
{
    var product = await service.GetByIdAsync(id);
    return product is not null ? Results.Ok(product) : Results.NotFound();
})
.WithName("GetProduct");

products.MapPost("/", async (CreateProductRequest request, IProductService service) =>
{
    var product = await service.CreateAsync(request);
    return Results.Created($"/api/products/{product.Id}", product);
})
.WithName("CreateProduct");

products.MapPut("/{id}", async (int id, UpdateProductRequest request, IProductService service) =>
{
    var product = await service.UpdateAsync(id, request);
    return product is not null ? Results.Ok(product) : Results.NotFound();
})
.WithName("UpdateProduct");

products.MapDelete("/{id}", async (int id, IProductService service) =>
{
    var deleted = await service.DeleteAsync(id);
    return deleted ? Results.NoContent() : Results.NotFound();
})
.WithName("DeleteProduct");

app.Run();
```

---

## Carter — Organized Minimal APIs

Carter is a library that brings **modular organization** to Minimal APIs. Each module is like a controller but uses the Minimal API syntax.

### Setup

```bash
dotnet add package Carter
```

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddCarter();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();
app.UseSwagger();
app.UseSwaggerUI();
app.MapCarter();   // ← Discovers and maps all Carter modules

app.Run();
```

### Carter Module

```csharp
public class ProductsModule : ICarterModule
{
    public void AddRoutes(IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/products").WithTags("Products");

        group.MapGet("/", GetAll);
        group.MapGet("/{id}", GetById);
        group.MapPost("/", Create);
        group.MapPut("/{id}", Update);
        group.MapDelete("/{id}", Delete);
    }

    private static async Task<IResult> GetAll(IProductService service)
    {
        var products = await service.GetAllAsync();
        return Results.Ok(products);
    }

    private static async Task<IResult> GetById(int id, IProductService service)
    {
        var product = await service.GetByIdAsync(id);
        return product is not null ? Results.Ok(product) : Results.NotFound();
    }

    private static async Task<IResult> Create(
        CreateProductRequest request, IProductService service)
    {
        var product = await service.CreateAsync(request);
        return Results.Created($"/api/products/{product.Id}", product);
    }

    private static async Task<IResult> Update(
        int id, UpdateProductRequest request, IProductService service)
    {
        var product = await service.UpdateAsync(id, request);
        return product is not null ? Results.Ok(product) : Results.NotFound();
    }

    private static async Task<IResult> Delete(int id, IProductService service)
    {
        var deleted = await service.DeleteAsync(id);
        return deleted ? Results.NoContent() : Results.NotFound();
    }
}
```

### Carter with FluentValidation

```csharp
// Install: dotnet add package FluentValidation

public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductRequestValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(100);
        RuleFor(x => x.Price).GreaterThan(0);
        RuleFor(x => x.Category).NotEmpty();
    }
}

// Carter validates automatically when validators are registered
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

---

## Summary

| Feature              | Minimal APIs                        | Carter                              |
|---------------------|-------------------------------------|-------------------------------------|
| Setup               | Built-in, no package needed         | `dotnet add package Carter`         |
| Organization        | `Program.cs` or route groups        | Separate module classes             |
| Syntax              | Lambda-based, fluent                | Module-based, structured            |
| Validation          | Manual or endpoint filters          | FluentValidation integration        |
| Best for            | Small APIs, microservices           | Medium APIs needing organization    |
| DI                  | Automatic parameter injection       | Same as Minimal APIs                |
