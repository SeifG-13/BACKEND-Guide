# IHostedService and BackgroundService

## What Are Hosted Services?

Hosted services are **long-running background tasks** that start when the application starts and stop when it shuts down. They run alongside your API without blocking request handling.

```
Application Startup:
  ┌─ Web Host (handles HTTP requests)
  ├─ BackgroundService 1 (processes emails)
  ├─ BackgroundService 2 (cleans up expired tokens)
  └─ BackgroundService 3 (syncs data)
  All run concurrently in the same process
```

---

## IHostedService (Low-Level Interface)

```csharp
public interface IHostedService
{
    Task StartAsync(CancellationToken cancellationToken);
    Task StopAsync(CancellationToken cancellationToken);
}
```

```csharp
public class StartupInitializationService : IHostedService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<StartupInitializationService> _logger;

    public StartupInitializationService(
        IServiceScopeFactory scopeFactory,
        ILogger<StartupInitializationService> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    public async Task StartAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Running startup initialization...");

        using var scope = _scopeFactory.CreateScope();
        var dbContext = scope.ServiceProvider.GetRequiredService<AppDbContext>();

        // Run migrations
        await dbContext.Database.MigrateAsync(cancellationToken);

        // Seed data
        if (!await dbContext.Roles.AnyAsync(cancellationToken))
        {
            dbContext.Roles.AddRange(
                new Role { Name = "Admin" },
                new Role { Name = "User" });
            await dbContext.SaveChangesAsync(cancellationToken);
        }

        _logger.LogInformation("Startup initialization complete");
    }

    public Task StopAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Application shutting down");
        return Task.CompletedTask;
    }
}

// Register
builder.Services.AddHostedService<StartupInitializationService>();
```

---

## BackgroundService (Recommended Base Class)

`BackgroundService` is a base class that implements `IHostedService` and gives you a simple `ExecuteAsync` method to override:

```csharp
public abstract class BackgroundService : IHostedService
{
    // You override this — runs for the lifetime of the app
    protected abstract Task ExecuteAsync(CancellationToken stoppingToken);
}
```

### Periodic Task

```csharp
public class TokenCleanupService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<TokenCleanupService> _logger;
    private readonly TimeSpan _interval = TimeSpan.FromHours(1);

    public TokenCleanupService(
        IServiceScopeFactory scopeFactory,
        ILogger<TokenCleanupService> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Token cleanup service started");

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await CleanupExpiredTokensAsync(stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error during token cleanup");
            }

            await Task.Delay(_interval, stoppingToken);
        }

        _logger.LogInformation("Token cleanup service stopped");
    }

    private async Task CleanupExpiredTokensAsync(CancellationToken ct)
    {
        using var scope = _scopeFactory.CreateScope();
        var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();

        var cutoff = DateTime.UtcNow.AddDays(-30);
        var deleted = await context.RefreshTokens
            .Where(rt => rt.ExpiresAt < cutoff)
            .ExecuteDeleteAsync(ct);

        if (deleted > 0)
            _logger.LogInformation("Cleaned up {Count} expired tokens", deleted);
    }
}
```

### Using PeriodicTimer (.NET 6+)

```csharp
public class HealthCheckService : BackgroundService
{
    private readonly ILogger<HealthCheckService> _logger;
    private readonly TimeSpan _period = TimeSpan.FromMinutes(5);

    public HealthCheckService(ILogger<HealthCheckService> logger)
        => _logger = logger;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(_period);

        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try
            {
                await CheckExternalServicesAsync();
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Health check failed");
            }
        }
    }

    private async Task CheckExternalServicesAsync()
    {
        // Check database, external APIs, etc.
        _logger.LogInformation("Health check passed at {Time}", DateTime.UtcNow);
    }
}
```

---

## Scoped Services in Background Services

Background services are **singletons** — you can't inject scoped services (like DbContext) directly. Use `IServiceScopeFactory`:

```csharp
public class OrderProcessingService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public OrderProcessingService(IServiceScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            // Create a new scope for each iteration
            using var scope = _scopeFactory.CreateScope();
            var orderService = scope.ServiceProvider
                .GetRequiredService<IOrderService>();
            var dbContext = scope.ServiceProvider
                .GetRequiredService<AppDbContext>();

            var pendingOrders = await dbContext.Orders
                .Where(o => o.Status == OrderStatus.Pending)
                .ToListAsync(stoppingToken);

            foreach (var order in pendingOrders)
            {
                await orderService.ProcessAsync(order);
            }

            // Scope is disposed here — DbContext is disposed properly

            await Task.Delay(TimeSpan.FromSeconds(30), stoppingToken);
        }
    }
}
```

