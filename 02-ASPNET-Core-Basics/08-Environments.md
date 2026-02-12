# Environments (Development, Staging, Production)

## What Are Environments?

ASP.NET Core uses **environments** to change application behavior based on where it's running. The three standard environments are:

| Environment    | Purpose                                        | Typical Settings                    |
|---------------|------------------------------------------------|-------------------------------------|
| `Development` | Local machine, debugging                       | Detailed errors, Swagger, debug logs|
| `Staging`     | Pre-production testing, mirrors production     | Reduced logging, no Swagger         |
| `Production`  | Live, real users                               | Minimal logging, no dev tools       |

---

## How Environments Work

The environment is determined by the `ASPNETCORE_ENVIRONMENT` environment variable.

### Setting the Environment

**launchSettings.json (Development):**
```json
{
  "profiles": {
    "https": {
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

**Command line:**
```bash
# Windows
set ASPNETCORE_ENVIRONMENT=Production && dotnet run

# Linux/Mac
ASPNETCORE_ENVIRONMENT=Production dotnet run

# .NET CLI
dotnet run --environment Production
```

**Docker:**
```dockerfile
ENV ASPNETCORE_ENVIRONMENT=Production
```

**Azure App Service:**
Set in Application Settings → `ASPNETCORE_ENVIRONMENT` = `Production`

---

## Checking the Environment in Code

### In Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// Method 1: Environment checks
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
    app.UseDeveloperExceptionPage();  // Detailed error page
}

if (app.Environment.IsStaging())
{
    // Staging-specific middleware
}

if (app.Environment.IsProduction())
{
    app.UseExceptionHandler("/error");  // Generic error page
    app.UseHsts();
}

// Check for custom environment
if (app.Environment.IsEnvironment("Testing"))
{
    // Testing-specific setup
}

// Get the name
string envName = app.Environment.EnvironmentName;  // "Development", "Production", etc.
```

### In Services (via IWebHostEnvironment)

```csharp
public class EmailService : IEmailService
{
    private readonly IWebHostEnvironment _env;

    public EmailService(IWebHostEnvironment env)
    {
        _env = env;
    }

    public async Task SendEmailAsync(string to, string subject, string body)
    {
        if (_env.IsDevelopment())
        {
            // Don't actually send emails in development
            Console.WriteLine($"[DEV EMAIL] To: {to}, Subject: {subject}");
            return;
        }

        // Actually send the email in staging/production
        await _smtpClient.SendAsync(to, subject, body);
    }
}
```

### In Controllers

```csharp
[ApiController]
[Route("api/[controller]")]
public class DebugController : ControllerBase
{
    private readonly IWebHostEnvironment _env;

    public DebugController(IWebHostEnvironment env) => _env = env;

    [HttpGet("info")]
    public IActionResult GetInfo()
    {
        if (!_env.IsDevelopment())
            return NotFound(); // Hide in production

        return Ok(new
        {
            Environment = _env.EnvironmentName,
            ContentRoot = _env.ContentRootPath,
            WebRoot = _env.WebRootPath
        });
    }
}
```

---

## Environment-Specific Configuration

Configuration files are loaded based on the environment:

```
appsettings.json                    ← Always loaded (base)
appsettings.Development.json        ← Loaded when ASPNETCORE_ENVIRONMENT=Development
appsettings.Staging.json            ← Loaded when ASPNETCORE_ENVIRONMENT=Staging
appsettings.Production.json         ← Loaded when ASPNETCORE_ENVIRONMENT=Production
```

### Example: Different Logging Per Environment

**appsettings.json (base):**
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
```

**appsettings.Development.json:**
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  },
  "DetailedErrors": true
}
```

**appsettings.Production.json:**
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning",
      "Microsoft.AspNetCore": "Error"
    }
  },
  "DetailedErrors": false
}
```

---

## Full Program.cs with Environment Handling

```csharp
var builder = WebApplication.CreateBuilder(args);

