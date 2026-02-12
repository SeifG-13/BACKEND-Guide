# Background Services & Events — Quick Revision Cheat Sheet

## IHostedService / BackgroundService
```csharp
// Simple background service
public class CleanupService : BackgroundService {
    protected override async Task ExecuteAsync(CancellationToken ct) {
        while (!ct.IsCancellationRequested) {
            await DoCleanup();
            await Task.Delay(TimeSpan.FromHours(1), ct);
        }
    }
}
builder.Services.AddHostedService<CleanupService>();

// ⚠ Background services are Singleton — use IServiceScopeFactory for Scoped services
using var scope = _scopeFactory.CreateScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
```

## Worker Services
```bash
dotnet new worker -n MyWorker
# Standalone background process (no HTTP, no controllers)
# Use for: queue processors, file watchers, scheduled tasks
```

## Channels (Producer-Consumer)
```csharp
// Create channel
builder.Services.AddSingleton(Channel.CreateBounded<EmailMessage>(100));

// Producer (controller)
await _channel.Writer.WriteAsync(new EmailMessage { To = "user@mail.com", Body = "Hello" });

// Consumer (background service)
await foreach (var msg in _channel.Reader.ReadAllAsync(ct)) {
    await SendEmailAsync(msg);
}
```

## Domain Events (MediatR)
```csharp
// Event
public record OrderPlaced(int OrderId, decimal Total) : INotification;

// Handlers (multiple can listen)
public class SendEmailHandler : INotificationHandler<OrderPlaced> { ... }
public class UpdateStatsHandler : INotificationHandler<OrderPlaced> { ... }

// Publish
await _mediator.Publish(new OrderPlaced(order.Id, order.Total));
```

## Events and Delegates
```csharp
// Delegate types
Action<string>            → void method with string param
Func<int, string>         → method taking int, returning string
Predicate<T>              → Func<T, bool> (used in Where, Find)
EventHandler<TArgs>       → standard event pattern

// Event
public event EventHandler<OrderEventArgs>? OrderPlaced;
OrderPlaced?.Invoke(this, new OrderEventArgs(order));
// Always unsubscribe to prevent memory leaks: obj.Event -= handler;
```

## Scheduled Jobs (Hangfire)
```csharp
builder.Services.AddHangfire(x => x.UseSqlServerStorage(connStr));
builder.Services.AddHangfireServer();

// Fire and forget
BackgroundJob.Enqueue(() => SendEmail("user@mail.com"));

// Delayed
BackgroundJob.Schedule(() => SendReminder(), TimeSpan.FromDays(7));

// Recurring
RecurringJob.AddOrUpdate("daily-report", () => GenerateReport(), Cron.Daily);
```

## Webhooks
```csharp
// Receive webhook
[HttpPost("webhooks/stripe")]
public async Task<IActionResult> HandleWebhook() {
    var payload = await new StreamReader(Request.Body).ReadToEndAsync();
    var signature = Request.Headers["Stripe-Signature"];
    if (!VerifySignature(payload, signature)) return Unauthorized();
    // Process event...
    return Ok();  // Always return 200 quickly
}

// Verify HMAC-SHA256
using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
var computed = Convert.ToHexString(hmac.ComputeHash(Encoding.UTF8.GetBytes(payload)));
return CryptographicOperations.FixedTimeEquals(...);
```

## Email Sending
```csharp
// MailKit (SMTP)
using var client = new SmtpClient();
await client.ConnectAsync("smtp.gmail.com", 587, SecureSocketOptions.StartTls);
await client.AuthenticateAsync(email, password);
await client.SendAsync(message);

// SendGrid
var client = new SendGridClient(apiKey);
var msg = MailHelper.CreateSingleEmail(from, to, subject, plain, html);
await client.SendEmailAsync(msg);

// Best practice: queue emails via Channel<T> → send in background service
```

## Event-Driven Architecture
```
Event Sourcing:     Store events, not state (OrderPlaced → ItemAdded → Shipped)
Domain Events:      In-process (MediatR INotification)
Integration Events: Cross-service (RabbitMQ, Azure Service Bus)
```
