# Environment Variables & Configuration

## Configuration in ASP.NET Core

ASP.NET Core has a **layered configuration system** — multiple sources are merged together, with later sources overriding earlier ones. This lets you have different settings per environment without changing code.

```
Configuration sources (lowest to highest priority):
  1. appsettings.json                    ← Base settings
  2. appsettings.{Environment}.json      ← Environment-specific overrides
  3. User Secrets                        ← Local development secrets
  4. Environment variables               ← Server/container settings
  5. Command-line arguments              ← Runtime overrides
  6. Azure Key Vault                     ← Secure secrets (if configured)

Higher priority wins. Environment variables override appsettings.json.
```

---

## appsettings.json (Base Configuration)

```json
// appsettings.json — shared across all environments
{
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  },
  "AllowedHosts": "*",
  "Jwt": {
    "Issuer": "MyApp",
    "Audience": "MyAppUsers",
    "AccessTokenExpirationMinutes": 30
  },
  "Pagination": {
    "DefaultPageSize": 20,
    "MaxPageSize": 100
  }
}
```

## Per-Environment Configuration

```json
// appsettings.Development.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
      "Microsoft.EntityFrameworkCore": "Information"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=MyApp_Dev;Trusted_Connection=true;"
  },
  "Jwt": {
    "Key": "dev-secret-key-at-least-32-characters-long!"
  }
}
```

```json
// appsettings.Production.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Warning"
    }
  }
  // Connection strings and secrets come from environment variables or Key Vault
}
```

---

## Environment Variables

### Setting Environment Variables

```bash
# Windows (cmd)
set ASPNETCORE_ENVIRONMENT=Production
set ConnectionStrings__DefaultConnection=Server=prod-db;Database=MyApp;...

# Windows (PowerShell)
$env:ASPNETCORE_ENVIRONMENT = "Production"
$env:ConnectionStrings__DefaultConnection = "Server=prod-db;..."

# Linux/macOS
export ASPNETCORE_ENVIRONMENT=Production
export ConnectionStrings__DefaultConnection="Server=prod-db;..."

# Docker
docker run -e "ASPNETCORE_ENVIRONMENT=Production" \
           -e "ConnectionStrings__DefaultConnection=Server=..." \
           my-app

# Docker Compose
environment:
  - ASPNETCORE_ENVIRONMENT=Production
  - ConnectionStrings__DefaultConnection=Server=...

# Azure App Service
az webapp config appsettings set \
  --name my-app \
  --settings ConnectionStrings__DefaultConnection="Server=..."
```

### Naming Convention

```
Config key:           ConnectionStrings:DefaultConnection
Environment variable: ConnectionStrings__DefaultConnection

Use double underscore (__) to represent section nesting (:)

Examples:
  Jwt:Key                    → Jwt__Key
  Jwt:Issuer                 → Jwt__Issuer
  Logging:LogLevel:Default   → Logging__LogLevel__Default
  Email:SmtpHost             → Email__SmtpHost
```

---

## Environments

ASP.NET Core uses `ASPNETCORE_ENVIRONMENT` to determine the current environment:

```csharp
// Program.cs — environment is set automatically
var builder = WebApplication.CreateBuilder(args);

// Check environment
if (builder.Environment.IsDevelopment())
{
    // Development-only features
    app.UseDeveloperExceptionPage();
    app.UseSwagger();
    app.UseSwaggerUI();
}

if (builder.Environment.IsProduction())
{
    app.UseExceptionHandler("/error");
    app.UseHsts();
}

if (builder.Environment.IsStaging())
{
    // Staging-specific config
}

// Custom environment check
if (builder.Environment.IsEnvironment("QA"))
{
    // QA-specific config
}
```

| Environment   | `ASPNETCORE_ENVIRONMENT` | Typical Use                          |
|--------------|--------------------------|--------------------------------------|
| Development   | `Development`           | Local dev, detailed errors, Swagger  |
| Staging       | `Staging`               | Pre-production testing               |
| Production    | `Production`            | Live users, minimal logging          |

---

