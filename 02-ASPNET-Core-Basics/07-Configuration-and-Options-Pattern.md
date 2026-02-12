# Configuration & Options Pattern

## Configuration System Overview

ASP.NET Core has a flexible configuration system that reads settings from multiple sources and merges them into a single `IConfiguration` object.

```
┌────────────────────────────────────────┐
│         IConfiguration                  │
│    (Unified access to all settings)     │
├────────────────────────────────────────┤
│  Source 1: appsettings.json            │  ← Base settings
│  Source 2: appsettings.{Env}.json      │  ← Environment overrides
│  Source 3: User Secrets                │  ← Dev-only secrets
│  Source 4: Environment Variables       │  ← Server/container config
│  Source 5: Command-line args           │  ← Highest priority
└────────────────────────────────────────┘
     Later sources override earlier ones
```

---

## Reading Configuration

### Direct Access via IConfiguration

```csharp
// appsettings.json
{
    "AppName": "MyStore",
    "MaxRetries": 3,
    "ConnectionStrings": {
        "DefaultConnection": "Server=localhost;Database=MyDb"
    },
    "Jwt": {
        "Secret": "my-super-secret-key-32-characters",
        "Issuer": "MyApp",
        "ExpiryMinutes": 60
    },
    "AllowedOrigins": [ "http://localhost:3000", "https://myapp.com" ]
}
```

```csharp
public class MyService
{
    private readonly IConfiguration _config;

    public MyService(IConfiguration config)
    {
        _config = config;
    }

    public void ReadSettings()
    {
        // Simple values
        string appName = _config["AppName"];                    // "MyStore"
        int maxRetries = _config.GetValue<int>("MaxRetries");   // 3

        // Nested values (use colon separator)
        string secret = _config["Jwt:Secret"];
        string issuer = _config["Jwt:Issuer"];
        int expiry = _config.GetValue<int>("Jwt:ExpiryMinutes");

        // Connection strings (special helper)
        string connStr = _config.GetConnectionString("DefaultConnection");

        // Arrays
        var origins = _config.GetSection("AllowedOrigins").Get<string[]>();

        // Get entire section as an object
        var jwtSection = _config.GetSection("Jwt");
    }
}
```

### Problems with Direct IConfiguration

```csharp
// ❌ Problems:
_config["Jwt:Secret"]      // Returns string? — no type safety
_config["Jwt:Secrt"]       // Typo — no compile error, just null at runtime
_config.GetValue<int>("X") // If "X" doesn't exist, returns 0 silently
// No validation, no IntelliSense, hard to test
```

---

## Options Pattern (The Right Way)

The Options Pattern maps configuration sections to **strongly-typed classes**. This gives you type safety, validation, IntelliSense, and testability.

### Step 1: Define Settings Classes

```csharp
public class JwtSettings
{
    public const string SectionName = "Jwt";

    public string Secret { get; set; } = string.Empty;
    public string Issuer { get; set; } = string.Empty;
    public string Audience { get; set; } = string.Empty;
    public int ExpiryMinutes { get; set; } = 60;
}

public class EmailSettings
{
    public const string SectionName = "EmailSettings";

    public string SmtpHost { get; set; } = string.Empty;
    public int SmtpPort { get; set; } = 587;
    public string SenderEmail { get; set; } = string.Empty;
    public string SenderName { get; set; } = string.Empty;
    public string? Password { get; set; }
}

public class PaginationSettings
{
    public const string SectionName = "Pagination";

    public int DefaultPageSize { get; set; } = 10;
    public int MaxPageSize { get; set; } = 100;
}
```

### Step 2: Register in Program.cs

```csharp
// Bind configuration sections to typed objects
builder.Services.Configure<JwtSettings>(
    builder.Configuration.GetSection(JwtSettings.SectionName));

builder.Services.Configure<EmailSettings>(
    builder.Configuration.GetSection(EmailSettings.SectionName));

builder.Services.Configure<PaginationSettings>(
    builder.Configuration.GetSection(PaginationSettings.SectionName));
```

### Step 3: Inject and Use

```csharp
public class AuthService
{
    private readonly JwtSettings _jwtSettings;

    // IOptions<T> - read once at startup, never changes
    public AuthService(IOptions<JwtSettings> jwtOptions)
    {
        _jwtSettings = jwtOptions.Value;
    }

    public string GenerateToken(User user)
    {
        var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwtSettings.Secret));
        // Use _jwtSettings.Issuer, _jwtSettings.ExpiryMinutes, etc.
        // Full IntelliSense, compile-time type checking!
    }
}
```

---

## IOptions vs IOptionsSnapshot vs IOptionsMonitor

| Interface            | Lifetime    | Reloads on change? | Use in          |
|---------------------|-------------|---------------------|-----------------|
| `IOptions<T>`       | Singleton   | No                  | Singleton services |
| `IOptionsSnapshot<T>` | Scoped   | Yes (per request)   | Scoped/Transient services |
| `IOptionsMonitor<T>` | Singleton | Yes (live callback) | Background services |

