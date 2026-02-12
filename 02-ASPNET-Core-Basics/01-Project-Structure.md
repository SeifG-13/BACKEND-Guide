# Project Structure (Program.cs, appsettings.json)

## ASP.NET Core Project Overview

An ASP.NET Core project follows a clean, minimal structure. Understanding each file and folder is essential before writing any code.

```
MyApp/
├── Properties/
│   └── launchSettings.json      ← Development launch profiles
├── Controllers/
│   └── WeatherController.cs     ← API controllers
├── Models/
│   └── WeatherForecast.cs       ← Data models
├── wwwroot/                     ← Static files (CSS, JS, images)
├── appsettings.json             ← Base configuration
├── appsettings.Development.json ← Dev-specific config
├── appsettings.Production.json  ← Prod-specific config
├── Program.cs                   ← Application entry point
├── MyApp.csproj                 ← Project file (dependencies, settings)
└── MyApp.sln                    ← Solution file
```

---

## Program.cs — The Entry Point

Program.cs is where your application **starts, configures, and runs**. Since .NET 6, it uses **top-level statements** (no `Main` method or `Startup` class needed).

### Minimal Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

// ========== 1. REGISTER SERVICES (Dependency Injection) ==========
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// ========== 2. CONFIGURE MIDDLEWARE PIPELINE ==========
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

// ========== 3. RUN THE APPLICATION ==========
app.Run();
```

### Understanding the Two Phases

```
Program.cs has TWO distinct phases:

┌─────────────────────────────────────────┐
│  PHASE 1: builder (WebApplicationBuilder)│
│  ─────────────────────────────────────── │
│  • Register services (DI container)      │
│  • Configure logging                     │
│  • Configure settings                    │
│  • Add authentication, EF Core, etc.     │
│  • Everything with builder.Services.Add… │
└─────────────────────────────────────────┘
                    │
              builder.Build()
                    │
                    ▼
┌─────────────────────────────────────────┐
│  PHASE 2: app (WebApplication)          │
│  ─────────────────────────────────────── │
│  • Configure middleware pipeline         │
│  • app.Use…() methods                    │
│  • Map endpoints                         │
│  • Order matters here!                   │
└─────────────────────────────────────────┘
                    │
                app.Run()
                    │
                    ▼
            Application is live!
```

### Full Program.cs Example

```csharp
using Microsoft.EntityFrameworkCore;
using MyApp.Data;
using MyApp.Services;

var builder = WebApplication.CreateBuilder(args);

// --- Configuration ---
var connectionString = builder.Configuration.GetConnectionString("DefaultConnection");

// --- Services Registration ---
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Database
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

// Custom services
builder.Services.AddScoped<IUserService, UserService>();
builder.Services.AddScoped<IOrderService, OrderService>();

// Authentication
builder.Services.AddAuthentication().AddJwtBearer();
builder.Services.AddAuthorization();

// CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
        policy.WithOrigins("http://localhost:3000")
              .AllowAnyMethod()
              .AllowAnyHeader());
});

var app = builder.Build();

// --- Middleware Pipeline ---
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseCors("AllowFrontend");
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

---

## appsettings.json — Configuration

The primary configuration file for your application. Values here are loaded into the `IConfiguration` system.

### Base Configuration

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=MyAppDb;Trusted_Connection=true;TrustServerCertificate=true"
  },
  "Jwt": {
    "Secret": "your-secret-key-here-at-least-32-characters",
    "Issuer": "MyApp",
    "Audience": "MyApp",
    "ExpiryMinutes": 60
  },
  "EmailSettings": {
    "SmtpHost": "smtp.gmail.com",
    "SmtpPort": 587,
    "SenderEmail": "noreply@myapp.com",
    "SenderName": "MyApp"
  },
  "Pagination": {
    "DefaultPageSize": 10,
    "MaxPageSize": 100
  }
}
```

### Environment-Specific Overrides

`appsettings.Development.json` — only loaded in Development:
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=MyAppDb_Dev;Trusted_Connection=true;TrustServerCertificate=true"
  }
}
```

