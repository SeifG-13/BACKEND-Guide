# Scheduled Jobs and Hangfire

## Why Scheduled Jobs?

Some tasks need to run on a **schedule** — not triggered by an HTTP request, but at specific times or intervals.

```
Examples:
  Every hour    → Clean up expired sessions
  Every night   → Generate daily reports
  Every Monday  → Send weekly digest emails
  Once          → Process an uploaded file (delayed)
  Retry         → Retry failed payment after 30 minutes
```

---

## Option 1: Simple Timer with BackgroundService

For basic schedules without persistence:

```csharp
public class DailyReportService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<DailyReportService> _logger;

    public DailyReportService(
        IServiceScopeFactory scopeFactory,
        ILogger<DailyReportService> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            var now = DateTime.UtcNow;
            var nextRun = now.Date.AddDays(1).AddHours(2); // 2:00 AM UTC daily
            var delay = nextRun - now;

            _logger.LogInformation("Next report generation at {NextRun}", nextRun);
            await Task.Delay(delay, stoppingToken);

            try
            {
                using var scope = _scopeFactory.CreateScope();
                var reportService = scope.ServiceProvider
                    .GetRequiredService<IReportService>();
                await reportService.GenerateDailyReportAsync();
                _logger.LogInformation("Daily report generated successfully");
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Failed to generate daily report");
            }
        }
    }
}
```

**Limitation:** If the app restarts, the schedule resets. No persistence, no retry, no dashboard.

---

## Option 2: Hangfire (Full-Featured)

Hangfire provides **persistent background job processing** with a dashboard, retries, and scheduling.

```bash
dotnet add package Hangfire.Core
dotnet add package Hangfire.SqlServer          # Or Hangfire.PostgreSql
dotnet add package Hangfire.AspNetCore
```

### Setup

```csharp
// Program.cs
builder.Services.AddHangfire(config =>
{
    config.UseSqlServerStorage(
        builder.Configuration.GetConnectionString("Default"),
        new SqlServerStorageOptions
        {
            CommandBatchMaxTimeout = TimeSpan.FromMinutes(5),
            SchemaName = "hangfire"
        });
});

builder.Services.AddHangfireServer(options =>
{
    options.WorkerCount = Environment.ProcessorCount * 2;
    options.Queues = ["critical", "default", "low"];
});

var app = builder.Build();

// Dashboard (optional — shows job status, history, retries)
app.MapHangfireDashboard("/hangfire", new DashboardOptions
{
    Authorization = [new HangfireAuthFilter()]
});
```

### Dashboard Authorization

```csharp
public class HangfireAuthFilter : IDashboardAuthorizationFilter
{
    public bool Authorize(DashboardContext context)
    {
        var httpContext = context.GetHttpContext();
        return httpContext.User.IsInRole("Admin");
    }
}
```

---

## Hangfire Job Types

### 1. Fire-and-Forget (Run Once, Now)

```csharp
// Enqueue a job to run immediately in the background
BackgroundJob.Enqueue<IEmailService>(
    service => service.SendWelcomeAsync("user@test.com"));

// From a controller
[HttpPost("register")]
public async Task<IActionResult> Register(RegisterRequest request)
{
    var user = await _authService.RegisterAsync(request);

    // Send email in background — don't block the response
    BackgroundJob.Enqueue<IEmailService>(
        service => service.SendWelcomeAsync(user.Email));

    return Ok(new { user.Id });
}
```

### 2. Delayed (Run Once, Later)

```csharp
// Run after a delay
BackgroundJob.Schedule<IEmailService>(
    service => service.SendFollowUpAsync("user@test.com"),
    delay: TimeSpan.FromHours(24));

// Follow-up email 24 hours after registration
BackgroundJob.Schedule<IReminderService>(
    service => service.SendCartAbandonmentAsync(userId),
    delay: TimeSpan.FromHours(2));
```

### 3. Recurring (Cron Schedule)

```csharp
// Every hour
RecurringJob.AddOrUpdate<ITokenCleanupService>(
    "token-cleanup",
    service => service.CleanExpiredTokensAsync(),
    Cron.Hourly);

// Every day at 2:00 AM
RecurringJob.AddOrUpdate<IReportService>(
    "daily-report",
    service => service.GenerateDailyReportAsync(),
    "0 2 * * *");

// Every Monday at 9:00 AM
RecurringJob.AddOrUpdate<IDigestService>(
    "weekly-digest",
    service => service.SendWeeklyDigestAsync(),
    "0 9 * * 1");

// Every 5 minutes
RecurringJob.AddOrUpdate<IHealthCheckService>(
    "health-check",
    service => service.CheckAllServicesAsync(),
    "*/5 * * * *");

// First day of each month
RecurringJob.AddOrUpdate<IBillingService>(
    "monthly-invoice",
    service => service.GenerateMonthlyInvoicesAsync(),
    "0 0 1 * *");
```

### Common Cron Expressions

