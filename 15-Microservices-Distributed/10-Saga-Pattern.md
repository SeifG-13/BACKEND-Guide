# Saga Pattern

## What Is the Saga Pattern?

In a monolith, a single database transaction can span multiple operations. In microservices, each service has its own database — so you can't use a single transaction across services. The Saga pattern manages **distributed transactions** by breaking them into a sequence of local transactions, each with a **compensating action** to undo changes if something fails.

```
Monolith (single transaction):
  BEGIN TRANSACTION
    1. Deduct inventory
    2. Charge payment
    3. Create order
  COMMIT  ← all or nothing

Microservices (no shared transaction):
  1. Inventory Service: Reserve items     ← local transaction
  2. Payment Service: Charge customer     ← local transaction
  3. Order Service: Create order          ← local transaction
  → Step 2 fails? Must undo Step 1 (compensate)
```

---

## Why Not Distributed Transactions (2PC)?

| Approach                  | Description                                    |
|--------------------------|------------------------------------------------|
| 2PC (Two-Phase Commit)    | Coordinator locks all databases, commit/rollback together |
| Saga                      | Each service commits locally, compensates on failure |

```
2PC Problems:
  ✗ All services must be available simultaneously
  ✗ Locks held across services → poor performance
  ✗ Single coordinator = single point of failure
  ✗ Doesn't scale well in microservices

Saga Advantages:
  ✓ Each service commits independently
  ✓ No distributed locks
  ✓ Services can be temporarily unavailable
  ✓ Scales naturally with microservices
```

---

## Saga Types

### Choreography (Event-Based)

Each service listens for events and reacts — no central coordinator:

```
Order Created → Inventory Service hears it → Reserves items
  → Items Reserved → Payment Service hears it → Charges customer
    → Payment Charged → Order Service hears it → Confirms order

If Payment fails:
  → Payment Failed → Inventory Service hears it → Releases items
  → Payment Failed → Order Service hears it → Cancels order
```

```
┌──────────┐    OrderCreated     ┌────────────┐   ItemsReserved   ┌──────────┐
│  Order    │ ──────────────→    │ Inventory   │ ───────────────→  │ Payment  │
│  Service  │                    │ Service     │                   │ Service  │
└──────────┘                    └────────────┘                   └──────────┘
     ↑                                ↑                               │
     │         PaymentCharged         │        PaymentFailed          │
     └────────────────────────────────┴───────────────────────────────┘
```

### Orchestration (Coordinator-Based)

A central orchestrator tells each service what to do:

```
┌──────────────┐
│ Saga          │  1. Tell Inventory: "Reserve items"
│ Orchestrator  │  2. Tell Payment: "Charge customer"
│               │  3. Tell Order: "Confirm order"
│               │  If step 2 fails:
│               │    → Tell Inventory: "Release items"
│               │    → Tell Order: "Cancel order"
└──────┬───────┘
       │
  ┌────┴────┐──────────────┐──────────────┐
  │Inventory│  Payment     │  Order       │
  │ Service │  Service     │  Service     │
  └─────────┘──────────────┘──────────────┘
```

---

## Choreography vs Orchestration

| Aspect              | Choreography                        | Orchestration                      |
|--------------------|-------------------------------------|------------------------------------|
| Coordination        | Decentralized (events)             | Centralized (orchestrator)         |
| Coupling            | Loose — services don't know each other | Orchestrator knows all services |
| Complexity          | Hard to track with many steps      | Clear flow, easy to understand     |
| Single point of failure | None                           | Orchestrator                       |
| Best for            | Simple sagas (2-4 steps)           | Complex sagas (5+ steps)           |

---

## Choreography Implementation

### Domain Events

```csharp
// Shared events (via message bus)
public record OrderCreatedEvent(
    Guid OrderId,
    Guid CustomerId,
    List<OrderItem> Items,
    decimal TotalAmount);

public record ItemsReservedEvent(
    Guid OrderId,
    Guid ReservationId);

public record ItemsReservationFailedEvent(
    Guid OrderId,
    string Reason);

public record PaymentChargedEvent(
    Guid OrderId,
    Guid PaymentId);

public record PaymentFailedEvent(
    Guid OrderId,
    string Reason);

public record OrderConfirmedEvent(Guid OrderId);
public record OrderCancelledEvent(Guid OrderId, string Reason);
```

### Order Service

