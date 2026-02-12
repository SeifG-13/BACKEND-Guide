# Logging and Auditing for Security

## Why Security Logging?

Security logging tracks **who did what, when, and from where**. It enables incident detection, forensic investigation, and compliance auditing.

```
Without logging:  "Someone deleted all products" → No idea who, when, or how
With logging:     "User admin@co.com deleted product #42 at 2024-03-15 14:23 from IP 192.168.1.1"
```

---

## What to Log

### Must Log (Security Events)

```
✓ Authentication events (login, logout, failed login)
✓ Authorization failures (403 Forbidden)
✓ Account changes (password change, role change, lockout)
✓ Data modifications (create, update, delete sensitive data)
✓ Admin actions (user management, configuration changes)
✓ API errors (500 Internal Server Error)
✓ Input validation failures (potential attack probing)
✓ Rate limit violations
```

### Never Log (Sensitive Data)

```
✗ Passwords or password hashes
✗ JWT tokens or API keys
✗ Credit card numbers
✗ Social security numbers
✗ Full request bodies with sensitive data
✗ Connection strings with passwords
```

---

## Structured Logging with Serilog

```bash
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.Console
dotnet add package Serilog.Sinks.File
dotnet add package Serilog.Sinks.Seq          # Structured log viewer
```

```csharp
// Program.cs
builder.Host.UseSerilog((context, config) =>
{
    config
        .ReadFrom.Configuration(context.Configuration)
        .Enrich.FromLogContext()
        .Enrich.WithMachineName()
        .Enrich.WithEnvironmentName()
        .WriteTo.Console()
        .WriteTo.File("logs/app-.log",
            rollingInterval: RollingInterval.Day,
            retainedFileCountLimit: 30)
        .WriteTo.Seq("http://localhost:5341");  // Structured log viewer
});

// Request logging middleware
app.UseSerilogRequestLogging(options =>
{
    options.EnrichDiagnosticContext = (diagnosticContext, httpContext) =>
    {
        diagnosticContext.Set("UserId",
            httpContext.User?.FindFirst(ClaimTypes.NameIdentifier)?.Value ?? "anonymous");
        diagnosticContext.Set("ClientIp",
            httpContext.Connection.RemoteIpAddress?.ToString() ?? "unknown");
        diagnosticContext.Set("UserAgent",
            httpContext.Request.Headers.UserAgent.ToString());
    };
});
```

---

## Authentication Event Logging

```csharp
public class AuthService : IAuthService
{
    private readonly ILogger<AuthService> _logger;
    private readonly UserManager<ApplicationUser> _userManager;

    public AuthService(
        ILogger<AuthService> logger,
        UserManager<ApplicationUser> userManager)
    {
        _logger = logger;
        _userManager = userManager;
    }

    public async Task<AuthResponse> LoginAsync(LoginRequest request, string ipAddress)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);

        if (user is null)
        {
            _logger.LogWarning(
                "Login failed: user not found. Email={Email}, IP={IpAddress}",
                request.Email, ipAddress);
            throw new UnauthorizedException("Invalid credentials");
        }

        if (await _userManager.IsLockedOutAsync(user))
        {
            _logger.LogWarning(
                "Login attempt on locked account. UserId={UserId}, Email={Email}, IP={IpAddress}",
                user.Id, user.Email, ipAddress);
            throw new UnauthorizedException("Account locked");
        }

        if (!await _userManager.CheckPasswordAsync(user, request.Password))
        {
            await _userManager.AccessFailedAsync(user);
            var failCount = await _userManager.GetAccessFailedCountAsync(user);

            _logger.LogWarning(
                "Login failed: invalid password. UserId={UserId}, Email={Email}, " +
                "FailedAttempts={FailCount}, IP={IpAddress}",
                user.Id, user.Email, failCount, ipAddress);

            throw new UnauthorizedException("Invalid credentials");
        }

        // Success
        _logger.LogInformation(
            "User logged in successfully. UserId={UserId}, Email={Email}, IP={IpAddress}",
            user.Id, user.Email, ipAddress);

        // Generate tokens...
        return new AuthResponse(/* ... */);
    }

    public async Task LogoutAsync(string userId, string ipAddress)
    {
        _logger.LogInformation(
            "User logged out. UserId={UserId}, IP={IpAddress}",
            userId, ipAddress);
    }
}
```

---

## Audit Trail (Data Change Logging)

### Automatic Audit via DbContext

```csharp
public class AuditLog
{
    public int Id { get; set; }
    public string UserId { get; set; } = string.Empty;
    public string Action { get; set; } = string.Empty;         // Create, Update, Delete
    public string EntityType { get; set; } = string.Empty;     // Product, Order, etc.
    public string EntityId { get; set; } = string.Empty;
    public string? OldValues { get; set; }                     // JSON
    public string? NewValues { get; set; }                     // JSON
    public DateTime Timestamp { get; set; } = DateTime.UtcNow;
    public string IpAddress { get; set; } = string.Empty;
}
```

