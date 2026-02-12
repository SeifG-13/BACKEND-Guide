# MediatR Notifications

## Notifications vs Requests

MediatR has two message types:

| Type            | Interface          | Dispatch      | Handlers  | Return Value |
|----------------|-------------------|---------------|-----------|--------------|
| Request         | `IRequest<T>`     | `Send()`      | Exactly 1 | Yes (`T`)    |
| Notification    | `INotification`   | `Publish()`   | 0 or many | No           |

```csharp
// Request (Command/Query) — one handler, returns a result
public record GetProductQuery(int Id) : IRequest<ProductDto>;
await _mediator.Send(new GetProductQuery(42));  // Returns ProductDto

// Notification (Event) — multiple handlers, no return
public record ProductCreatedNotification(int ProductId, string Name) : INotification;
await _mediator.Publish(new ProductCreatedNotification(42, "Mouse"));  // Fire-and-forget
```

---

## Setup

```bash
dotnet add package MediatR
```

```csharp
// Program.cs
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);

    // Optional: configure notification publishing strategy
    cfg.NotificationPublisher = new TaskWhenAllPublisher();  // Parallel
    // cfg.NotificationPublisher = new ForeachAwaitPublisher(); // Sequential (default)
});
```

---

## Defining Notifications

```csharp
// Notifications describe things that happened (past tense)
public record OrderPlacedNotification(
    int OrderId,
    string UserId,
    decimal Total,
    DateTime PlacedAt) : INotification;

public record UserRegisteredNotification(
    string UserId,
    string Email,
    string FullName) : INotification;

public record PaymentCompletedNotification(
    int OrderId,
    decimal Amount,
    string TransactionId) : INotification;

public record LowStockNotification(
    int ProductId,
    string ProductName,
    int CurrentStock,
    int Threshold) : INotification;
```

---

## Creating Notification Handlers

Each handler reacts to a notification independently:

```csharp
// ── UserRegisteredNotification Handlers ──

// Handler 1: Send welcome email
public class SendWelcomeEmailHandler
    : INotificationHandler<UserRegisteredNotification>
{
    private readonly IEmailService _emailService;

    public SendWelcomeEmailHandler(IEmailService emailService)
        => _emailService = emailService;

    public async Task Handle(
        UserRegisteredNotification notification, CancellationToken ct)
    {
        await _emailService.SendWelcomeAsync(
            notification.Email, notification.FullName);
    }
}

// Handler 2: Create default user preferences
public class CreateUserPreferencesHandler
    : INotificationHandler<UserRegisteredNotification>
{
    private readonly AppDbContext _context;

    public CreateUserPreferencesHandler(AppDbContext context)
        => _context = context;

    public async Task Handle(
        UserRegisteredNotification notification, CancellationToken ct)
    {
        _context.UserPreferences.Add(new UserPreferences
        {
            UserId = notification.UserId,
            Theme = "light",
            Language = "en",
            EmailNotifications = true
        });
        await _context.SaveChangesAsync(ct);
    }
}

// Handler 3: Log to analytics
public class LogRegistrationAnalyticsHandler
    : INotificationHandler<UserRegisteredNotification>
{
    private readonly IAnalyticsService _analytics;

    public LogRegistrationAnalyticsHandler(IAnalyticsService analytics)
        => _analytics = analytics;

    public async Task Handle(
        UserRegisteredNotification notification, CancellationToken ct)
    {
        await _analytics.TrackEventAsync("user_registered", new
        {
            notification.UserId,
            notification.Email,
            Timestamp = DateTime.UtcNow
        });
    }
}

// Handler 4: Assign to CRM
public class AssignToCrmHandler
    : INotificationHandler<UserRegisteredNotification>
{
    private readonly ICrmService _crm;

    public AssignToCrmHandler(ICrmService crm) => _crm = crm;

    public async Task Handle(
        UserRegisteredNotification notification, CancellationToken ct)
    {
        await _crm.CreateLeadAsync(notification.Email, notification.FullName);
    }
}
```

---

## Publishing Notifications

```csharp
public class AuthService
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly IMediator _mediator;

    public AuthService(UserManager<ApplicationUser> userManager, IMediator mediator)
    {
        _userManager = userManager;
        _mediator = mediator;
    }

    public async Task<string> RegisterAsync(RegisterRequest request)
    {
        var user = new ApplicationUser
        {
            Email = request.Email,
            UserName = request.Email,
            FirstName = request.FirstName,
            LastName = request.LastName
        };

        var result = await _userManager.CreateAsync(user, request.Password);
        if (!result.Succeeded)
            throw new ValidationException(result.Errors.Select(e => e.Description));

        // Publish notification — all 4 handlers execute
        await _mediator.Publish(new UserRegisteredNotification(
            UserId: user.Id,
            Email: user.Email!,
            FullName: $"{user.FirstName} {user.LastName}"));

        return user.Id;
    }
}
```

