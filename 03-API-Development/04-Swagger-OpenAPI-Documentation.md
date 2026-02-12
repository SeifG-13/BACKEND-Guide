# Swagger / OpenAPI Documentation

## What Is OpenAPI & Swagger?

- **OpenAPI** is a **specification** — a standard format for describing REST APIs
- **Swagger** is a set of **tools** that implement the OpenAPI specification
- **Swashbuckle** is the .NET library that generates Swagger docs for ASP.NET Core

Together they give you **auto-generated, interactive API documentation** that developers can use to explore and test your API.

---

## Setup

```bash
# Already included in ASP.NET Core Web API templates
# If not, install manually:
dotnet add package Swashbuckle.AspNetCore
```

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();  // Required for Minimal APIs
builder.Services.AddSwaggerGen();            // Add Swagger generator

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();       // Serves the OpenAPI JSON at /swagger/v1/swagger.json
    app.UseSwaggerUI();     // Serves the interactive UI at /swagger
}

app.MapControllers();
app.Run();
```

Visit: `https://localhost:7001/swagger`

---

## Customizing Swagger Info

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "MyStore API",
        Version = "v1",
        Description = "E-commerce REST API built with ASP.NET Core",
        Contact = new OpenApiContact
        {
            Name = "Ahmed",
            Email = "ahmed@mystore.com",
            Url = new Uri("https://mystore.com")
        },
        License = new OpenApiLicense
        {
            Name = "MIT",
            Url = new Uri("https://opensource.org/licenses/MIT")
        }
    });
});
```

---

## Documenting Endpoints

### ProducesResponseType

Tell Swagger what status codes and types your endpoint returns:

```csharp
[HttpGet("{id}")]
[ProducesResponseType(typeof(ProductResponse), StatusCodes.Status200OK)]
[ProducesResponseType(StatusCodes.Status404NotFound)]
[ProducesResponseType(StatusCodes.Status401Unauthorized)]
public async Task<IActionResult> GetById(int id)
{
    var product = await _service.GetByIdAsync(id);
    if (product is null) return NotFound();
    return Ok(product);
}

[HttpPost]
[ProducesResponseType(typeof(ProductResponse), StatusCodes.Status201Created)]
[ProducesResponseType(typeof(ValidationProblemDetails), StatusCodes.Status400BadRequest)]
public async Task<IActionResult> Create(CreateProductRequest request)
{
    var product = await _service.CreateAsync(request);
    return CreatedAtAction(nameof(GetById), new { id = product.Id }, product);
}
```

### Tags (Grouping)

```csharp
[ApiController]
[Route("api/[controller]")]
[Tags("Products")]             // Custom group name in Swagger UI
public class ProductsController : ControllerBase { }

// For Minimal APIs
app.MapGet("/api/products", GetAll).WithTags("Products");
```

### Summary & Description

```csharp
/// <summary>
/// Gets a product by its unique identifier.
/// </summary>
/// <param name="id">The product ID</param>
/// <returns>The product if found</returns>
/// <response code="200">Returns the product</response>
/// <response code="404">Product not found</response>
[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id) { }

// For Minimal APIs
app.MapGet("/api/products/{id}", GetById)
    .WithName("GetProductById")
    .WithSummary("Gets a product by ID")
    .WithDescription("Returns a single product matching the specified ID");
```

### Enable XML Comments

In `.csproj`:
```xml
<PropertyGroup>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <NoWarn>$(NoWarn);1591</NoWarn>
</PropertyGroup>
```

In `Program.cs`:
```csharp
builder.Services.AddSwaggerGen(options =>
{
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    var xmlPath = Path.Combine(AppContext.BaseDirectory, xmlFile);
    options.IncludeXmlComments(xmlPath);
});
```

---

## Adding JWT Authentication to Swagger

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo { Title = "MyStore API", Version = "v1" });

    // Add JWT Bearer auth
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = SecuritySchemeType.Http,
        Scheme = "Bearer",
        BearerFormat = "JWT",
        In = ParameterLocation.Header,
        Description = "Enter your JWT token. Example: eyJhbGciOiJIUzI1NiIs..."
    });

    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
});
```

Now Swagger UI shows an "Authorize" button where users can paste their JWT token.

---

## Schema Customization

### Hiding Properties

```csharp
public class UserResponse
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;

    [JsonIgnore]  // Hidden from Swagger and JSON serialization
    public string PasswordHash { get; set; } = string.Empty;
}
```

### Enum as Strings

```csharp
// In Program.cs
builder.Services.AddControllers()
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
    });

// Now enums show as "Pending", "Active" instead of 0, 1
public enum OrderStatus
{
    Pending,
    Active,
    Completed,
    Cancelled
}
```

### Example Values

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.MapType<decimal>(() => new OpenApiSchema
    {
        Type = "number",
        Format = "decimal",
        Example = new OpenApiDouble(29.99)
    });
});
```

---

## Multiple API Versions in Swagger

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo { Title = "API", Version = "v1" });
    options.SwaggerDoc("v2", new OpenApiInfo { Title = "API", Version = "v2" });
});

app.UseSwaggerUI(options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "API v1");
    options.SwaggerEndpoint("/swagger/v2/swagger.json", "API v2");
});
```

---

## Swagger UI Customization

```csharp
app.UseSwaggerUI(options =>
{
    options.SwaggerEndpoint("/swagger/v1/swagger.json", "MyStore API v1");
    options.RoutePrefix = string.Empty;           // Serve at root: /
    options.DocumentTitle = "MyStore API Docs";
    options.DefaultModelsExpandDepth(-1);          // Hide schemas section
    options.DocExpansion(DocExpansion.None);        // Collapse all operations
    options.DisplayRequestDuration();              // Show request time
    options.EnableFilter();                        // Add search filter
    options.EnableTryItOutByDefault();             // Enable "Try it out" by default
});
```

---

## Summary

| Feature                    | How                                           |
|---------------------------|-----------------------------------------------|
| Add Swagger                | `AddSwaggerGen()` + `UseSwagger()`           |
| Document responses         | `[ProducesResponseType(type, statusCode)]`   |
| XML comments               | `<GenerateDocumentationFile>true</>`         |
| Group endpoints            | `[Tags("Products")]` or `.WithTags()`        |
| JWT in Swagger             | `AddSecurityDefinition` + `AddSecurityRequirement` |
| Hide properties            | `[JsonIgnore]`                               |
| Enums as strings           | `JsonStringEnumConverter`                    |
| Custom UI                  | `UseSwaggerUI(options => { ... })`           |