`appsettings.Production.json` — only loaded in Production:
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  }
}
```

### Configuration Loading Order (Last Wins)

```
1. appsettings.json                  ← Base (always loaded)
2. appsettings.{Environment}.json    ← Environment-specific (overrides base)
3. Environment variables             ← Overrides JSON files
4. Command-line arguments            ← Highest priority
5. User secrets (Development only)   ← For local secrets
```

### Reading Configuration in Code

```csharp
// Method 1: Direct access via IConfiguration
public class MyService
{
    private readonly IConfiguration _config;

    public MyService(IConfiguration config)
    {
        _config = config;
    }

    public void DoSomething()
    {
        var connString = _config.GetConnectionString("DefaultConnection");
        var jwtSecret = _config["Jwt:Secret"];
        var pageSize = _config.GetValue<int>("Pagination:DefaultPageSize");
    }
}

// Method 2: Options pattern (recommended - covered in detail later)
builder.Services.Configure<JwtSettings>(builder.Configuration.GetSection("Jwt"));
```

---

## .csproj File — Project Configuration

The `.csproj` file defines your project settings, target framework, and NuGet packages:

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <!-- NuGet packages -->
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="8.0.0" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.Tools" Version="8.0.0" />
    <PackageReference Include="Swashbuckle.AspNetCore" Version="6.5.0" />
    <PackageReference Include="Mapster" Version="7.4.0" />
  </ItemGroup>

</Project>
```

### Key Properties

| Property           | Description                                    |
|--------------------|------------------------------------------------|
| `Sdk`              | `Microsoft.NET.Sdk.Web` for ASP.NET Core       |
| `TargetFramework`  | .NET version (`net8.0`, `net9.0`)              |
| `Nullable`         | Enable nullable reference types                 |
| `ImplicitUsings`   | Auto-import common namespaces                   |

---

## launchSettings.json — Development Launch Profiles

Located in `Properties/launchSettings.json`, defines how the app starts during development:

```json
{
  "profiles": {
    "http": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "swagger",
      "applicationUrl": "http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    },
    "https": {
      "commandName": "Project",
      "dotnetRunMessages": true,
      "launchBrowser": true,
      "launchUrl": "swagger",
      "applicationUrl": "https://localhost:7001;http://localhost:5000",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

> **Note:** `launchSettings.json` is for **development only**. It is NOT deployed to production.

---

## Recommended Project Structure for APIs

```
MyApp/
├── Controllers/              ← API controllers
│   ├── UsersController.cs
│   ├── OrdersController.cs
│   └── ProductsController.cs
├── Models/
│   ├── Entities/             ← Database entities
│   │   ├── User.cs
│   │   ├── Order.cs
│   │   └── Product.cs
│   └── Enums/
│       └── OrderStatus.cs
├── DTOs/
│   ├── Requests/             ← Incoming data
│   │   ├── CreateUserRequest.cs
│   │   └── UpdateUserRequest.cs
│   └── Responses/            ← Outgoing data
│       ├── UserResponse.cs
│       └── ApiResponse.cs
├── Services/
│   ├── Interfaces/
│   │   ├── IUserService.cs
│   │   └── IOrderService.cs
│   ├── UserService.cs
│   └── OrderService.cs
├── Data/
│   ├── AppDbContext.cs
│   └── Configurations/      ← EF Core entity configs
│       └── UserConfiguration.cs
├── Middleware/
│   └── ExceptionMiddleware.cs
├── Extensions/               ← Service registration extensions
│   └── ServiceExtensions.cs
├── Properties/
│   └── launchSettings.json
├── appsettings.json
├── appsettings.Development.json
├── Program.cs
├── GlobalUsings.cs
└── MyApp.csproj
```

---

## Summary

| File / Folder              | Purpose                                          |
|----------------------------|--------------------------------------------------|
| `Program.cs`               | Entry point: services + middleware + run          |
| `appsettings.json`         | Base configuration (connection strings, settings) |
| `appsettings.{Env}.json`   | Environment-specific overrides                    |
| `.csproj`                  | Project settings, target framework, NuGet packages|
| `launchSettings.json`      | Development-only launch profiles and URLs         |
| `GlobalUsings.cs`          | Project-wide using directives                     |
| `Controllers/`             | API endpoint handlers                             |
| `Models/Entities/`         | Database entity classes                           |
| `DTOs/`                    | Request/Response data shapes                      |
| `Services/`                | Business logic layer                              |
| `Data/`                    | DbContext and EF configurations                   |
