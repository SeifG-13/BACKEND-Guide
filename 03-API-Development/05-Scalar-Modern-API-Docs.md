# Scalar (Modern API Documentation)

## What Is Scalar?

Scalar is a **modern, beautiful alternative** to Swagger UI for displaying OpenAPI documentation. It reads the same OpenAPI/Swagger JSON spec but provides a much better developer experience with a cleaner design, better search, and code examples in multiple languages.

```
Swagger UI  →  Traditional, functional, looks dated
Scalar      →  Modern, beautiful, better UX
```

Both read the same OpenAPI spec — you just swap the UI layer.

---

## Setup

### Install the Package

```bash
dotnet add package Scalar.AspNetCore
```

### Configure in Program.cs

```csharp
using Scalar.AspNetCore;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddOpenApi();   // .NET 9+ built-in OpenAPI support
// Or: builder.Services.AddEndpointsApiExplorer(); builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    // Option A: With .NET 9+ built-in OpenAPI
    app.MapOpenApi();
    app.MapScalarApiReference();    // Available at /scalar/v1

    // Option B: With Swashbuckle (pre .NET 9)
    app.UseSwagger(options =>
    {
        options.RouteTemplate = "openapi/{documentName}.json";
    });
    app.MapScalarApiReference();
}

app.MapControllers();
app.Run();
```

Visit: `https://localhost:7001/scalar/v1`

---

## Scalar vs Swagger UI

| Feature                    | Swagger UI              | Scalar                        |
|---------------------------|-------------------------|-------------------------------|
| Design                    | Functional, basic       | Modern, polished              |
| Dark mode                 | No                      | Yes (built-in)                |
| Code examples             | curl only               | 20+ languages (C#, JS, Python, etc.) |
| Search                    | Basic filter            | Full-text search              |
| Request builder           | Try it out              | Advanced request builder      |
| Authentication UI         | Basic                   | Better token management       |
| Themes                    | Limited                 | Multiple themes               |
| Markdown support          | Basic                   | Rich markdown rendering       |
| Performance               | Can be slow with large APIs | Fast, client-side rendering |

---

## Customization

```csharp
app.MapScalarApiReference(options =>
{
    options
        .WithTitle("MyStore API")
        .WithTheme(ScalarTheme.Purple)        // Theme options: Default, Moon, Purple, etc.
        .WithDarkModeToggle(true)
        .WithDefaultHttpClient(ScalarTarget.CSharp, ScalarClient.HttpClient)
        .WithPreferredScheme("Bearer");       // Default auth scheme
});
```

### Available Themes

```csharp
ScalarTheme.Default
ScalarTheme.Alternate
ScalarTheme.Moon
ScalarTheme.Purple
ScalarTheme.Solarized
ScalarTheme.BluePlanet
ScalarTheme.Saturn
ScalarTheme.Kepler
ScalarTheme.Mars
ScalarTheme.DeepSpace
ScalarTheme.None        // No styling (bring your own CSS)
```

### Code Example Languages

Scalar auto-generates request examples in:
- C# (HttpClient, RestSharp)
- JavaScript (fetch, axios)
- Python (requests, http.client)
- Go, Java, PHP, Ruby, Swift, Kotlin
- curl, wget, PowerShell
- And more...

---

## Using with Swashbuckle

If you're already using Swashbuckle for OpenAPI generation, just add Scalar as the UI:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "MyStore API",
        Version = "v1",
        Description = "E-commerce API"
    });

    // JWT support
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Type = SecuritySchemeType.Http,
        Scheme = "Bearer",
        BearerFormat = "JWT"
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

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger(options =>
    {
        options.RouteTemplate = "openapi/{documentName}.json";
    });

    // Choose ONE (or both):
    app.UseSwaggerUI();                // Traditional Swagger UI at /swagger
    app.MapScalarApiReference();       // Scalar UI at /scalar/v1
}

app.MapControllers();
app.Run();
```

---

## Using with .NET 9 Built-in OpenAPI

.NET 9 introduced built-in OpenAPI support without Swashbuckle:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();
builder.Services.AddOpenApi();    // Built-in .NET 9

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();               // Serves spec at /openapi/v1.json
    app.MapScalarApiReference();    // Scalar UI at /scalar/v1
}

app.MapControllers();
app.Run();
```

---

## Summary

| Aspect                | Details                                        |
|-----------------------|------------------------------------------------|
| Package               | `Scalar.AspNetCore`                            |
| URL                   | `/scalar/v1` (default)                         |
| OpenAPI source        | Same spec as Swagger (Swashbuckle or built-in) |
| Key advantage         | Modern UI, multi-language code examples        |
| Themes                | 10+ built-in themes with dark mode             |
| Setup effort          | 2 lines of code                                |
| Works with            | Swashbuckle, .NET 9 built-in OpenAPI           |