```csharp
public class OrderService
{
    private readonly AppDbContext _db;
    private readonly IPublishEndpoint _publisher;

    public OrderService(AppDbContext db, IPublishEndpoint publisher)
    {
        _db = db;
        _publisher = publisher;
    }

    public async Task<Guid> CreateOrderAsync(CreateOrderRequest request)
    {
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = request.CustomerId,
            Items = request.Items,
            TotalAmount = request.TotalAmount,
            Status = OrderStatus.Pending
        };

        _db.Orders.Add(order);
        await _db.SaveChangesAsync();

        // Publish event — starts the saga
        await _publisher.Publish(new OrderCreatedEvent(
            order.Id, order.CustomerId, order.Items, order.TotalAmount));

        return order.Id;
    }
}
```

### Inventory Service (Consumer)

```csharp
public class OrderCreatedConsumer : IConsumer<OrderCreatedEvent>
{
    private readonly InventoryDbContext _db;
    private readonly IPublishEndpoint _publisher;

    public OrderCreatedConsumer(InventoryDbContext db, IPublishEndpoint publisher)
    {
        _db = db;
        _publisher = publisher;
    }

    public async Task Consume(ConsumeContext<OrderCreatedEvent> context)
    {
        var message = context.Message;

        try
        {
            // Try to reserve items
            foreach (var item in message.Items)
            {
                var product = await _db.Products.FindAsync(item.ProductId);

                if (product is null || product.Stock < item.Quantity)
                {
                    await _publisher.Publish(new ItemsReservationFailedEvent(
                        message.OrderId, $"Insufficient stock for {item.ProductId}"));
                    return;
                }

                product.Stock -= item.Quantity;
                product.ReservedStock += item.Quantity;
            }

            var reservation = new Reservation
            {
                Id = Guid.NewGuid(),
                OrderId = message.OrderId,
                Items = message.Items,
                CreatedAt = DateTime.UtcNow
            };

            _db.Reservations.Add(reservation);
            await _db.SaveChangesAsync();

            await _publisher.Publish(new ItemsReservedEvent(
                message.OrderId, reservation.Id));
        }
        catch (Exception ex)
        {
            await _publisher.Publish(new ItemsReservationFailedEvent(
                message.OrderId, ex.Message));
        }
    }
}
```

### Payment Service (Consumer)

```csharp
public class ItemsReservedConsumer : IConsumer<ItemsReservedEvent>
{
    private readonly PaymentDbContext _db;
    private readonly IPaymentGateway _gateway;
    private readonly IPublishEndpoint _publisher;

    public ItemsReservedConsumer(
        PaymentDbContext db, IPaymentGateway gateway, IPublishEndpoint publisher)
    {
        _db = db;
        _gateway = gateway;
        _publisher = publisher;
    }

    public async Task Consume(ConsumeContext<ItemsReservedEvent> context)
    {
        var orderId = context.Message.OrderId;

        try
        {
            var result = await _gateway.ChargeAsync(orderId);

            var payment = new Payment
            {
                Id = Guid.NewGuid(),
                OrderId = orderId,
                Status = PaymentStatus.Charged
            };

            _db.Payments.Add(payment);
            await _db.SaveChangesAsync();

            await _publisher.Publish(new PaymentChargedEvent(orderId, payment.Id));
        }
        catch (Exception ex)
        {
            await _publisher.Publish(new PaymentFailedEvent(orderId, ex.Message));
        }
    }
}
```

### Compensation (Undo on Failure)

```csharp
// Inventory Service: release items when payment fails
public class PaymentFailedConsumer : IConsumer<PaymentFailedEvent>
{
    private readonly InventoryDbContext _db;

    public PaymentFailedConsumer(InventoryDbContext db) => _db = db;

    public async Task Consume(ConsumeContext<PaymentFailedEvent> context)
    {
        var reservation = await _db.Reservations
            .FirstOrDefaultAsync(r => r.OrderId == context.Message.OrderId);

        if (reservation is null) return;

        // Release reserved stock
        foreach (var item in reservation.Items)
        {
            var product = await _db.Products.FindAsync(item.ProductId);
            if (product is not null)
            {
                product.Stock += item.Quantity;
                product.ReservedStock -= item.Quantity;
            }
        }

        _db.Reservations.Remove(reservation);
        await _db.SaveChangesAsync();
    }
}

// Order Service: cancel order when payment fails
public class PaymentFailedOrderConsumer : IConsumer<PaymentFailedEvent>
{
    private readonly OrderDbContext _db;

    public PaymentFailedOrderConsumer(OrderDbContext db) => _db = db;

    public async Task Consume(ConsumeContext<PaymentFailedEvent> context)
    {
        var order = await _db.Orders.FindAsync(context.Message.OrderId);
        if (order is not null)
        {
            order.Status = OrderStatus.Cancelled;
            order.CancellationReason = context.Message.Reason;
            await _db.SaveChangesAsync();
        }
    }
}
```