## User Secrets (Development Only)

Store secrets locally without committing to git:

```bash
# Initialize user secrets for your project
dotnet user-secrets init

# Set secrets
dotnet user-secrets set "Jwt:Key" "my-dev-secret-key"
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;..."
dotnet user-secrets set "SendGrid:ApiKey" "SG.dev-key"

# List secrets
dotnet user-secrets list

# Clear all secrets
dotnet user-secrets clear
```

Secrets are stored at:
- Windows: `%APPDATA%\Microsoft\UserSecrets\<user_secrets_id>\secrets.json`
- macOS/Linux: `~/.microsoft/usersecrets/<user_secrets_id>/secrets.json`

```csharp
// Automatically loaded in Development environment
// No code changes needed — it's part of the default builder
var builder = WebApplication.CreateBuilder(args);
// User secrets are already configured for Development
```

---

## Options Pattern (Strongly-Typed Configuration)

Bind configuration sections to C# classes:

```csharp
public class JwtSettings
{
    public const string SectionName = "Jwt";

    public string Key { get; set; } = string.Empty;
    public string Issuer { get; set; } = string.Empty;
    public string Audience { get; set; } = string.Empty;
    public int AccessTokenExpirationMinutes { get; set; } = 30;
}

public class EmailSettings
{
    public const string SectionName = "Email";

    public string SmtpHost { get; set; } = string.Empty;
    public int SmtpPort { get; set; } = 587;
    public string SenderEmail { get; set; } = string.Empty;
}
```

```csharp
// Program.cs — register options
builder.Services.Configure<JwtSettings>(
    builder.Configuration.GetSection(JwtSettings.SectionName));

builder.Services.Configure<EmailSettings>(
    builder.Configuration.GetSection(EmailSettings.SectionName));
```

```csharp
// Inject and use
public class TokenService
{
    private readonly JwtSettings _settings;

    public TokenService(IOptions<JwtSettings> options)
        => _settings = options.Value;

    public string GenerateToken()
    {
        var key = _settings.Key;
        var issuer = _settings.Issuer;
        // ...
    }
}
```

---

## Validation

Validate configuration at startup to catch missing values early:

```csharp
builder.Services.AddOptions<JwtSettings>()
    .BindConfiguration(JwtSettings.SectionName)
    .ValidateDataAnnotations()
    .ValidateOnStart();   // Fail at startup if invalid

public class JwtSettings
{
    [Required]
    [MinLength(32)]
    public string Key { get; set; } = string.Empty;

    [Required]
    public string Issuer { get; set; } = string.Empty;

    [Required]
    public string Audience { get; set; } = string.Empty;

    [Range(1, 1440)]
    public int AccessTokenExpirationMinutes { get; set; } = 30;
}
```

---

## Configuration Checklist per Environment

```
Development:
  ✓ appsettings.Development.json — verbose logging, local DB
  ✓ User Secrets — API keys, passwords
  ✓ ASPNETCORE_ENVIRONMENT=Development

Staging:
  ✓ Environment variables — staging DB connection, API keys
  ✓ Azure App Settings or Docker env vars
  ✓ ASPNETCORE_ENVIRONMENT=Staging

Production:
  ✓ Azure Key Vault — all secrets
  ✓ Environment variables — connection strings
  ✓ Minimal logging (Warning level)
  ✓ ASPNETCORE_ENVIRONMENT=Production
  ✗ Never commit production secrets to code
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| appsettings.json           | Base configuration for all environments          |
| appsettings.{Env}.json     | Per-environment overrides                        |
| User Secrets               | Local dev secrets (not in git)                   |
| Environment variables      | Override config in deployment (use __ for nesting)|
| `ASPNETCORE_ENVIRONMENT`   | Sets current environment (Development, Production)|
| Options pattern            | Bind config to strongly-typed classes            |
| IOptions<T>               | Inject configuration into services                |
| ValidateOnStart            | Fail fast if required config is missing          |
| Key Vault                  | Production secrets management                    |
| Priority                   | Later sources override earlier ones              |
