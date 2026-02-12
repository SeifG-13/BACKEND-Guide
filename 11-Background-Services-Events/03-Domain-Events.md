# Domain Events

## What Are Domain Events?

Domain events represent **something that happened** in your domain that other parts of the system need to react to. They decouple the action from its side effects.

```
Without Domain Events:
  OrderService.Create() {
      SaveOrder();
      SendConfirmationEmail();      ← Coupled
      UpdateInventory();            ← Coupled
      NotifyWarehouse();            ← Coupled
      LogAuditTrail();              ← Coupled
  }

With Domain Events:
  OrderService.Create() {
      SaveOrder();
      Raise(new OrderCreatedEvent(order));  ← Decoupled
  }

  // Handlers react independently:
  OrderCreatedHandler → SendConfirmationEmail()
  InventoryHandler    → UpdateInventory()
  WarehouseHandler    → NotifyWarehouse()
  AuditHandler        → LogAuditTrail()
```

---

## Why Domain Events?

| Benefit                | Description                                          |
|-----------------------|------------------------------------------------------|
| Decoupling             | Creator doesn't know about side effects             |
| Single Responsibility  | Each handler does one thing                         |
| Open/Closed Principle   | Add new reactions without changing existing code   |
| Testability            | Test each handler in isolation                      |
| Scalability            | Handlers can be async, queued, or distributed       |

---

## Implementation with MediatR

### Define Domain Events

```csharp
using MediatR;

// Base marker interface (optional)
public interface IDomainEvent : INotification { }

// Specific events
public record OrderCreatedEvent(
    int OrderId,
    string UserId,
    decimal Total,
    List<OrderItemDto> Items) : IDomainEvent;

public record OrderShippedEvent(
    int OrderId,
    string TrackingNumber,
    DateTime ShippedAt) : IDomainEvent;

public record UserRegisteredEvent(
    string UserId,
    string Email,
    string FullName) : IDomainEvent;

public record ProductOutOfStockEvent(
    int ProductId,
    string ProductName) : IDomainEvent;

public record PaymentReceivedEvent(
    int OrderId,
    decimal Amount,
    string PaymentMethod) : IDomainEvent;
```

### Create Event Handlers

```csharp
// Handler 1: Send confirmation email
public class SendOrderConfirmationHandler
    : INotificationHandler<OrderCreatedEvent>
{
    private readonly IEmailService _emailService;
    private readonly ILogger<SendOrderConfirmationHandler> _logger;

    public SendOrderConfirmationHandler(
        IEmailService emailService,
        ILogger<SendOrderConfirmationHandler> logger)
    {
        _emailService = emailService;
        _logger = logger;
    }

    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        _logger.LogInformation("Sending confirmation for order {OrderId}",
            notification.OrderId);

        await _emailService.SendOrderConfirmationAsync(
            notification.UserId,
            notification.OrderId,
            notification.Total);
    }
}

// Handler 2: Update inventory
public class UpdateInventoryHandler
    : INotificationHandler<OrderCreatedEvent>
{
    private readonly IInventoryService _inventoryService;

    public UpdateInventoryHandler(IInventoryService inventoryService)
        => _inventoryService = inventoryService;

    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        foreach (var item in notification.Items)
        {
            await _inventoryService.DeductStockAsync(
                item.ProductId, item.Quantity);
        }
    }
}

// Handler 3: Notify warehouse
public class NotifyWarehouseHandler
    : INotificationHandler<OrderCreatedEvent>
{
    private readonly IHubContext<NotificationHub> _hubContext;

    public NotifyWarehouseHandler(IHubContext<NotificationHub> hubContext)
        => _hubContext = hubContext;

    public async Task Handle(OrderCreatedEvent notification, CancellationToken ct)
    {
        await _hubContext.Clients.Group("Warehouse")
            .SendAsync("NewOrder", new
            {
                notification.OrderId,
                notification.Items
            }, ct);
    }
}
```

### Raise Events from Service/Entity

