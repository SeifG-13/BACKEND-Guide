# Event-Driven Architecture

## What Is Event-Driven Architecture?

Event-driven architecture (EDA) is a design pattern where components communicate by **producing and consuming events** instead of calling each other directly. When something happens, an event is published — any interested component can react to it independently.

```
Traditional (Direct Coupling):
  OrderService.Create() {
      SaveOrder();
      emailService.SendConfirmation();     // Direct call
      inventoryService.ReserveStock();     // Direct call
      analyticsService.TrackOrder();       // Direct call
  }
  → OrderService knows about email, inventory, and analytics

Event-Driven (Decoupled):
  OrderService.Create() {
      SaveOrder();
      Publish(new OrderCreatedEvent());    // Fire and forget
  }

  EmailHandler → listens → sends confirmation
  InventoryHandler → listens → reserves stock
  AnalyticsHandler → listens → tracks order
  → OrderService knows nothing about the handlers
```

---

## Why Event-Driven?

| Benefit                | Description                                              |
|-----------------------|----------------------------------------------------------|
| Loose coupling         | Publisher doesn't know about subscribers                |
| Easy to extend         | Add new handlers without changing existing code         |
| Single Responsibility  | Each handler does one thing                             |
| Async by nature        | Handlers can process in parallel or in background       |
| Resilience             | One handler failing doesn't affect others               |

---

## In-Process Events with MediatR

MediatR is the most common way to implement in-process events in ASP.NET Core:

```bash
dotnet add package MediatR
```

### Notifications (Events)

```csharp
// 1. Define the event
public record OrderCreatedEvent(
    Guid OrderId,
    string CustomerEmail,
    decimal TotalAmount,
    List<OrderItem> Items) : INotification;

// 2. Create handlers (as many as needed)
public class SendOrderConfirmationHandler
    : INotificationHandler<OrderCreatedEvent>
{
    private readonly IEmailService _emailService;

    public SendOrderConfirmationHandler(IEmailService emailService)
        => _emailService = emailService;

    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        await _emailService.SendOrderConfirmationAsync(
            notification.CustomerEmail,
            notification.OrderId,
            notification.TotalAmount);
    }
}

public class ReserveInventoryHandler
    : INotificationHandler<OrderCreatedEvent>
{
    private readonly IInventoryService _inventoryService;

    public ReserveInventoryHandler(IInventoryService inventoryService)
        => _inventoryService = inventoryService;

    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        foreach (var item in notification.Items)
            await _inventoryService.ReserveAsync(item.ProductId, item.Quantity);
    }
}

public class TrackOrderAnalyticsHandler
    : INotificationHandler<OrderCreatedEvent>
{
    private readonly IAnalyticsService _analytics;

    public TrackOrderAnalyticsHandler(IAnalyticsService analytics)
        => _analytics = analytics;

    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        await _analytics.TrackAsync("OrderCreated", new
        {
            notification.OrderId,
            notification.TotalAmount
        });
    }
}
```

### Publishing Events

```csharp
public class OrderService
{
    private readonly AppDbContext _context;
    private readonly IPublisher _publisher;

    public OrderService(AppDbContext context, IPublisher publisher)
    {
        _context = context;
        _publisher = publisher;
    }

    public async Task<Order> CreateAsync(CreateOrderDto dto)
    {
        var order = new Order
        {
            CustomerEmail = dto.CustomerEmail,
            Items = dto.Items.Select(i => new OrderItem
            {
                ProductId = i.ProductId,
                Quantity = i.Quantity,
                Price = i.Price
            }).ToList(),
            TotalAmount = dto.Items.Sum(i => i.Price * i.Quantity)
        };

        _context.Orders.Add(order);
        await _context.SaveChangesAsync();

        // Publish event — all handlers react independently
        await _publisher.Publish(new OrderCreatedEvent(
            order.Id,
            order.CustomerEmail,
            order.TotalAmount,
            order.Items));

        return order;
    }
}
```

---

## Domain Events Pattern

Collect events during entity operations and publish them after saving:

### Base Entity with Events

```csharp
public abstract class BaseEntity
{
    private readonly List<INotification> _domainEvents = [];

    public IReadOnlyList<INotification> DomainEvents => _domainEvents.AsReadOnly();

    protected void RaiseDomainEvent(INotification domainEvent)
        => _domainEvents.Add(domainEvent);

    public void ClearDomainEvents()
        => _domainEvents.Clear();
}
```

### Entity Raising Events

```csharp
public class Order : BaseEntity
{
    public Guid Id { get; set; } = Guid.NewGuid();
    public string CustomerEmail { get; set; } = string.Empty;
    public OrderStatus Status { get; private set; } = OrderStatus.Pending;

    public void Confirm()
    {
        Status = OrderStatus.Confirmed;
        RaiseDomainEvent(new OrderConfirmedEvent(Id, CustomerEmail));
    }

    public void Cancel(string reason)
    {
        Status = OrderStatus.Cancelled;
        RaiseDomainEvent(new OrderCancelledEvent(Id, reason));
    }
}
```