```csharp
public class AuditableDbContext : DbContext
{
    private readonly IHttpContextAccessor _httpContextAccessor;

    public DbSet<AuditLog> AuditLogs => Set<AuditLog>();

    public AuditableDbContext(
        DbContextOptions options,
        IHttpContextAccessor httpContextAccessor)
        : base(options)
    {
        _httpContextAccessor = httpContextAccessor;
    }

    public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        var auditEntries = OnBeforeSaveChanges();
        var result = await base.SaveChangesAsync(ct);
        await OnAfterSaveChanges(auditEntries, ct);
        return result;
    }

    private List<AuditEntry> OnBeforeSaveChanges()
    {
        ChangeTracker.DetectChanges();
        var userId = _httpContextAccessor.HttpContext?.User
            .FindFirst(ClaimTypes.NameIdentifier)?.Value ?? "system";
        var ipAddress = _httpContextAccessor.HttpContext?
            .Connection.RemoteIpAddress?.ToString() ?? "unknown";

        var auditEntries = new List<AuditEntry>();

        foreach (var entry in ChangeTracker.Entries()
            .Where(e => e.State is EntityState.Added
                      or EntityState.Modified
                      or EntityState.Deleted))
        {
            if (entry.Entity is AuditLog) continue;  // Don't audit the audit log

            var auditEntry = new AuditEntry
            {
                UserId = userId,
                IpAddress = ipAddress,
                EntityType = entry.Entity.GetType().Name,
                Action = entry.State.ToString(),
            };

            foreach (var property in entry.Properties)
            {
                if (property.IsTemporary)
                {
                    auditEntry.TemporaryProperties.Add(property);
                    continue;
                }

                var propertyName = property.Metadata.Name;

                if (property.Metadata.IsPrimaryKey())
                {
                    auditEntry.EntityId = property.CurrentValue?.ToString() ?? "";
                    continue;
                }

                switch (entry.State)
                {
                    case EntityState.Added:
                        auditEntry.NewValues[propertyName] = property.CurrentValue;
                        break;
                    case EntityState.Deleted:
                        auditEntry.OldValues[propertyName] = property.OriginalValue;
                        break;
                    case EntityState.Modified:
                        if (property.IsModified)
                        {
                            auditEntry.OldValues[propertyName] = property.OriginalValue;
                            auditEntry.NewValues[propertyName] = property.CurrentValue;
                        }
                        break;
                }
            }

            auditEntries.Add(auditEntry);
        }

        // Save audit entries that don't need generated IDs
        foreach (var entry in auditEntries.Where(e => !e.TemporaryProperties.Any()))
        {
            AuditLogs.Add(entry.ToAuditLog());
        }

        return auditEntries.Where(e => e.TemporaryProperties.Any()).ToList();
    }

    private async Task OnAfterSaveChanges(List<AuditEntry> auditEntries, CancellationToken ct)
    {
        if (!auditEntries.Any()) return;

        foreach (var entry in auditEntries)
        {
            foreach (var prop in entry.TemporaryProperties)
            {
                if (prop.Metadata.IsPrimaryKey())
                    entry.EntityId = prop.CurrentValue?.ToString() ?? "";
                else
                    entry.NewValues[prop.Metadata.Name] = prop.CurrentValue;
            }

            AuditLogs.Add(entry.ToAuditLog());
        }

        await base.SaveChangesAsync(ct);
    }
}

// Helper class
public class AuditEntry
{
    public string UserId { get; set; } = string.Empty;
    public string IpAddress { get; set; } = string.Empty;
    public string Action { get; set; } = string.Empty;
    public string EntityType { get; set; } = string.Empty;
    public string EntityId { get; set; } = string.Empty;
    public Dictionary<string, object?> OldValues { get; } = new();
    public Dictionary<string, object?> NewValues { get; } = new();
    public List<PropertyEntry> TemporaryProperties { get; } = new();

    public AuditLog ToAuditLog() => new()
    {
        UserId = UserId,
        IpAddress = IpAddress,
        Action = Action,
        EntityType = EntityType,
        EntityId = EntityId,
        OldValues = OldValues.Any() ? JsonSerializer.Serialize(OldValues) : null,
        NewValues = NewValues.Any() ? JsonSerializer.Serialize(NewValues) : null,
        Timestamp = DateTime.UtcNow
    };
}
```

---

## Log Levels for Security

```csharp
// Critical — system compromise, data breach
_logger.LogCritical("Possible SQL injection detected. Input={Input}", sanitizedInput);

// Error — failed operations that shouldn't fail
_logger.LogError("Failed to validate JWT token. Error={Error}", ex.Message);

// Warning — suspicious activity
_logger.LogWarning("5 failed login attempts for {Email} from {IP}", email, ip);
_logger.LogWarning("Authorization denied. User={UserId}, Resource={Resource}", userId, path);

// Information — successful security events
_logger.LogInformation("User {UserId} logged in from {IP}", userId, ip);
_logger.LogInformation("User {UserId} changed password", userId);

// Debug — detailed diagnostic info (development only)
_logger.LogDebug("Token validated for user {UserId}", userId);
```

---

## Sensitive Data Masking

```csharp
public static class LogSanitizer
{
    public static string MaskEmail(string email)
    {
        var parts = email.Split('@');
        if (parts.Length != 2) return "***";
        var name = parts[0];
        var masked = name.Length > 2
            ? $"{name[0]}***{name[^1]}"
            : "***";
        return $"{masked}@{parts[1]}";
        // john.doe@example.com → j***e@example.com
    }

    public static string MaskIp(string ip)
    {
        var parts = ip.Split('.');
        if (parts.Length != 4) return "***";
        return $"{parts[0]}.{parts[1]}.***.***";
        // 192.168.1.42 → 192.168.***.***
    }
}
```

---

## Summary

| What to Log              | Level        | Example                               |
|-------------------------|--------------|---------------------------------------|
| Successful login         | Information | User logged in                        |
| Failed login             | Warning     | Invalid password, X attempts          |
| Account lockout          | Warning     | Account locked after 5 failures       |
| Authorization denied     | Warning     | User tried to access admin resource   |
| Data modification        | Information | Product #42 updated by user X         |
| Data deletion            | Warning     | Product #42 deleted by user X         |
| Admin actions            | Information | Role "Admin" assigned to user X       |
| Security exception       | Error       | JWT validation failed                 |
| Suspected attack         | Critical    | Possible injection detected           |