// Services that are always registered
builder.Services.AddControllers();
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// Environment-specific service registration
if (builder.Environment.IsDevelopment())
{
    builder.Services.AddEndpointsApiExplorer();
    builder.Services.AddSwaggerGen();
    builder.Services.AddSingleton<IEmailService, FakeEmailService>();
}
else
{
    builder.Services.AddSingleton<IEmailService, SmtpEmailService>();
}

var app = builder.Build();

// ============ DEVELOPMENT ============
if (app.Environment.IsDevelopment())
{
    // Detailed error pages with stack traces
    app.UseDeveloperExceptionPage();

    // Swagger API documentation
    app.UseSwagger();
    app.UseSwaggerUI(options =>
    {
        options.SwaggerEndpoint("/swagger/v1/swagger.json", "My API v1");
    });

    // Seed development data
    using var scope = app.Services.CreateScope();
    var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    await context.Database.MigrateAsync();
    await DbSeeder.SeedDevelopmentDataAsync(context);
}

// ============ STAGING ============
if (app.Environment.IsStaging())
{
    app.UseExceptionHandler("/error");
    // Swagger available in staging for QA testing
    app.UseSwagger();
    app.UseSwaggerUI();
}

// ============ PRODUCTION ============
if (app.Environment.IsProduction())
{
    // Generic error handler (no details exposed)
    app.UseExceptionHandler("/error");
    app.UseHsts();                      // HTTP Strict Transport Security
}

// ============ ALWAYS (all environments) ============
app.UseHttpsRedirection();
app.UseCors();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

---

## Development vs Production Comparison

| Feature                    | Development              | Production                |
|---------------------------|--------------------------|---------------------------|
| Error details             | Full stack trace         | Generic "error occurred"  |
| Swagger                   | Enabled                  | Disabled                  |
| Logging level             | Debug/Trace              | Warning/Error             |
| Database                  | Local / SQLite           | SQL Server / PostgreSQL   |
| Email                     | Fake/Console logger      | Real SMTP                 |
| HTTPS                     | Self-signed cert OK      | Real SSL certificate      |
| CORS                      | Allow localhost           | Specific domains only     |
| Caching                   | Disabled / short TTL     | Aggressive caching        |
| Secrets                   | User Secrets             | Azure Key Vault / env vars|
| Hot reload                | Enabled                  | Disabled                  |
| Minification              | Disabled                 | Enabled                   |

---

## Custom Environments

You can create custom environments beyond the three standard ones:

```csharp
// Set via environment variable
// ASPNETCORE_ENVIRONMENT=Testing

if (app.Environment.IsEnvironment("Testing"))
{
    // Use in-memory database
    builder.Services.AddDbContext<AppDbContext>(options =>
        options.UseInMemoryDatabase("TestDb"));
}
```

---

## Best Practices

1. **Never expose detailed errors in production** — use `UseExceptionHandler`
2. **Never enable Swagger in production** — it exposes your API structure
3. **Use User Secrets for development** — never commit secrets to source control
4. **Use environment variables in production** — or a vault service
5. **Default to Production** — if `ASPNETCORE_ENVIRONMENT` is not set, treat it as production (safest default)
6. **Test in Staging** — mirror production as closely as possible

```csharp
// If no environment is set, .NET defaults to Production
// This is the safest default — no debug info leaks
```

---

## Summary

| Concept                     | Details                                          |
|----------------------------|--------------------------------------------------|
| Environment variable        | `ASPNETCORE_ENVIRONMENT`                        |
| Standard environments       | Development, Staging, Production                 |
| Check in Program.cs         | `app.Environment.IsDevelopment()`               |
| Check in services           | Inject `IWebHostEnvironment`                    |
| Config files                | `appsettings.{Environment}.json`                |
| Default (if not set)        | Production                                       |
| User Secrets                | Development-only via `dotnet user-secrets`       |
