# Message Queues (RabbitMQ, Azure Service Bus)

## What Are Message Queues?

A message queue is a **buffer that stores messages between a sender (producer) and receiver (consumer)**. The producer sends a message to the queue and moves on — the consumer processes it later. This decouples services and enables asynchronous communication.

```
Synchronous (HTTP):
  OrderService → HTTP POST → PaymentService → Wait for response → Continue
  Problem: If PaymentService is down, OrderService fails too

Asynchronous (Queue):
  OrderService → Publish "ProcessPayment" → Queue → Continue immediately
  PaymentService → Reads from queue → Processes payment (whenever ready)
  If PaymentService is down, messages wait in the queue
```

---

## Key Concepts

| Concept          | Description                                        |
|-----------------|----------------------------------------------------|
| Producer         | Sends messages to the queue                       |
| Consumer         | Reads and processes messages from the queue        |
| Queue            | Buffer that stores messages (FIFO)                |
| Exchange         | Routes messages to queues (RabbitMQ)              |
| Topic/Subject    | Named channel for pub/sub messaging               |
| Dead Letter Queue| Failed messages are moved here for investigation  |
| Acknowledgment   | Consumer confirms message was processed           |

```
Producer → Exchange → Queue → Consumer
              ↓
         Routing rules determine which queue
```

---

## RabbitMQ

### Setup with Docker

```yaml
# docker-compose.yml
services:
  rabbitmq:
    image: rabbitmq:3-management
    ports:
      - "5672:5672"      # AMQP protocol
      - "15672:15672"    # Management UI
    environment:
      RABBITMQ_DEFAULT_USER: guest
      RABBITMQ_DEFAULT_PASS: guest
```

Management UI: `http://localhost:15672`

### Install Package

```bash
dotnet add package RabbitMQ.Client
```

### Producer (Publish Messages)

```csharp
public interface IMessagePublisher
{
    Task PublishAsync<T>(string queueName, T message);
}

public class RabbitMqPublisher : IMessagePublisher, IDisposable
{
    private readonly IConnection _connection;
    private readonly IChannel _channel;

    public RabbitMqPublisher(IConfiguration config)
    {
        var factory = new ConnectionFactory
        {
            HostName = config["RabbitMQ:Host"] ?? "localhost",
            UserName = config["RabbitMQ:Username"] ?? "guest",
            Password = config["RabbitMQ:Password"] ?? "guest"
        };

        _connection = factory.CreateConnectionAsync().Result;
        _channel = _connection.CreateChannelAsync().Result;
    }

    public async Task PublishAsync<T>(string queueName, T message)
    {
        await _channel.QueueDeclareAsync(
            queue: queueName,
            durable: true,
            exclusive: false,
            autoDelete: false);

        var json = JsonSerializer.Serialize(message);
        var body = Encoding.UTF8.GetBytes(json);

        var properties = new BasicProperties
        {
            Persistent = true,   // Survive broker restart
            ContentType = "application/json"
        };

        await _channel.BasicPublishAsync(
            exchange: "",
            routingKey: queueName,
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
```

### Consumer (Process Messages)

```csharp
public class OrderCreatedConsumer : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly IConnection _connection;
    private readonly IChannel _channel;
    private readonly ILogger<OrderCreatedConsumer> _logger;

    public OrderCreatedConsumer(
        IConfiguration config,
        IServiceScopeFactory scopeFactory,
        ILogger<OrderCreatedConsumer> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;

        var factory = new ConnectionFactory
        {
            HostName = config["RabbitMQ:Host"] ?? "localhost"
        };

        _connection = factory.CreateConnectionAsync().Result;
        _channel = _connection.CreateChannelAsync().Result;

        _channel.QueueDeclareAsync(
            queue: "order-created",
            durable: true,
            exclusive: false,
            autoDelete: false).Wait();
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var consumer = new AsyncEventingBasicConsumer(_channel);

        consumer.ReceivedAsync += async (sender, args) =>
        {
            try
            {
                var json = Encoding.UTF8.GetString(args.Body.ToArray());
                var orderEvent = JsonSerializer.Deserialize<OrderCreatedEvent>(json)!;

                _logger.LogInformation("Processing order {OrderId}", orderEvent.OrderId);

                using var scope = _scopeFactory.CreateScope();
                var paymentService = scope.ServiceProvider
                    .GetRequiredService<IPaymentService>();

                await paymentService.ProcessPaymentAsync(orderEvent);

                // Acknowledge — message is removed from queue
                await _channel.BasicAckAsync(args.DeliveryTag, multiple: false);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Failed to process message");

                // Reject — message goes back to queue (or dead letter)
                await _channel.BasicNackAsync(
                    args.DeliveryTag, multiple: false, requeue: false);
            }
        };

        await _channel.BasicConsumeAsync(
            queue: "order-created",
            autoAck: false,           // Manual acknowledgment
            consumer: consumer);

        await Task.Delay(Timeout.Infinite, stoppingToken);
    }
}
```

