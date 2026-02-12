# Channels and Producer-Consumer Pattern

## What Are Channels?

`System.Threading.Channels` provides a **high-performance, thread-safe queue** for passing data between producers and consumers. It's the modern way to implement background processing in .NET.

```
Producer (Controller)              Consumer (BackgroundService)
     │                                    │
     ├── Write("send email") ──→ Channel ──→ Read() → Send email
     ├── Write("resize img") ──→ Channel ──→ Read() → Resize image
     └── Write("notify")    ──→ Channel ──→ Read() → Send notification
```

---

## Why Use Channels?

| Problem                            | Channel Solution                          |
|-----------------------------------|-------------------------------------------|
| Blocking the HTTP request         | Offload work to background consumer       |
| Thread-safe queue needed          | Built-in thread safety                    |
| Back-pressure control             | Bounded channels with configurable limits |
| Multiple producers/consumers      | Supports N producers and M consumers      |
| No external dependency            | Built into .NET (no RabbitMQ needed)      |

---

## Basic Channel Usage

### Unbounded Channel (No Limit)

```csharp
var channel = Channel.CreateUnbounded<string>();

// Producer
await channel.Writer.WriteAsync("Hello");
await channel.Writer.WriteAsync("World");
channel.Writer.Complete();  // Signal no more data

// Consumer
await foreach (var item in channel.Reader.ReadAllAsync())
{
    Console.WriteLine(item);  // "Hello", "World"
}
```

### Bounded Channel (With Limit)

```csharp
var channel = Channel.CreateBounded<string>(new BoundedChannelOptions(100)
{
    FullMode = BoundedChannelFullMode.Wait,          // Wait when full
    // FullMode = BoundedChannelFullMode.DropOldest,  // Drop oldest item
    // FullMode = BoundedChannelFullMode.DropNewest,  // Drop newest item
    // FullMode = BoundedChannelFullMode.DropWrite,   // Drop the write attempt
    SingleReader = false,
    SingleWriter = false,
});
```

---

## Real-World: Email Queue

### Define the Queue Service

```csharp
public record EmailMessage(
    string To,
    string Subject,
    string Body,
    string? Template = null);

public class EmailQueue
{
    private readonly Channel<EmailMessage> _channel;

    public EmailQueue(int capacity = 500)
    {
        _channel = Channel.CreateBounded<EmailMessage>(
            new BoundedChannelOptions(capacity)
            {
                FullMode = BoundedChannelFullMode.Wait
            });
    }

    public async Task EnqueueAsync(EmailMessage email, CancellationToken ct = default)
    {
        await _channel.Writer.WriteAsync(email, ct);
    }

    public IAsyncEnumerable<EmailMessage> DequeueAllAsync(CancellationToken ct)
    {
        return _channel.Reader.ReadAllAsync(ct);
    }

    public int Count => _channel.Reader.Count;
}
```

### Background Consumer

```csharp
public class EmailSenderService : BackgroundService
{
    private readonly EmailQueue _queue;
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<EmailSenderService> _logger;

    public EmailSenderService(
        EmailQueue queue,
        IServiceScopeFactory scopeFactory,
        ILogger<EmailSenderService> logger)
    {
        _queue = queue;
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Email sender service started");

        await foreach (var email in _queue.DequeueAllAsync(stoppingToken))
        {
            try
            {
                using var scope = _scopeFactory.CreateScope();
                var emailService = scope.ServiceProvider
                    .GetRequiredService<ISmtpEmailService>();

                await emailService.SendAsync(email.To, email.Subject, email.Body);
                _logger.LogInformation("Email sent to {To}", email.To);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Failed to send email to {To}", email.To);
                // TODO: retry logic or dead letter queue
            }
        }
    }
}
```

### Producer (Controller)

```csharp
// Register
builder.Services.AddSingleton<EmailQueue>();
builder.Services.AddHostedService<EmailSenderService>();

// Controller enqueues work
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IOrderService _orderService;
    private readonly EmailQueue _emailQueue;

    public OrdersController(IOrderService orderService, EmailQueue emailQueue)
    {
        _orderService = orderService;
        _emailQueue = emailQueue;
    }

    [HttpPost]
    public async Task<IActionResult> Create(CreateOrderRequest request)
    {
        var order = await _orderService.CreateAsync(request);

        // Don't wait for email — enqueue and respond immediately
        await _emailQueue.EnqueueAsync(new EmailMessage(
            To: request.Email,
            Subject: "Order Confirmation",
            Body: $"Your order #{order.Id} has been placed. Total: ${order.Total}"));

        return CreatedAtAction(nameof(GetById), new { id = order.Id }, order);
        // Response sent instantly — email sends in background
    }
}
```