```csharp
// IOptions<T> — Most common for APIs
// Read ONCE when the service is created. Does NOT update if config changes.
public class UserService
{
    private readonly PaginationSettings _settings;

    public UserService(IOptions<PaginationSettings> options)
    {
        _settings = options.Value;
    }
}

// IOptionsSnapshot<T> — Updates per-request
// Reads fresh values for each HTTP request. Use when config might change.
public class ReportService
{
    private readonly EmailSettings _emailSettings;

    public ReportService(IOptionsSnapshot<EmailSettings> options)
    {
        _emailSettings = options.Value;
    }
}

// IOptionsMonitor<T> — Live updates with callbacks
// Notifies you when config changes. Great for background services.
public class CacheService
{
    private CacheSettings _settings;

    public CacheService(IOptionsMonitor<CacheSettings> monitor)
    {
        _settings = monitor.CurrentValue;

        monitor.OnChange(newSettings =>
        {
            _settings = newSettings;
            Console.WriteLine("Cache settings updated!");
        });
    }
}
```

---

## Options Validation

Validate settings at startup so the app fails fast if configuration is wrong:

### Data Annotations Validation

```csharp
public class JwtSettings
{
    public const string SectionName = "Jwt";

    [Required(ErrorMessage = "JWT Secret is required")]
    [MinLength(32, ErrorMessage = "JWT Secret must be at least 32 characters")]
    public string Secret { get; set; } = string.Empty;

    [Required]
    public string Issuer { get; set; } = string.Empty;

    [Required]
    public string Audience { get; set; } = string.Empty;

    [Range(1, 1440, ErrorMessage = "Expiry must be between 1 and 1440 minutes")]
    public int ExpiryMinutes { get; set; } = 60;
}

// Register with validation
builder.Services
    .AddOptions<JwtSettings>()
    .Bind(builder.Configuration.GetSection(JwtSettings.SectionName))
    .ValidateDataAnnotations()
    .ValidateOnStart();  // ← Validates immediately on startup!
```

### Fluent Validation

```csharp
builder.Services
    .AddOptions<EmailSettings>()
    .Bind(builder.Configuration.GetSection(EmailSettings.SectionName))
    .Validate(settings =>
    {
        if (string.IsNullOrEmpty(settings.SmtpHost))
            return false;
        if (settings.SmtpPort is < 1 or > 65535)
            return false;
        return true;
    }, "Email settings are invalid")
    .ValidateOnStart();
```

---

## Named Options

When you need multiple instances of the same settings type:

```csharp
// appsettings.json
{
    "Storage": {
        "Images": {
            "Container": "images",
            "MaxSizeMb": 10
        },
        "Documents": {
            "Container": "documents",
            "MaxSizeMb": 50
        }
    }
}

public class StorageSettings
{
    public string Container { get; set; } = string.Empty;
    public int MaxSizeMb { get; set; }
}

// Register named options
builder.Services.Configure<StorageSettings>("Images",
    builder.Configuration.GetSection("Storage:Images"));
builder.Services.Configure<StorageSettings>("Documents",
    builder.Configuration.GetSection("Storage:Documents"));

// Use with IOptionsSnapshot (supports named options)
public class FileService
{
    private readonly StorageSettings _imageSettings;
    private readonly StorageSettings _docSettings;

    public FileService(IOptionsSnapshot<StorageSettings> options)
    {
        _imageSettings = options.Get("Images");
        _docSettings = options.Get("Documents");
    }
}
```

---

## Extension Method Pattern for Clean Registration

```csharp
// Extensions/ServiceExtensions.cs
public static class ServiceExtensions
{
    public static IServiceCollection AddAppSettings(
        this IServiceCollection services, IConfiguration config)
    {
        services.AddOptions<JwtSettings>()
            .Bind(config.GetSection(JwtSettings.SectionName))
            .ValidateDataAnnotations()
            .ValidateOnStart();

        services.AddOptions<EmailSettings>()
            .Bind(config.GetSection(EmailSettings.SectionName))
            .ValidateDataAnnotations()
            .ValidateOnStart();

        services.AddOptions<PaginationSettings>()
            .Bind(config.GetSection(PaginationSettings.SectionName))
            .ValidateDataAnnotations()
            .ValidateOnStart();

        return services;
    }
}

// Program.cs — clean and organized
builder.Services.AddAppSettings(builder.Configuration);
```

---

## User Secrets (Development)

Store sensitive data locally without putting it in source control:

```bash
# Initialize secrets for the project
dotnet user-secrets init

# Set a secret
dotnet user-secrets set "Jwt:Secret" "my-super-secret-development-key-32chars"
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;..."

# List all secrets
dotnet user-secrets list

# Remove a secret
dotnet user-secrets remove "Jwt:Secret"
```

Secrets are stored at:
- Windows: `%APPDATA%\Microsoft\UserSecrets\<user_secrets_id>\secrets.json`
- Linux/Mac: `~/.microsoft/usersecrets/<user_secrets_id>/secrets.json`

---

## Summary

| Approach                | Use Case                                        |
|------------------------|-------------------------------------------------|
| `IConfiguration`       | Quick access, prototyping (not recommended long-term) |
| `IOptions<T>`          | Standard: read once, never changes              |
| `IOptionsSnapshot<T>`  | Per-request reload of settings                  |
| `IOptionsMonitor<T>`   | Live updates with change callback               |
| `ValidateOnStart()`    | Fail fast if config is invalid                  |
| User Secrets            | Development-only sensitive values               |
| Environment Variables   | Production secrets and per-server config        |
