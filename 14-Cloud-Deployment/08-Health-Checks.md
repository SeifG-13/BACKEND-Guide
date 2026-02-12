# Health Checks

## What Are Health Checks?

Health checks are **endpoints that report whether your application is running correctly**. They're used by load balancers, container orchestrators (Docker, Kubernetes), and monitoring systems to detect unhealthy instances and route traffic away from them.

```
Load Balancer:
  → GET /health on Server 1 → 200 OK (Healthy)    → Route traffic ✓
  → GET /health on Server 2 → 503 Unhealthy       → Stop traffic ✗
  → GET /health on Server 3 → 200 OK (Healthy)    → Route traffic ✓

Server 2 is automatically removed from rotation until it recovers.
```

---

## Types of Health Checks

| Type           | What It Checks                              | Endpoint       |
|---------------|---------------------------------------------|----------------|
| Liveness       | Is the app process running?                | `/health/live` |
| Readiness      | Can the app handle requests? (DB, cache)   | `/health/ready`|
| Startup        | Has the app finished initializing?          | `/health/startup`|

```
Liveness:   "Is the process alive?"  → Yes (200) or No (restart container)
Readiness:  "Can it serve requests?" → Yes (200) or No (stop sending traffic)
Startup:    "Has it finished booting?" → Yes (200) or No (wait, don't kill yet)
```

---

## Basic Setup

```csharp
// Program.cs
builder.Services.AddHealthChecks();

var app = builder.Build();

app.MapHealthChecks("/health");
```

```
GET /health → 200 OK, body: "Healthy"
```

---

## Built-In Health Check Packages

```bash
# SQL Server
dotnet add package AspNetCore.HealthChecks.SqlServer

# Redis
dotnet add package AspNetCore.HealthChecks.Redis

# PostgreSQL
dotnet add package AspNetCore.HealthChecks.Npgsql

# RabbitMQ
dotnet add package AspNetCore.HealthChecks.Rabbitmq

# Azure Blob Storage
dotnet add package AspNetCore.HealthChecks.AzureStorage

# URLs (external APIs)
dotnet add package AspNetCore.HealthChecks.Uris
```

### Register Health Checks

```csharp
builder.Services.AddHealthChecks()
    // Database
    .AddSqlServer(
        connectionString: builder.Configuration.GetConnectionString("DefaultConnection")!,
        name: "database",
        tags: ["ready"])

    // Redis
    .AddRedis(
        redisConnectionString: builder.Configuration["Redis:ConnectionString"]!,
        name: "redis",
        tags: ["ready"])

    // External API
    .AddUrlGroup(
        new Uri("https://api.stripe.com/v1"),
        name: "stripe-api",
        tags: ["ready"])

    // Custom check
    .AddCheck<DiskSpaceHealthCheck>(
        "disk-space",
        tags: ["live"]);
```

---

## Separate Liveness and Readiness Endpoints

```csharp
// Liveness: just checks if the process is alive
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live"),
    ResultStatusCodes =
    {
        [HealthStatus.Healthy] = StatusCodes.Status200OK,
        [HealthStatus.Degraded] = StatusCodes.Status200OK,
        [HealthStatus.Unhealthy] = StatusCodes.Status503ServiceUnavailable
    }
});

// Readiness: checks all dependencies (DB, Redis, external APIs)
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready"),
    ResultStatusCodes =
    {
        [HealthStatus.Healthy] = StatusCodes.Status200OK,
        [HealthStatus.Degraded] = StatusCodes.Status200OK,
        [HealthStatus.Unhealthy] = StatusCodes.Status503ServiceUnavailable
    }
});

// Full health check (all checks)
app.MapHealthChecks("/health", new HealthCheckOptions
{
    ResponseWriter = WriteDetailedResponse
});
```

---

## Custom Health Check

```csharp
public class DiskSpaceHealthCheck : IHealthCheck
{
    private readonly long _minimumFreeBytes = 500 * 1024 * 1024; // 500 MB

    public Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        var drive = new DriveInfo(Path.GetPathRoot(Environment.CurrentDirectory)!);

        if (drive.AvailableFreeSpace < _minimumFreeBytes)
        {
            return Task.FromResult(HealthCheckResult.Unhealthy(
                $"Low disk space: {drive.AvailableFreeSpace / 1024 / 1024} MB remaining"));
        }

        if (drive.AvailableFreeSpace < _minimumFreeBytes * 2)
        {
            return Task.FromResult(HealthCheckResult.Degraded(
                $"Disk space getting low: {drive.AvailableFreeSpace / 1024 / 1024} MB remaining"));
        }

        return Task.FromResult(HealthCheckResult.Healthy(
            $"Disk space OK: {drive.AvailableFreeSpace / 1024 / 1024} MB available"));
    }
}

// Database connectivity check
public class DatabaseHealthCheck : IHealthCheck
{
    private readonly AppDbContext _context;

    public DatabaseHealthCheck(AppDbContext context) => _context = context;

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context,
        CancellationToken cancellationToken = default)
    {
        try
        {
            await _context.Database.CanConnectAsync(cancellationToken);
            return HealthCheckResult.Healthy("Database connection OK");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("Database connection failed", ex);
        }
    }
}
```

