# AMQP (Advanced Message Queuing Protocol)

## What Is AMQP?

AMQP is an **open standard protocol** for message-oriented middleware. It defines how messages are formatted, routed, queued, and delivered between applications. RabbitMQ is the most popular AMQP broker.

```
HTTP (Request-Response):
  Client → Request → Server → Response → Client
  → Synchronous, client waits for response
  → If server is down, request fails

AMQP (Message Queuing):
  Producer → Message → Broker (Queue) → Consumer
  → Asynchronous, producer doesn't wait
  → If consumer is down, messages wait in the queue
  → Consumer processes when ready
```

```
┌──────────┐    publish     ┌──────────┐    deliver    ┌──────────┐
│ Producer  │ ─────────────→│  Broker   │ ────────────→│ Consumer  │
│ (Sender)  │               │(RabbitMQ) │              │(Receiver) │
└──────────┘               └──────────┘              └──────────┘
                            │ Exchange │
                            │    ↓     │
                            │  Queue   │
                            │  Queue   │
                            │  Queue   │
                            └──────────┘
```

---

## AMQP Core Concepts

| Concept          | Description                                           |
|-----------------|-------------------------------------------------------|
| Producer         | Application that sends messages                      |
| Consumer         | Application that receives messages                   |
| Broker           | Server that routes and stores messages (RabbitMQ)    |
| Exchange         | Receives messages from producers, routes to queues   |
| Queue            | Buffer that stores messages until consumed           |
| Binding          | Rule linking an exchange to a queue                  |
| Routing Key      | Key used to determine which queue gets the message   |
| Virtual Host     | Logical grouping of exchanges and queues             |
| Connection       | TCP connection to the broker                         |
| Channel          | Lightweight virtual connection within a connection   |

```
Message flow:
  Producer → Exchange → Binding (routing key) → Queue → Consumer

  Producer publishes to an Exchange (never directly to a queue)
  Exchange routes to Queue(s) based on bindings and routing keys
  Consumer reads from a Queue
```

---

## Exchange Types

