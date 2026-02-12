# ASP.NET Core Basics — Quick Revision Cheat Sheet

## Project Structure
```
Program.cs          → Entry point (services + middleware)
appsettings.json    → Configuration
Controllers/        → API endpoints
Models/             → Data models
Services/           → Business logic
Middlewares/        → Custom middleware
```

## Program.cs Flow
```csharp
var builder = WebApplication.CreateBuilder(args);  // 1. Create builder
builder.Services.AddControllers();                  // 2. Register services
builder.Services.AddDbContext<AppDbContext>(...);

var app = builder.Build();                          // 3. Build app

app.UseAuthentication();                            // 4. Configure middleware (ORDER MATTERS)
app.UseAuthorization();
app.MapControllers();                               // 5. Map endpoints

app.Run();                                          // 6. Start
```

## Middleware Pipeline (Order Matters!)
```
Request → Exception Handler → HTTPS Redirect → Static Files
        → CORS → Authentication → Authorization → Endpoints → Response
```
```csharp
// Custom middleware
app.Use(async (context, next) => {
    // Before
    await next();
    // After
});
```

## Routing
```csharp
[Route("api/[controller]")]                        // Attribute routing
[HttpGet("{id}")]                                   // /api/products/5
[HttpGet("search")]                                 // /api/products/search?q=test

// Constraints
[HttpGet("{id:int:min(1)}")]                        // Must be int >= 1
[HttpGet("{slug:regex(^[a-z-]+$)}")]                // Regex constraint
```

## Controllers
```csharp
[ApiController]                                     // Auto model validation + 400
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]       public IActionResult GetAll()    => Ok(products);
    [HttpGet("{id}")] public IActionResult Get(int id) => Ok(product);
    [HttpPost]      public IActionResult Create(Dto dto) => CreatedAtAction(...);
    [HttpPut("{id}")] public IActionResult Update(int id, Dto dto) => NoContent();
    [HttpDelete("{id}")] public IActionResult Delete(int id) => NoContent();
}
```

## Configuration
```csharp
// Read values
var value = builder.Configuration["Section:Key"];
var connStr = builder.Configuration.GetConnectionString("Default");

// Options pattern
builder.Services.Configure<SmtpSettings>(builder.Configuration.GetSection("Smtp"));

public class MyService(IOptions<SmtpSettings> options) {
    private readonly SmtpSettings _smtp = options.Value;
}
```

## Environments
```csharp
if (app.Environment.IsDevelopment())   { app.UseDeveloperExceptionPage(); }
if (app.Environment.IsProduction())    { app.UseExceptionHandler("/error"); }
// Set via: ASPNETCORE_ENVIRONMENT=Development
// Loads: appsettings.Development.json (overrides base)
```

## MVC vs MVVM
```
MVC:  Model ← Controller → View       (server-rendered, Razor)
MVVM: Model ← ViewModel → View        (Blazor, data binding)
API:  Model ← Controller → JSON       (most common for backends)
```