| Expression       | Schedule                          |
|-----------------|-----------------------------------|
| `* * * * *`     | Every minute                      |
| `*/5 * * * *`   | Every 5 minutes                   |
| `0 * * * *`     | Every hour                        |
| `0 0 * * *`     | Every day at midnight             |
| `0 2 * * *`     | Every day at 2:00 AM              |
| `0 9 * * 1`     | Every Monday at 9:00 AM          |
| `0 0 1 * *`     | First day of each month           |
| `0 0 * * 1-5`   | Every weekday at midnight         |

### 4. Continuations (Job Chains)

```csharp
// Run job B after job A completes
var jobId = BackgroundJob.Enqueue<IOrderService>(
    service => service.ProcessPaymentAsync(orderId));

BackgroundJob.ContinueJobWith<IOrderService>(jobId,
    service => service.SendConfirmationAsync(orderId));

BackgroundJob.ContinueJobWith<IOrderService>(jobId,
    service => service.UpdateInventoryAsync(orderId));
```

---

## Job Services (Clean Code)

```csharp
public interface IOrderJobService
{
    Task ProcessNewOrderAsync(int orderId);
    Task RetryFailedPaymentAsync(int orderId);
    Task SendOrderRemindersAsync();
}

public class OrderJobService : IOrderJobService
{
    private readonly AppDbContext _context;
    private readonly IEmailService _emailService;
    private readonly IPaymentGateway _paymentGateway;
    private readonly ILogger<OrderJobService> _logger;

    public OrderJobService(
        AppDbContext context,
        IEmailService emailService,
        IPaymentGateway paymentGateway,
        ILogger<OrderJobService> logger)
    {
        _context = context;
        _emailService = emailService;
        _paymentGateway = paymentGateway;
        _logger = logger;
    }

    [AutomaticRetry(Attempts = 3, DelaysInSeconds = [60, 300, 900])]
    public async Task ProcessNewOrderAsync(int orderId)
    {
        var order = await _context.Orders
            .Include(o => o.User)
            .FirstOrDefaultAsync(o => o.Id == orderId)
            ?? throw new InvalidOperationException($"Order {orderId} not found");

        // Process payment
        await _paymentGateway.ChargeAsync(order.Total, order.User.PaymentMethodId);
        order.Status = OrderStatus.Paid;
        await _context.SaveChangesAsync();

        // Send confirmation
        await _emailService.SendOrderConfirmationAsync(order.User.Email!, orderId);
    }

    public async Task SendOrderRemindersAsync()
    {
        var abandonedCarts = await _context.Orders
            .Where(o => o.Status == OrderStatus.Pending
                     && o.CreatedAt < DateTime.UtcNow.AddHours(-2))
            .Include(o => o.User)
            .ToListAsync();

        foreach (var order in abandonedCarts)
        {
            _logger.LogInformation("Sending reminder for order {OrderId}", order.Id);
            await _emailService.SendCartReminderAsync(order.User.Email!, order.Id);
        }
    }
}

// Register recurring jobs after app starts
app.Lifetime.ApplicationStarted.Register(() =>
{
    RecurringJob.AddOrUpdate<IOrderJobService>(
        "order-reminders",
        service => service.SendOrderRemindersAsync(),
        Cron.Hourly);
});
```

---

## Retry Configuration

```csharp
// Global retry settings
builder.Services.AddHangfire(config =>
{
    config.UseSqlServerStorage(connectionString);

    GlobalJobFilters.Filters.Add(new AutomaticRetryAttribute
    {
        Attempts = 5,
        DelaysInSeconds = [60, 300, 900, 3600, 7200],
        OnAttemptsExceeded = AttemptsExceededAction.Delete
    });
});

// Per-job retry
[AutomaticRetry(Attempts = 3)]
public async Task SendEmailAsync(string to, string subject, string body) { }

// No retry
[AutomaticRetry(Attempts = 0)]
public async Task LogAnalyticsAsync(string eventName) { }
```

---

## Hangfire vs BackgroundService

| Feature                | BackgroundService          | Hangfire                      |
|-----------------------|----------------------------|-------------------------------|
| Persistence            | No (memory only)          | Yes (SQL Server, Redis, etc.) |
| Survives restarts      | No                        | Yes                           |
| Dashboard              | No                        | Yes (web UI)                  |
| Retry with backoff     | Manual implementation     | Built-in                      |
| Cron scheduling        | Manual implementation     | Built-in                      |
| Job chaining           | No                        | Yes (continuations)           |
| Complexity             | Simple                    | More setup                    |
| External dependency    | None                      | Database required             |
| Best for               | Simple periodic tasks     | Complex job processing        |

---

## Summary

| Concept                  | Description                                     |
|-------------------------|-------------------------------------------------|
| Fire-and-forget          | `BackgroundJob.Enqueue()` — run now             |
| Delayed                  | `BackgroundJob.Schedule()` — run later          |
| Recurring                | `RecurringJob.AddOrUpdate()` — cron schedule    |
| Continuation             | `BackgroundJob.ContinueJobWith()` — job chains  |
| `[AutomaticRetry]`       | Retry failed jobs with backoff                  |
| Dashboard                | `/hangfire` — monitor jobs, retries, failures   |
| Persistence              | Jobs survive app restarts                       |
| Queues                   | `critical`, `default`, `low` priority           |