| Exchange Type  | Routing Logic                                      | Use Case                    |
|---------------|----------------------------------------------------|-----------------------------|
| Direct         | Exact routing key match                           | Task queues, specific routing|
| Fanout         | Broadcast to ALL bound queues (ignores routing key)| Notifications, events       |
| Topic          | Pattern matching on routing key (*.logs.#)        | Log routing, event filtering|
| Headers        | Match on message header attributes                | Complex routing rules       |

```
Direct Exchange:
  Message(routing_key="order.created") → Queue bound with "order.created" ✓
                                       → Queue bound with "order.shipped" ✗

Fanout Exchange:
  Message → Queue A ✓
          → Queue B ✓
          → Queue C ✓  (all queues get a copy)

Topic Exchange:
  Message(routing_key="order.created.us")
    → Queue bound with "order.created.*"  ✓  (* = one word)
    → Queue bound with "order.#"          ✓  (# = zero or more words)
    → Queue bound with "payment.#"        ✗
```

---

## RabbitMQ with .NET (Raw Client)

### Setup

```bash
dotnet add package RabbitMQ.Client
```

### Producer

```csharp
public class RabbitMqProducer : IDisposable
{
    private readonly IConnection _connection;
    private readonly IChannel _channel;

    public RabbitMqProducer()
    {
        var factory = new ConnectionFactory
        {
            HostName = "localhost",
            UserName = "guest",
            Password = "guest",
            Port = 5672
        };

        _connection = factory.CreateConnectionAsync().Result;
        _channel = _connection.CreateChannelAsync().Result;

        // Declare exchange
        _channel.ExchangeDeclareAsync(
            exchange: "orders",
            type: ExchangeType.Topic,
            durable: true).Wait();
    }

    public async Task PublishAsync<T>(string routingKey, T message)
    {
        var body = JsonSerializer.SerializeToUtf8Bytes(message);

        var properties = new BasicProperties
        {
            ContentType = "application/json",
            DeliveryMode = DeliveryModes.Persistent,  // Survive broker restart
            MessageId = Guid.NewGuid().ToString(),
            Timestamp = new AmqpTimestamp(DateTimeOffset.UtcNow.ToUnixTimeSeconds())
        };

        await _channel.BasicPublishAsync(
            exchange: "orders",
            routingKey: routingKey,
            mandatory: false,
            basicProperties: properties,
            body: body);
    }

    public void Dispose()
    {
        _channel?.Dispose();
        _connection?.Dispose();
    }
}

// Usage
await producer.PublishAsync("order.created", new OrderCreatedEvent
{
    OrderId = Guid.NewGuid(),
    CustomerId = customerId,
    TotalAmount = 99.99m
});
```

### Consumer

```csharp
public class RabbitMqConsumer : BackgroundService
{
    private IConnection? _connection;
    private IChannel? _channel;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var factory = new ConnectionFactory
        {
            HostName = "localhost",
            UserName = "guest",
            Password = "guest"
        };

        _connection = await factory.CreateConnectionAsync();
        _channel = await _connection.CreateChannelAsync();

        // Declare queue
        await _channel.QueueDeclareAsync(
            queue: "order-processing",
            durable: true,
            exclusive: false,
            autoDelete: false);

        // Bind queue to exchange
        await _channel.QueueBindAsync(
            queue: "order-processing",
            exchange: "orders",
            routingKey: "order.created");

        // Prefetch — process one message at a time
        await _channel.BasicQosAsync(prefetchSize: 0, prefetchCount: 1, global: false);

        var consumer = new AsyncEventingBasicConsumer(_channel);
        consumer.ReceivedAsync += async (sender, args) =>
        {
            try
            {
                var message = JsonSerializer.Deserialize<OrderCreatedEvent>(args.Body.Span);
                await ProcessOrderAsync(message!);

                // Acknowledge — message removed from queue
                await _channel.BasicAckAsync(args.DeliveryTag, multiple: false);
            }
            catch (Exception)
            {
                // Negative acknowledge — requeue for retry
                await _channel.BasicNackAsync(args.DeliveryTag, multiple: false, requeue: true);
            }
        };

        await _channel.BasicConsumeAsync(
            queue: "order-processing",
            autoAck: false,  // Manual acknowledgment
            consumer: consumer);

        // Keep running
        await Task.Delay(Timeout.Infinite, stoppingToken);
    }
}
```

---

## Message Acknowledgment

```
Auto-Ack (autoAck: true):
  Message delivered to consumer → immediately removed from queue
  → If consumer crashes during processing, message is LOST

Manual-Ack (autoAck: false):
  Message delivered to consumer → stays in queue until acked
  Consumer processes successfully → BasicAck → removed from queue
  Consumer crashes → message redelivered to another consumer

  BasicAck  → "I processed it successfully"  → Remove from queue
  BasicNack → "I failed"  → requeue: true  → Back to queue for retry
                           → requeue: false → Dead letter queue or discard
```

---

## MassTransit (High-Level Abstraction)

MassTransit provides a clean abstraction over AMQP:

```bash
dotnet add package MassTransit.RabbitMQ
```

```csharp
// Registration
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<OrderCreatedConsumer>();

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host("localhost", "/", h =>
        {
            h.Username("guest");
            h.Password("guest");
        });

        cfg.ConfigureEndpoints(context);
    });
});
```

```csharp
// Consumer
public class OrderCreatedConsumer : IConsumer<OrderCreatedEvent>
{
    public async Task Consume(ConsumeContext<OrderCreatedEvent> context)
    {
        var order = context.Message;
        // Process the order...
    }
}

// Publishing
public class OrderService
{
    private readonly IPublishEndpoint _publisher;

    public OrderService(IPublishEndpoint publisher) => _publisher = publisher;

    public async Task CreateOrderAsync()
    {
        await _publisher.Publish(new OrderCreatedEvent
        {
            OrderId = Guid.NewGuid(),
            TotalAmount = 99.99m
        });
    }
}
```

---

## Message Durability and Reliability

```
Durability levels:
  1. Exchange durability    → Exchange survives broker restart
  2. Queue durability       → Queue survives broker restart
  3. Message persistence    → Message written to disk (DeliveryMode.Persistent)
  4. Publisher confirms     → Broker acknowledges receipt to producer
  5. Consumer acknowledgment → Consumer confirms processing

All 5 together = messages won't be lost under any condition
```

---

## Dead Letter Queue (DLQ)

Messages that can't be processed go to a dead letter queue:

```csharp
// Declare queue with dead letter exchange
await _channel.QueueDeclareAsync(
    queue: "order-processing",
    durable: true,
    exclusive: false,
    autoDelete: false,
    arguments: new Dictionary<string, object?>
    {
        { "x-dead-letter-exchange", "orders-dlx" },
        { "x-dead-letter-routing-key", "order.failed" },
        { "x-message-ttl", 60000 }  // 60 second TTL
    });
```

```
Message lifecycle:
  1. Message published to "orders" exchange
  2. Routed to "order-processing" queue
  3. Consumer fails to process → BasicNack(requeue: false)
  4. Message moves to "orders-dlx" (dead letter exchange)
  5. Routed to "order-failed" queue
  6. Admin can inspect and reprocess failed messages
```

---

## AMQP vs HTTP vs gRPC

| Feature              | AMQP                    | HTTP (REST)            | gRPC                   |
|---------------------|-------------------------|------------------------|------------------------|
| Communication        | Async (fire-and-forget)| Sync (request-response)| Sync (request-response)|
| Coupling             | Loose (via broker)     | Tight (direct call)    | Tight (direct call)    |
| Delivery guarantee   | At-least-once          | Best effort            | Best effort            |
| Buffering            | Yes (queue)            | No                     | No                     |
| When consumer is down| Messages wait in queue | Request fails          | Request fails          |
| Best for             | Event-driven, async    | CRUD APIs, web         | Low-latency, streaming |

---

## Docker Setup

```yaml
services:
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"     # AMQP protocol
      - "15672:15672"   # Management UI
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
    volumes:
      - rabbitmq_data:/var/lib/rabbitmq

volumes:
  rabbitmq_data:
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| AMQP                       | Open protocol for async message queuing          |
| Producer                   | Sends messages to an exchange                    |
| Consumer                   | Reads messages from a queue                      |
| Exchange                   | Routes messages to queues based on rules         |
| Queue                      | Buffer storing messages until consumed           |
| Routing key                | Determines which queue receives the message      |
| Direct exchange            | Exact routing key match                          |
| Fanout exchange            | Broadcast to all bound queues                    |
| Topic exchange             | Pattern-based routing (*.logs.#)                 |
| Acknowledgment             | Consumer confirms successful processing         |
| Dead letter queue          | Captures unprocessable messages                  |
| MassTransit                | High-level .NET abstraction over AMQP            |