```csharp
public class OrderService : IOrderService
{
    private readonly AppDbContext _context;
    private readonly IMediator _mediator;

    public OrderService(AppDbContext context, IMediator mediator)
    {
        _context = context;
        _mediator = mediator;
    }

    public async Task<OrderDto> CreateAsync(CreateOrderRequest request)
    {
        var order = new Order
        {
            UserId = request.UserId,
            Items = request.Items.Select(i => new OrderItem
            {
                ProductId = i.ProductId,
                Quantity = i.Quantity,
                UnitPrice = i.UnitPrice
            }).ToList(),
            Status = OrderStatus.Created
        };

        _context.Orders.Add(order);
        await _context.SaveChangesAsync();

        // Publish domain event — all handlers execute
        await _mediator.Publish(new OrderCreatedEvent(
            OrderId: order.Id,
            UserId: order.UserId,
            Total: order.Items.Sum(i => i.Quantity * i.UnitPrice),
            Items: order.Items.Select(i =>
                new OrderItemDto(i.ProductId, "", i.Quantity, i.UnitPrice, 0)).ToList()));

        return OrderDto.FromEntity(order);
    }
}
```

---

## Domain Events on Entities (DDD Pattern)

Collect events on entities and dispatch them during SaveChanges:

```csharp
// Base entity with domain events
public abstract class BaseEntity
{
    private readonly List<IDomainEvent> _domainEvents = [];

    public IReadOnlyList<IDomainEvent> DomainEvents => _domainEvents.AsReadOnly();

    protected void RaiseDomainEvent(IDomainEvent domainEvent)
        => _domainEvents.Add(domainEvent);

    public void ClearDomainEvents() => _domainEvents.Clear();
}

// Entity raises events
public class Order : BaseEntity
{
    public int Id { get; set; }
    public string UserId { get; set; } = string.Empty;
    public OrderStatus Status { get; set; }
    public List<OrderItem> Items { get; set; } = [];

    public void MarkAsShipped(string trackingNumber)
    {
        Status = OrderStatus.Shipped;
        RaiseDomainEvent(new OrderShippedEvent(Id, trackingNumber, DateTime.UtcNow));
    }

    public void Cancel()
    {
        Status = OrderStatus.Cancelled;
        RaiseDomainEvent(new OrderCancelledEvent(Id, DateTime.UtcNow));
    }
}
```

### Dispatch Events in DbContext

```csharp
public class AppDbContext : DbContext
{
    private readonly IMediator _mediator;

    public AppDbContext(DbContextOptions<AppDbContext> options, IMediator mediator)
        : base(options)
    {
        _mediator = mediator;
    }

    public override async Task<int> SaveChangesAsync(CancellationToken ct = default)
    {
        // Collect all domain events before saving
        var entities = ChangeTracker.Entries<BaseEntity>()
            .Where(e => e.Entity.DomainEvents.Any())
            .Select(e => e.Entity)
            .ToList();

        var domainEvents = entities
            .SelectMany(e => e.DomainEvents)
            .ToList();

        // Clear events from entities
        entities.ForEach(e => e.ClearDomainEvents());

        // Save changes first
        var result = await base.SaveChangesAsync(ct);

        // Then dispatch events (after successful save)
        foreach (var domainEvent in domainEvents)
        {
            await _mediator.Publish(domainEvent, ct);
        }

        return result;
    }
}
```

```csharp
// Usage — events raised automatically on SaveChanges
public async Task ShipOrderAsync(int orderId, string trackingNumber)
{
    var order = await _context.Orders.FindAsync(orderId)
        ?? throw new NotFoundException("Order not found");

    order.MarkAsShipped(trackingNumber);  // Raises OrderShippedEvent

    await _context.SaveChangesAsync();    // Dispatches events after save
}
```

---

## Event vs Command

| Aspect     | Event (Notification)                  | Command (Request)                    |
|-----------|----------------------------------------|--------------------------------------|
| Naming     | Past tense: `OrderCreated`           | Imperative: `CreateOrder`            |
| Handlers   | 0 or many handlers                   | Exactly 1 handler                    |
| Purpose    | Notify about something that happened | Request an action to be performed    |
| Return     | No return value                      | Returns a result                     |
| MediatR    | `INotification` + `Publish()`        | `IRequest<T>` + `Send()`            |

---

## Summary

| Concept                   | Description                                    |
|--------------------------|------------------------------------------------|
| Domain event              | Something that happened in the domain         |
| `INotification`           | MediatR marker for events                     |
| `INotificationHandler<T>` | Handles a specific event                      |
| `_mediator.Publish()`     | Dispatch event to all handlers                |
| Entity-raised events      | Entities collect events, DbContext dispatches |
| Decoupling                | Action doesn't know about side effects        |
| Multiple handlers         | Many handlers per event (email, stock, audit) |