```csharp
builder.Services.AddHealthChecks()
    .AddCheck<DiskSpaceHealthCheck>("disk-space", tags: ["live"])
    .AddCheck<DatabaseHealthCheck>("database", tags: ["ready"]);
```

---

## Detailed JSON Response

```csharp
static Task WriteDetailedResponse(HttpContext context, HealthReport report)
{
    context.Response.ContentType = "application/json";

    var result = new
    {
        status = report.Status.ToString(),
        duration = report.TotalDuration.TotalMilliseconds,
        checks = report.Entries.Select(e => new
        {
            name = e.Key,
            status = e.Value.Status.ToString(),
            description = e.Value.Description,
            duration = e.Value.Duration.TotalMilliseconds,
            error = e.Value.Exception?.Message
        })
    };

    return context.Response.WriteAsJsonAsync(result);
}
```

Response:

```json
{
  "status": "Healthy",
  "duration": 45.2,
  "checks": [
    {
      "name": "database",
      "status": "Healthy",
      "description": "Database connection OK",
      "duration": 12.3,
      "error": null
    },
    {
      "name": "redis",
      "status": "Healthy",
      "description": null,
      "duration": 3.1,
      "error": null
    },
    {
      "name": "disk-space",
      "status": "Healthy",
      "description": "Disk space OK: 45000 MB available",
      "duration": 0.5,
      "error": null
    }
  ]
}
```

---

## Docker Health Check

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 --start-period=10s \
  CMD curl -f http://localhost:8080/health/live || exit 1
```

```yaml
# docker-compose.yml
services:
  api:
    build: .
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/health/live"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 10s
```

---

## Azure App Service Health Check

```bash
# Enable health check in Azure (pings every 30 seconds)
az webapp config set \
  --resource-group MyApp-RG \
  --name my-dotnet-api \
  --generic-configurations '{"healthCheckPath": "/health/ready"}'
```

Azure will:
- Ping `/health/ready` every 30 seconds
- Remove unhealthy instances from the load balancer
- Restart instances that are consistently unhealthy

---

## Periodic Health Check Publishing

Report health status to external monitoring:

```csharp
public class HealthCheckPublisher : IHealthCheckPublisher
{
    private readonly ILogger<HealthCheckPublisher> _logger;

    public HealthCheckPublisher(ILogger<HealthCheckPublisher> logger)
        => _logger = logger;

    public Task PublishAsync(HealthReport report, CancellationToken cancellationToken)
    {
        if (report.Status == HealthStatus.Healthy)
        {
            _logger.LogInformation("Health check: {Status}", report.Status);
        }
        else
        {
            _logger.LogWarning("Health check: {Status}. Failed checks: {Checks}",
                report.Status,
                string.Join(", ", report.Entries
                    .Where(e => e.Value.Status != HealthStatus.Healthy)
                    .Select(e => e.Key)));
        }

        return Task.CompletedTask;
    }
}

// Register
builder.Services.Configure<HealthCheckPublisherOptions>(options =>
{
    options.Period = TimeSpan.FromMinutes(1);
    options.Delay = TimeSpan.FromSeconds(5);
});

builder.Services.AddSingleton<IHealthCheckPublisher, HealthCheckPublisher>();
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Health check               | Endpoint reporting application health            |
| Liveness                   | Is the process alive? (simple check)             |
| Readiness                  | Can it handle requests? (checks dependencies)    |
| `AddHealthChecks()`        | Register health check services                   |
| `MapHealthChecks()`        | Map health check endpoint                        |
| `IHealthCheck`             | Interface for custom health checks               |
| Tags                       | Categorize checks (live, ready)                  |
| HealthStatus               | Healthy, Degraded, Unhealthy                     |
| Docker HEALTHCHECK          | Container-level health monitoring               |
| Azure health check path     | Load balancer uses to detect unhealthy instances|
| JSON response               | Detailed check results for monitoring           |
