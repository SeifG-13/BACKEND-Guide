# Outbox Pattern

## What Is the Outbox Pattern?

The Outbox pattern solves a critical problem in microservices: **how to reliably update a database AND publish an event**. Without it, you risk inconsistencies — the database updates but the event never publishes, or vice versa.

```
The Problem — Two Operations, No Transaction:
  1. Save order to database      ← succeeds
  2. Publish OrderCreated event  ← message broker is down → event lost!
  → Database has the order, but no other service knows about it

Or worse:
  1. Publish OrderCreated event  ← succeeds
  2. Save order to database      ← database fails → event was sent for nothing!
  → Other services react to an order that doesn't exist
```

```
The Solution — Outbox Pattern:
  1. Save order + outbox message in ONE database transaction
  2. Background process reads outbox → publishes events
  3. Marks outbox messages as published

  → If step 2 fails, it retries — the message is safely in the database
  → Guaranteed: if the order exists, the event WILL be published
```

---

## How It Works

```
┌─────────────────────────────────────────────┐
│              Database Transaction            │
│                                              │
│  1. INSERT INTO Orders (...)                 │
│  2. INSERT INTO OutboxMessages (...)         │
│                                              │
│  COMMIT  ← both or neither                  │
└─────────────────────────────────────────────┘
                    │
                    ↓
┌─────────────────────────────────────────────┐
│         Background Worker (polling)          │
│                                              │
│  3. SELECT * FROM OutboxMessages             │
│     WHERE ProcessedAt IS NULL                │
│  4. Publish each message to message broker   │
│  5. UPDATE OutboxMessages SET ProcessedAt=NOW│
└─────────────────────────────────────────────┘
                    │
                    ↓
           ┌──────────────┐
           │ Message Broker│ → Other Services
           │ (RabbitMQ)    │
           └──────────────┘
```

---

## Implementation

### Outbox Message Entity

```csharp
public class OutboxMessage
{
    public Guid Id { get; set; }
    public string Type { get; set; } = default!;        // Event type name
    public string Content { get; set; } = default!;      // Serialized event
    public DateTime CreatedAt { get; set; }
    public DateTime? ProcessedAt { get; set; }
    public string? Error { get; set; }
    public int RetryCount { get; set; }
}
```

### DbContext Configuration

```csharp
public class AppDbContext : DbContext
{
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OutboxMessage> OutboxMessages => Set<OutboxMessage>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<OutboxMessage>(entity =>
        {
            entity.HasKey(e => e.Id);
            entity.HasIndex(e => e.ProcessedAt)
                .HasFilter("[ProcessedAt] IS NULL");  // Fast query for unprocessed
            entity.Property(e => e.Type).HasMaxLength(256);
        });
    }
}
```

### Saving Data + Outbox Message in One Transaction

```csharp
public class OrderService
{
    private readonly AppDbContext _db;

    public OrderService(AppDbContext db) => _db = db;

    public async Task<Guid> CreateOrderAsync(CreateOrderRequest request)
    {
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = request.CustomerId,
            Items = request.Items,
            TotalAmount = request.TotalAmount,
            Status = OrderStatus.Pending,
            CreatedAt = DateTime.UtcNow
        };

        var orderEvent = new OrderCreatedEvent(
            order.Id, order.CustomerId, order.TotalAmount);

        var outboxMessage = new OutboxMessage
        {
            Id = Guid.NewGuid(),
            Type = nameof(OrderCreatedEvent),
            Content = JsonSerializer.Serialize(orderEvent),
            CreatedAt = DateTime.UtcNow
        };

        // Both saved in the SAME transaction
        _db.Orders.Add(order);
        _db.OutboxMessages.Add(outboxMessage);
        await _db.SaveChangesAsync();

        return order.Id;
    }
}
```

### Background Worker (Outbox Processor)