---

## Generic Background Queue

Reusable for any work item:

```csharp
public interface IBackgroundQueue<T>
{
    Task EnqueueAsync(T item, CancellationToken ct = default);
    IAsyncEnumerable<T> DequeueAllAsync(CancellationToken ct);
}

public class BackgroundQueue<T> : IBackgroundQueue<T>
{
    private readonly Channel<T> _channel;

    public BackgroundQueue(int capacity = 100)
    {
        _channel = Channel.CreateBounded<T>(
            new BoundedChannelOptions(capacity)
            {
                FullMode = BoundedChannelFullMode.Wait
            });
    }

    public async Task EnqueueAsync(T item, CancellationToken ct = default)
        => await _channel.Writer.WriteAsync(item, ct);

    public IAsyncEnumerable<T> DequeueAllAsync(CancellationToken ct)
        => _channel.Reader.ReadAllAsync(ct);
}
```

```csharp
// Register for different work types
builder.Services.AddSingleton<IBackgroundQueue<EmailMessage>, BackgroundQueue<EmailMessage>>();
builder.Services.AddSingleton<IBackgroundQueue<ImageResizeJob>, BackgroundQueue<ImageResizeJob>>();
builder.Services.AddSingleton<IBackgroundQueue<WebhookPayload>, BackgroundQueue<WebhookPayload>>();

// Each gets its own background consumer
builder.Services.AddHostedService<EmailConsumer>();
builder.Services.AddHostedService<ImageResizeConsumer>();
builder.Services.AddHostedService<WebhookConsumer>();
```

---

## Multiple Consumers (Parallelism)

Process queue items with multiple concurrent workers:

```csharp
public class ParallelEmailConsumer : BackgroundService
{
    private readonly EmailQueue _queue;
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<ParallelEmailConsumer> _logger;
    private const int MaxConcurrency = 5;

    public ParallelEmailConsumer(
        EmailQueue queue,
        IServiceScopeFactory scopeFactory,
        ILogger<ParallelEmailConsumer> logger)
    {
        _queue = queue;
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var semaphore = new SemaphoreSlim(MaxConcurrency);

        await foreach (var email in _queue.DequeueAllAsync(stoppingToken))
        {
            await semaphore.WaitAsync(stoppingToken);

            _ = Task.Run(async () =>
            {
                try
                {
                    using var scope = _scopeFactory.CreateScope();
                    var sender = scope.ServiceProvider
                        .GetRequiredService<ISmtpEmailService>();
                    await sender.SendAsync(email.To, email.Subject, email.Body);
                }
                catch (Exception ex)
                {
                    _logger.LogError(ex, "Failed to send email to {To}", email.To);
                }
                finally
                {
                    semaphore.Release();
                }
            }, stoppingToken);
        }
    }
}
```

---

## Channel vs Other Queues

| Feature              | Channel<T>           | ConcurrentQueue<T>    | BlockingCollection<T> |
|---------------------|----------------------|------------------------|------------------------|
| Async support        | Full async/await    | No                     | No                     |
| Bounded              | Yes (configurable)  | No                     | Yes                    |
| Back-pressure        | Yes                 | No                     | Yes (blocks thread)    |
| IAsyncEnumerable     | Yes                 | No                     | No                     |
| Performance          | Highest             | High                   | Medium                 |
| .NET version         | .NET Core 3.0+      | .NET Framework+        | .NET Framework+        |

---

## Summary

| Concept                   | Description                                       |
|--------------------------|---------------------------------------------------|
| `Channel<T>`              | Thread-safe async queue                          |
| `Channel.CreateBounded`   | Queue with max capacity (back-pressure)          |
| `Channel.CreateUnbounded` | Unlimited queue (use carefully)                  |
| `Writer.WriteAsync()`     | Enqueue an item (producer)                       |
| `Reader.ReadAllAsync()`   | Consume all items as IAsyncEnumerable            |
| `FullMode.Wait`           | Producer waits when queue is full                |
| `FullMode.DropOldest`     | Drop oldest item when full                       |
| Producer-Consumer          | Controller produces → BackgroundService consumes|
| Multiple consumers         | SemaphoreSlim for concurrent processing         |