---

## Queue-Based Background Processing

Process items from a queue rather than polling:

```csharp
// Queue service
public class BackgroundTaskQueue
{
    private readonly Channel<Func<IServiceScopeFactory, CancellationToken, Task>> _queue;

    public BackgroundTaskQueue(int capacity = 100)
    {
        _queue = Channel.CreateBounded<Func<IServiceScopeFactory, CancellationToken, Task>>(
            new BoundedChannelOptions(capacity)
            {
                FullMode = BoundedChannelFullMode.Wait
            });
    }

    public async Task EnqueueAsync(
        Func<IServiceScopeFactory, CancellationToken, Task> workItem)
    {
        await _queue.Writer.WriteAsync(workItem);
    }

    public async Task<Func<IServiceScopeFactory, CancellationToken, Task>> DequeueAsync(
        CancellationToken ct)
    {
        return await _queue.Reader.ReadAsync(ct);
    }
}

// Background worker that processes the queue
public class QueuedBackgroundService : BackgroundService
{
    private readonly BackgroundTaskQueue _queue;
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<QueuedBackgroundService> _logger;

    public QueuedBackgroundService(
        BackgroundTaskQueue queue,
        IServiceScopeFactory scopeFactory,
        ILogger<QueuedBackgroundService> logger)
    {
        _queue = queue;
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var workItem = await _queue.DequeueAsync(stoppingToken);

            try
            {
                await workItem(_scopeFactory, stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error processing background task");
            }
        }
    }
}
```

```csharp
// Register
builder.Services.AddSingleton<BackgroundTaskQueue>();
builder.Services.AddHostedService<QueuedBackgroundService>();

// Enqueue work from a controller
[HttpPost("send-welcome-email")]
public async Task<IActionResult> Register(
    RegisterRequest request,
    [FromServices] BackgroundTaskQueue queue)
{
    // ... create user

    // Enqueue email sending as background work
    await queue.EnqueueAsync(async (scopeFactory, ct) =>
    {
        using var scope = scopeFactory.CreateScope();
        var emailService = scope.ServiceProvider.GetRequiredService<IEmailService>();
        await emailService.SendWelcomeEmailAsync(request.Email);
    });

    return Ok(new { Message = "User registered" });
}
```

---

## Registration

```csharp
// Register hosted services
builder.Services.AddHostedService<TokenCleanupService>();
builder.Services.AddHostedService<HealthCheckService>();
builder.Services.AddHostedService<OrderProcessingService>();
builder.Services.AddHostedService<QueuedBackgroundService>();

// All start when the app starts and stop when the app stops
```

---

## Graceful Shutdown

```csharp
public class GracefulService : BackgroundService
{
    private readonly ILogger<GracefulService> _logger;

    public GracefulService(ILogger<GracefulService> logger) => _logger = logger;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // Register shutdown callback
        stoppingToken.Register(() =>
            _logger.LogInformation("Shutdown signal received, finishing up..."));

        while (!stoppingToken.IsCancellationRequested)
        {
            // Do work...
            await Task.Delay(1000, stoppingToken);
        }
    }

    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        _logger.LogInformation("Cleaning up resources...");
        // Flush buffers, close connections, etc.
        await base.StopAsync(cancellationToken);
    }
}

// Configure shutdown timeout in Program.cs
builder.Services.Configure<HostOptions>(options =>
{
    options.ShutdownTimeout = TimeSpan.FromSeconds(30);
});
```

---

## Summary

| Concept                    | Description                                    |
|---------------------------|------------------------------------------------|
| `IHostedService`           | Low-level interface: StartAsync + StopAsync   |
| `BackgroundService`        | Base class with ExecuteAsync (recommended)    |
| `AddHostedService<T>()`    | Register a background service                |
| `IServiceScopeFactory`     | Create scoped services in singleton context   |
| `PeriodicTimer`            | Efficient periodic execution (.NET 6+)        |
| `Channel<T>`               | Queue for producer-consumer pattern           |
| `CancellationToken`        | Signals when the app is shutting down         |
| Graceful shutdown           | StopAsync for cleanup, configurable timeout  |