```csharp
public class OutboxProcessor : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<OutboxProcessor> _logger;

    public OutboxProcessor(
        IServiceScopeFactory scopeFactory,
        ILogger<OutboxProcessor> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await ProcessOutboxMessages(stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error processing outbox messages");
            }

            await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken);
        }
    }

    private async Task ProcessOutboxMessages(CancellationToken ct)
    {
        using var scope = _scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
        var publisher = scope.ServiceProvider.GetRequiredService<IPublishEndpoint>();

        var messages = await db.OutboxMessages
            .Where(m => m.ProcessedAt == null && m.RetryCount < 5)
            .OrderBy(m => m.CreatedAt)
            .Take(20)
            .ToListAsync(ct);

        foreach (var message in messages)
        {
            try
            {
                var eventObject = DeserializeEvent(message.Type, message.Content);
                await publisher.Publish(eventObject, ct);

                message.ProcessedAt = DateTime.UtcNow;
                _logger.LogInformation("Published outbox message {Id} ({Type})",
                    message.Id, message.Type);
            }
            catch (Exception ex)
            {
                message.RetryCount++;
                message.Error = ex.Message;
                _logger.LogWarning(ex, "Failed to publish outbox message {Id}", message.Id);
            }
        }

        await db.SaveChangesAsync(ct);
    }

    private object DeserializeEvent(string type, string content)
    {
        var eventType = type switch
        {
            nameof(OrderCreatedEvent) => typeof(OrderCreatedEvent),
            nameof(OrderCancelledEvent) => typeof(OrderCancelledEvent),
            nameof(PaymentChargedEvent) => typeof(PaymentChargedEvent),
            _ => throw new InvalidOperationException($"Unknown event type: {type}")
        };

        return JsonSerializer.Deserialize(content, eventType)!;
    }
}
```

### Registration

```csharp
builder.Services.AddHostedService<OutboxProcessor>();
```

---

## Interceptor Approach (Automatic Outbox)

Instead of manually creating outbox messages, intercept `SaveChanges` to capture domain events automatically:

### Domain Events on Entities

```csharp
public abstract class BaseEntity
{
    private readonly List<IDomainEvent> _domainEvents = [];
    public IReadOnlyList<IDomainEvent> DomainEvents => _domainEvents;

    public void AddDomainEvent(IDomainEvent domainEvent)
        => _domainEvents.Add(domainEvent);

    public void ClearDomainEvents()
        => _domainEvents.Clear();
}

public interface IDomainEvent
{
    DateTime OccurredAt { get; }
}

public record OrderCreatedEvent(
    Guid OrderId,
    Guid CustomerId,
    decimal TotalAmount) : IDomainEvent
{
    public DateTime OccurredAt { get; } = DateTime.UtcNow;
}
```

### Entity Raises Events

```csharp
public class Order : BaseEntity
{
    public Guid Id { get; set; }
    public Guid CustomerId { get; set; }
    public decimal TotalAmount { get; set; }
    public OrderStatus Status { get; set; }

    public static Order Create(Guid customerId, decimal totalAmount)
    {
        var order = new Order
        {
            Id = Guid.NewGuid(),
            CustomerId = customerId,
            TotalAmount = totalAmount,
            Status = OrderStatus.Pending
        };

        order.AddDomainEvent(new OrderCreatedEvent(
            order.Id, customerId, totalAmount));

        return order;
    }
}
```

### SaveChanges Interceptor

```csharp
public class OutboxInterceptor : SaveChangesInterceptor
{
    public override async ValueTask<InterceptionResult<int>> SavingChangesAsync(
        DbContextEventData eventData,
        InterceptionResult<int> result,
        CancellationToken ct = default)
    {
        var context = eventData.Context;
        if (context is null) return result;

        // Collect domain events from all changed entities
        var entities = context.ChangeTracker
            .Entries<BaseEntity>()
            .Where(e => e.Entity.DomainEvents.Count > 0)
            .ToList();

        var outboxMessages = entities
            .SelectMany(e => e.Entity.DomainEvents)
            .Select(domainEvent => new OutboxMessage
            {
                Id = Guid.NewGuid(),
                Type = domainEvent.GetType().Name,
                Content = JsonSerializer.Serialize(domainEvent, domainEvent.GetType()),
                CreatedAt = DateTime.UtcNow
            })
            .ToList();

        // Add outbox messages to the same transaction
        context.Set<OutboxMessage>().AddRange(outboxMessages);

        // Clear domain events
        foreach (var entity in entities)
            entity.Entity.ClearDomainEvents();

        return result;
    }
}
```

### Register Interceptor

```csharp
builder.Services.AddDbContext<AppDbContext>((sp, options) =>
{
    options.UseSqlServer(connectionString);
    options.AddInterceptors(new OutboxInterceptor());
});
```

### Usage Becomes Clean