---

## Sequential vs Parallel Publishing

### Sequential (Default) — ForeachAwaitPublisher

```csharp
// Handlers run one after another
cfg.NotificationPublisher = new ForeachAwaitPublisher();

// Handler 1 runs → completes → Handler 2 runs → completes → ...
// If Handler 2 throws, Handler 3 never runs
```

### Parallel — TaskWhenAllPublisher

```csharp
// Handlers run concurrently
cfg.NotificationPublisher = new TaskWhenAllPublisher();

// Handler 1, 2, 3, 4 all start at the same time
// Faster, but all share the same scope
// If any throws, AggregateException is thrown after all complete
```

### Custom Publisher

```csharp
// Fire-and-forget: publish but don't await handlers
public class FireAndForgetPublisher : INotificationPublisher
{
    public Task Publish(
        IEnumerable<NotificationHandlerExecutor> handlerExecutors,
        INotification notification,
        CancellationToken ct)
    {
        foreach (var handler in handlerExecutors)
        {
            _ = Task.Run(() => handler.HandlerCallback(notification, ct), ct);
        }

        return Task.CompletedTask;
    }
}

cfg.NotificationPublisher = new FireAndForgetPublisher();
```

---

## Error Handling in Notification Handlers

```csharp
// Wrap handlers with try-catch to prevent one failure from stopping others
public class ResilientNotificationHandler
    : INotificationHandler<OrderPlacedNotification>
{
    private readonly IEmailService _emailService;
    private readonly ILogger<ResilientNotificationHandler> _logger;

    public ResilientNotificationHandler(
        IEmailService emailService,
        ILogger<ResilientNotificationHandler> logger)
    {
        _emailService = emailService;
        _logger = logger;
    }

    public async Task Handle(
        OrderPlacedNotification notification, CancellationToken ct)
    {
        try
        {
            await _emailService.SendOrderConfirmationAsync(
                notification.UserId, notification.OrderId);
        }
        catch (Exception ex)
        {
            // Log but don't re-throw — other handlers should still run
            _logger.LogError(ex,
                "Failed to send order confirmation for {OrderId}",
                notification.OrderId);

            // Optionally: queue for retry
        }
    }
}
```

---

## Notification Pipeline Behavior

Apply cross-cutting concerns to all notifications:

```csharp
public class NotificationLoggingBehavior<TNotification>
    : INotificationHandler<TNotification>
    where TNotification : INotification
{
    private readonly ILogger<NotificationLoggingBehavior<TNotification>> _logger;

    public NotificationLoggingBehavior(
        ILogger<NotificationLoggingBehavior<TNotification>> logger)
        => _logger = logger;

    public Task Handle(TNotification notification, CancellationToken ct)
    {
        _logger.LogInformation(
            "Notification published: {NotificationType} — {Notification}",
            typeof(TNotification).Name,
            JsonSerializer.Serialize(notification));

        return Task.CompletedTask;
    }
}
```

---

## Notification vs Event Bus

| Aspect              | MediatR Notifications    | Event Bus (RabbitMQ, etc.)   |
|--------------------|--------------------------|------------------------------|
| Scope               | In-process (same app)   | Cross-process / cross-service|
| Transport           | Direct method call      | Message queue                |
| Durability          | No persistence          | Persistent messages          |
| Ordering            | Guaranteed in-process   | Depends on configuration     |
| Best for            | Side effects in same app| Microservice communication   |
| Error handling      | Try-catch in handler    | Dead letter queues           |

---

## Summary

| Concept                       | Description                                 |
|------------------------------|---------------------------------------------|
| `INotification`               | Marker interface for notifications         |
| `INotificationHandler<T>`     | Handler for a specific notification        |
| `_mediator.Publish()`         | Send to all handlers                       |
| Sequential publishing          | Handlers run one after another (default)  |
| Parallel publishing            | Handlers run concurrently                 |
| Fire-and-forget                | Publish without waiting for handlers      |
| Multiple handlers per event    | Each handler does one thing               |
| In-process only                | Use message queues for cross-service      |