---

## Orchestration Implementation (MassTransit)

MassTransit has built-in saga orchestration with state machines:

### Saga State

```csharp
public class OrderSagaState : SagaStateMachineInstance
{
    public Guid CorrelationId { get; set; }
    public string CurrentState { get; set; } = default!;

    public Guid OrderId { get; set; }
    public Guid CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    public Guid? ReservationId { get; set; }
    public Guid? PaymentId { get; set; }
    public string? FailureReason { get; set; }
}
```

### Saga State Machine

```csharp
public class OrderSaga : MassTransitStateMachine<OrderSagaState>
{
    // States
    public State Submitted { get; private set; } = default!;
    public State ItemsReserved { get; private set; } = default!;
    public State PaymentCharged { get; private set; } = default!;
    public State Completed { get; private set; } = default!;
    public State Cancelled { get; private set; } = default!;

    // Events
    public Event<OrderCreatedEvent> OrderCreated { get; private set; } = default!;
    public Event<ItemsReservedEvent> ItemsReserved_ { get; private set; } = default!;
    public Event<ItemsReservationFailedEvent> ItemsReservationFailed { get; private set; } = default!;
    public Event<PaymentChargedEvent> PaymentCharged_ { get; private set; } = default!;
    public Event<PaymentFailedEvent> PaymentFailed { get; private set; } = default!;

    public OrderSaga()
    {
        InstanceState(x => x.CurrentState);

        // Correlate events by OrderId
        Event(() => OrderCreated, x => x.CorrelateById(c => c.Message.OrderId));
        Event(() => ItemsReserved_, x => x.CorrelateById(c => c.Message.OrderId));
        Event(() => ItemsReservationFailed, x => x.CorrelateById(c => c.Message.OrderId));
        Event(() => PaymentCharged_, x => x.CorrelateById(c => c.Message.OrderId));
        Event(() => PaymentFailed, x => x.CorrelateById(c => c.Message.OrderId));

        // Define the saga flow
        Initially(
            When(OrderCreated)
                .Then(context =>
                {
                    context.Saga.OrderId = context.Message.OrderId;
                    context.Saga.CustomerId = context.Message.CustomerId;
                    context.Saga.TotalAmount = context.Message.TotalAmount;
                })
                .TransitionTo(Submitted)
                .Publish(context => new ReserveItemsCommand(
                    context.Saga.OrderId, context.Message.Items))
        );

        During(Submitted,
            When(ItemsReserved_)
                .Then(context =>
                    context.Saga.ReservationId = context.Message.ReservationId)
                .TransitionTo(ItemsReserved)
                .Publish(context => new ChargePaymentCommand(
                    context.Saga.OrderId,
                    context.Saga.CustomerId,
                    context.Saga.TotalAmount)),

            When(ItemsReservationFailed)
                .Then(context =>
                    context.Saga.FailureReason = context.Message.Reason)
                .TransitionTo(Cancelled)
                .Publish(context => new CancelOrderCommand(
                    context.Saga.OrderId, context.Message.Reason))
        );

        During(ItemsReserved,
            When(PaymentCharged_)
                .Then(context =>
                    context.Saga.PaymentId = context.Message.PaymentId)
                .TransitionTo(Completed)
                .Publish(context => new ConfirmOrderCommand(context.Saga.OrderId)),

            When(PaymentFailed)
                .Then(context =>
                    context.Saga.FailureReason = context.Message.Reason)
                .TransitionTo(Cancelled)
                // Compensating actions
                .Publish(context => new ReleaseItemsCommand(
                    context.Saga.OrderId, context.Saga.ReservationId!.Value))
                .Publish(context => new CancelOrderCommand(
                    context.Saga.OrderId, context.Message.Reason))
        );
    }
}
```