```csharp
public class OrderService
{
    private readonly AppDbContext _db;

    public OrderService(AppDbContext db) => _db = db;

    public async Task<Guid> CreateOrderAsync(CreateOrderRequest request)
    {
        // Entity raises domain event in the Create method
        var order = Order.Create(request.CustomerId, request.TotalAmount);

        _db.Orders.Add(order);
        await _db.SaveChangesAsync();
        // Interceptor automatically creates outbox message
        // Background worker publishes it later

        return order.Id;
    }
}
```

---

## MassTransit Built-in Outbox

MassTransit provides a built-in transactional outbox:

```csharp
builder.Services.AddMassTransit(x =>
{
    x.AddEntityFrameworkOutbox<AppDbContext>(o =>
    {
        o.UseSqlServer();

        // Poll for outbox messages every 5 seconds
        o.QueryDelay = TimeSpan.FromSeconds(5);

        // Use bus outbox for publishing outside consumers
        o.UseBusOutbox();
    });

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("rabbitmq");
        cfg.ConfigureEndpoints(context);
    });
});
```

```csharp
// MassTransit outbox usage — just publish normally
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
        var order = new Order { /* ... */ };
        _db.Orders.Add(order);

        // MassTransit stores the message in the outbox table
        // within the same SaveChanges transaction
        await _publisher.Publish(new OrderCreatedEvent(
            order.Id, request.CustomerId, request.TotalAmount));

        await _db.SaveChangesAsync();
        // Message is published reliably after commit

        return order.Id;
    }
}
```

---

## Outbox Cleanup

Old processed messages should be cleaned up:

```csharp
public class OutboxCleanupService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public OutboxCleanupService(IServiceScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            using var scope = _scopeFactory.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();

            var cutoff = DateTime.UtcNow.AddDays(-7);

            await db.OutboxMessages
                .Where(m => m.ProcessedAt != null && m.ProcessedAt < cutoff)
                .ExecuteDeleteAsync(stoppingToken);

            await Task.Delay(TimeSpan.FromHours(1), stoppingToken);
        }
    }
}
```

---

## Inbox Pattern (Idempotent Consumers)

The Inbox pattern is the consumer-side counterpart — it prevents processing the same message twice:

```csharp
public class InboxMessage
{
    public Guid MessageId { get; set; }
    public string ConsumerType { get; set; } = default!;
    public DateTime ProcessedAt { get; set; }
}

public class OrderCreatedConsumer : IConsumer<OrderCreatedEvent>
{
    private readonly AppDbContext _db;

    public OrderCreatedConsumer(AppDbContext db) => _db = db;

    public async Task Consume(ConsumeContext<OrderCreatedEvent> context)
    {
        var messageId = context.MessageId ?? Guid.NewGuid();
        var consumerType = nameof(OrderCreatedConsumer);

        // Check if already processed
        var alreadyProcessed = await _db.InboxMessages
            .AnyAsync(i => i.MessageId == messageId
                        && i.ConsumerType == consumerType);

        if (alreadyProcessed)
            return;

        // Process the message
        // ...

        // Mark as processed
        _db.InboxMessages.Add(new InboxMessage
        {
            MessageId = messageId,
            ConsumerType = consumerType,
            ProcessedAt = DateTime.UtcNow
        });

        await _db.SaveChangesAsync();
    }
}
```

---

## Polling vs Change Data Capture

```
Polling (simple):
  Background worker queries outbox table every N seconds
  ✓ Simple to implement
  ✗ Delay between save and publish
  ✗ Database load from polling

Change Data Capture (CDC):
  Database log reader detects new outbox rows
  Tools: Debezium, SQL Server CDC
  ✓ Near real-time publishing
  ✓ No polling overhead
  ✗ More infrastructure complexity
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Outbox pattern             | Store events in DB alongside data, publish later  |
| Transactional guarantee    | Data + event saved in one transaction             |
| Background processor       | Polls outbox table, publishes to message broker   |
| Interceptor approach       | Auto-capture domain events on SaveChanges         |
| MassTransit outbox         | Built-in transactional outbox support             |
| Inbox pattern              | Consumer-side deduplication                       |
| Outbox cleanup             | Remove old processed messages periodically        |
| Retry with max count       | Retry failed publishes, skip after N failures     |
| CDC                        | Alternative to polling using database change log  |
| At-least-once delivery     | Outbox guarantees event is published at least once|