### Dispatch Events in SaveChanges

```csharp
public class AppDbContext : DbContext
{
    private readonly IPublisher _publisher;

    public AppDbContext(DbContextOptions options, IPublisher publisher)
        : base(options) => _publisher = publisher;

    public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        // Save first
        var result = await base.SaveChangesAsync(ct);

        // Then dispatch domain events
        var entities = ChangeTracker.Entries<BaseEntity>()
            .Where(e => e.Entity.DomainEvents.Any())
            .Select(e => e.Entity)
            .ToList();

        foreach (var entity in entities)
        {
            foreach (var domainEvent in entity.DomainEvents)
                await _publisher.Publish(domainEvent, ct);

            entity.ClearDomainEvents();
        }

        return result;
    }
}
```

---

## Event Types

| Type                | When to Use                                    | Example                       |
|--------------------|------------------------------------------------|-------------------------------|
| Domain Event        | Something happened in the domain              | OrderCreated, UserRegistered  |
| Integration Event   | Communicate between bounded contexts/services | OrderCreatedIntegrationEvent  |
| Notification        | Side effects (email, logging, cache)          | SendWelcomeEmail              |
| Command             | Request an action (1 handler)                 | CreateOrder, ProcessPayment   |

```
Domain Event:      "An order was created"  → multiple handlers react
Command:           "Create an order"       → single handler processes
Integration Event: "An order was created"  → sent to other microservices
```

---

## Event Ordering and Error Handling

### Sequential vs Parallel Handlers

```csharp
// By default, MediatR publishes notifications sequentially
// To customize, create a custom publisher:

// Parallel execution
public class ParallelPublisher : INotificationPublisher
{
    public async Task Publish(
        IEnumerable<NotificationHandlerExecutor> handlers,
        INotification notification,
        CancellationToken ct)
    {
        var tasks = handlers.Select(h => h.HandlerCallback(notification, ct));
        await Task.WhenAll(tasks);
    }
}

// Register
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
    cfg.NotificationPublisher = new ParallelPublisher();
});
```

### Error Handling in Handlers

```csharp
public class SendOrderEmailHandler : INotificationHandler<OrderCreatedEvent>
{
    private readonly IEmailService _emailService;
    private readonly ILogger<SendOrderEmailHandler> _logger;

    public SendOrderEmailHandler(
        IEmailService emailService,
        ILogger<SendOrderEmailHandler> logger)
    {
        _emailService = emailService;
        _logger = logger;
    }

    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        try
        {
            await _emailService.SendOrderConfirmationAsync(
                notification.CustomerEmail, notification.OrderId);
        }
        catch (Exception ex)
        {
            // Log but don't rethrow — don't break the pipeline for other handlers
            _logger.LogError(ex,
                "Failed to send order confirmation for {OrderId}",
                notification.OrderId);
        }
    }
}
```

---

## Without MediatR — Simple Event Bus

```csharp
public interface IEventBus
{
    Task PublishAsync<TEvent>(TEvent @event, CancellationToken ct = default)
        where TEvent : class;
}

public interface IEventHandler<in TEvent> where TEvent : class
{
    Task HandleAsync(TEvent @event, CancellationToken ct);
}

public class InMemoryEventBus : IEventBus
{
    private readonly IServiceProvider _serviceProvider;

    public InMemoryEventBus(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public async Task PublishAsync<TEvent>(TEvent @event, CancellationToken ct)
        where TEvent : class
    {
        using var scope = _serviceProvider.CreateScope();
        var handlers = scope.ServiceProvider
            .GetServices<IEventHandler<TEvent>>();

        foreach (var handler in handlers)
            await handler.HandleAsync(@event, ct);
    }
}

// Register
builder.Services.AddSingleton<IEventBus, InMemoryEventBus>();
builder.Services.AddScoped<IEventHandler<OrderCreatedEvent>, SendEmailHandler>();
builder.Services.AddScoped<IEventHandler<OrderCreatedEvent>, ReserveStockHandler>();
```

---

## When to Use What

```
Simple side effects (email, log, cache invalidation):
  → MediatR INotification + INotificationHandler

Domain logic reactions (within same bounded context):
  → Domain Events + MediatR

Cross-service communication:
  → Integration Events + Message Queue (RabbitMQ, Azure Service Bus)

Real-time client updates:
  → SignalR in event handlers
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Event-driven architecture  | Components communicate via events, not calls     |
| Publisher                  | Raises/emits events                              |
| Subscriber/Handler         | Reacts to events independently                   |
| INotification              | MediatR event marker interface                   |
| INotificationHandler       | MediatR event handler                            |
| Domain events              | Events raised by entities, dispatched on save    |
| Integration events         | Events sent between services via message queues  |
| Loose coupling             | Publisher doesn't know about handlers            |
| Fire and forget            | Publish event, handlers react independently      |