### Registration

```csharp
builder.Services.AddMassTransit(x =>
{
    x.AddSagaStateMachine<OrderSaga, OrderSagaState>()
        .EntityFrameworkRepository(r =>
        {
            r.ConcurrencyMode = ConcurrencyMode.Pessimistic;
            r.AddDbContext<DbContext, SagaDbContext>((provider, optionsBuilder) =>
            {
                optionsBuilder.UseSqlServer(
                    provider.GetRequiredService<IConfiguration>()
                        .GetConnectionString("SagaDb"));
            });
        });

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("rabbitmq", "/", h =>
        {
            h.Username("guest");
            h.Password("guest");
        });
        cfg.ConfigureEndpoints(context);
    });
});
```

---

## Saga State Persistence

Store saga state so it survives restarts:

```csharp
// EF Core DbContext for saga state
public class SagaDbContext : DbContext
{
    public SagaDbContext(DbContextOptions<SagaDbContext> options) : base(options) { }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<OrderSagaState>(entity =>
        {
            entity.HasKey(s => s.CorrelationId);
            entity.Property(s => s.CurrentState).HasMaxLength(64);
            entity.HasIndex(s => s.OrderId);
        });
    }
}
```

```
Saga state storage options:
  In-Memory       → Fast, lost on restart (dev only)
  SQL Server      → Durable, supports concurrency
  Redis           → Fast, distributed
  MongoDB         → Flexible schema
```

---

## Handling Edge Cases

### Idempotency

```csharp
public class ItemsReservedConsumer : IConsumer<ItemsReservedEvent>
{
    public async Task Consume(ConsumeContext<ItemsReservedEvent> context)
    {
        var orderId = context.Message.OrderId;

        // Check if already processed (idempotent)
        var existing = await _db.Payments
            .AnyAsync(p => p.OrderId == orderId);

        if (existing)
            return; // Already processed — skip

        // Process normally...
    }
}
```

### Timeout Handling

```csharp
// In the saga state machine
During(Submitted,
    When(ItemsReserved_)
        .TransitionTo(ItemsReserved)
        .Publish(context => new ChargePaymentCommand(context.Saga.OrderId,
            context.Saga.CustomerId, context.Saga.TotalAmount)),

    When(ItemsReservationFailed)
        .TransitionTo(Cancelled)
        .Publish(context => new CancelOrderCommand(
            context.Saga.OrderId, context.Message.Reason))
);

// Schedule timeout — if no response in 5 minutes, cancel
Schedule(() => ReservationTimeout, x => x.ReservationTimeoutTokenId, s =>
{
    s.Delay = TimeSpan.FromMinutes(5);
    s.Received = x => x.CorrelateById(m => m.Message.OrderId);
});

During(Submitted,
    When(ReservationTimeout.Received)
        .TransitionTo(Cancelled)
        .Publish(context => new CancelOrderCommand(
            context.Saga.OrderId, "Reservation timed out"))
);
```

---

## Complete Saga Flow

```
Happy Path:
  1. Order Service    → OrderCreated event
  2. Inventory Service → Reserves items → ItemsReserved event
  3. Payment Service  → Charges customer → PaymentCharged event
  4. Order Service    → Confirms order → OrderConfirmed event
  ✓ Done

Failure at Payment:
  1. Order Service    → OrderCreated event
  2. Inventory Service → Reserves items → ItemsReserved event
  3. Payment Service  → Charge fails → PaymentFailed event
  4. Inventory Service → Releases items (compensate)
  5. Order Service    → Cancels order (compensate)
  ✓ Consistent state restored

Failure at Inventory:
  1. Order Service    → OrderCreated event
  2. Inventory Service → No stock → ItemsReservationFailed event
  3. Order Service    → Cancels order (compensate)
  ✓ Consistent state restored
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Saga pattern               | Manage distributed transactions with local commits and compensations |
| Choreography               | Services react to events — no coordinator         |
| Orchestration              | Central coordinator directs the flow              |
| Compensating action        | Undo a step when a later step fails               |
| MassTransit state machine  | Built-in saga orchestration for .NET              |
| Saga state                 | Persisted state tracking saga progress            |
| Idempotency                | Handle duplicate messages safely                  |
| Timeout                    | Cancel saga if a step takes too long              |
| 2PC alternative            | Sagas replace distributed locks with eventual consistency |