---

## Using MassTransit (Recommended Abstraction)

MassTransit simplifies message queue integration:

```bash
dotnet add package MassTransit
dotnet add package MassTransit.RabbitMQ
```

### Configuration

```csharp
// Program.cs
builder.Services.AddMassTransit(x =>
{
    // Register consumers
    x.AddConsumer<OrderCreatedConsumer>();
    x.AddConsumer<PaymentProcessedConsumer>();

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

### Publish Events

```csharp
// Event contract (shared between services)
public record OrderCreatedEvent(
    Guid OrderId,
    string CustomerEmail,
    decimal TotalAmount,
    DateTime CreatedAt);

// Publishing
public class OrderService
{
    private readonly IPublishEndpoint _publishEndpoint;

    public OrderService(IPublishEndpoint publishEndpoint)
        => _publishEndpoint = publishEndpoint;

    public async Task<Order> CreateAsync(CreateOrderDto dto)
    {
        var order = new Order { /* ... */ };
        // Save order...

        // Publish event
        await _publishEndpoint.Publish(new OrderCreatedEvent(
            order.Id, order.CustomerEmail, order.TotalAmount, DateTime.UtcNow));

        return order;
    }
}
```

### Consume Events

```csharp
public class OrderCreatedConsumer : IConsumer<OrderCreatedEvent>
{
    private readonly IPaymentService _paymentService;
    private readonly ILogger<OrderCreatedConsumer> _logger;

    public OrderCreatedConsumer(
        IPaymentService paymentService,
        ILogger<OrderCreatedConsumer> logger)
    {
        _paymentService = paymentService;
        _logger = logger;
    }

    public async Task Consume(ConsumeContext<OrderCreatedEvent> context)
    {
        var message = context.Message;

        _logger.LogInformation("Processing payment for order {OrderId}", message.OrderId);

        await _paymentService.ProcessAsync(message.OrderId, message.TotalAmount);
    }
}
```

---

## Azure Service Bus

```bash
dotnet add package MassTransit.Azure.ServiceBus.Core
```

```csharp
builder.Services.AddMassTransit(x =>
{
    x.AddConsumer<OrderCreatedConsumer>();

    x.UsingAzureServiceBus((context, cfg) =>
    {
        cfg.Host(builder.Configuration["AzureServiceBus:ConnectionString"]);
        cfg.ConfigureEndpoints(context);
    });
});
```

---

## Patterns

| Pattern              | Description                                         |
|---------------------|-----------------------------------------------------|
| Publish/Subscribe    | One event, many consumers                          |
| Work Queue           | One message, one consumer (load distribution)      |
| Request/Reply        | Send message, wait for correlated reply            |
| Dead Letter Queue    | Failed messages stored for investigation           |
| Retry                | Retry failed messages with backoff                 |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Message queue              | Async communication buffer between services      |
| RabbitMQ                   | Open-source message broker (AMQP)                |
| Azure Service Bus          | Cloud-managed message broker                     |
| MassTransit                | .NET abstraction over message brokers            |
| Producer / Consumer        | Sends / processes messages                       |
| Publish / Subscribe        | One event triggers multiple consumers            |
| Acknowledgment             | Confirm message was processed successfully       |
| Dead letter queue           | Storage for failed/unprocessable messages        |
| Durable messages            | Survive broker restarts                          |
