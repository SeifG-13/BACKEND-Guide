# Worker Services

## What Is a Worker Service?

A Worker Service is a .NET project template designed for **long-running background processes** that don't serve HTTP requests. Think of it as a console app with built-in DI, configuration, logging, and lifecycle management.

```
Web API:        Handles HTTP requests + optional background tasks
Worker Service: Only background tasks, no HTTP (runs as a service/daemon)
```

---

## When to Use Worker Services

| Use Case                              | Example                                    |
|--------------------------------------|--------------------------------------------|
| Message queue consumer                | Process RabbitMQ / Azure Service Bus msgs  |
| Scheduled jobs                        | Nightly data sync, report generation       |
| File processing                       | Watch folder → process files               |
| Data pipeline                         | ETL (Extract-Transform-Load)               |
| Windows Service / Linux daemon        | Long-running system service                |
| IoT data ingestion                    | Receive and store sensor data              |

---

## Creating a Worker Service

```bash
dotnet new worker -n MyWorkerService
```

### Project Structure

```
MyWorkerService/
├── Program.cs           ← Host configuration
├── Worker.cs            ← Your background logic
├── appsettings.json     ← Configuration
└── MyWorkerService.csproj
```

### Program.cs

```csharp
var builder = Host.CreateApplicationBuilder(args);

// Add services
builder.Services.AddHostedService<Worker>();

// Add your dependencies
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
builder.Services.AddScoped<IOrderProcessor, OrderProcessor>();
builder.Services.AddScoped<IEmailService, SmtpEmailService>();

// Build and run
var host = builder.Build();
host.Run();
```

### Worker.cs

```csharp
public class Worker : BackgroundService
{
    private readonly ILogger<Worker> _logger;
    private readonly IServiceScopeFactory _scopeFactory;

    public Worker(ILogger<Worker> logger, IServiceScopeFactory scopeFactory)
    {
        _logger = logger;
        _scopeFactory = scopeFactory;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Worker started at {Time}", DateTimeOffset.Now);

        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                using var scope = _scopeFactory.CreateScope();
                var processor = scope.ServiceProvider
                    .GetRequiredService<IOrderProcessor>();

                await processor.ProcessPendingOrdersAsync(stoppingToken);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error processing orders");
            }

            await Task.Delay(TimeSpan.FromSeconds(10), stoppingToken);
        }

        _logger.LogInformation("Worker stopped at {Time}", DateTimeOffset.Now);
    }
}
```

---

## Multiple Workers in One Service

```csharp
// Program.cs
builder.Services.AddHostedService<OrderProcessingWorker>();
builder.Services.AddHostedService<EmailSendingWorker>();
builder.Services.AddHostedService<DataSyncWorker>();
```

```csharp
public class EmailSendingWorker : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<EmailSendingWorker> _logger;

    public EmailSendingWorker(
        IServiceScopeFactory scopeFactory,
        ILogger<EmailSendingWorker> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(5));

        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            using var scope = _scopeFactory.CreateScope();
            var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();

            var pendingEmails = await context.EmailQueue
                .Where(e => !e.SentAt.HasValue && e.RetryCount < 3)
                .OrderBy(e => e.CreatedAt)
                .Take(10)
                .ToListAsync(stoppingToken);

            foreach (var email in pendingEmails)
            {
                try
                {
                    var emailService = scope.ServiceProvider
                        .GetRequiredService<IEmailService>();
                    await emailService.SendAsync(email.To, email.Subject, email.Body);
                    email.SentAt = DateTime.UtcNow;
                }
                catch (Exception ex)
                {
                    email.RetryCount++;
                    email.LastError = ex.Message;
                    _logger.LogError(ex, "Failed to send email {Id}", email.Id);
                }
            }

            await context.SaveChangesAsync(stoppingToken);
        }
    }
}
```

---

## Message Queue Consumer Worker

```csharp
public class RabbitMqConsumerWorker : BackgroundService
{
    private readonly ILogger<RabbitMqConsumerWorker> _logger;
    private readonly IServiceScopeFactory _scopeFactory;
    private IConnection? _connection;
    private IChannel? _channel;

    public RabbitMqConsumerWorker(
        ILogger<RabbitMqConsumerWorker> logger,
        IServiceScopeFactory scopeFactory)
    {
        _logger = logger;
        _scopeFactory = scopeFactory;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var factory = new ConnectionFactory { HostName = "localhost" };
        _connection = await factory.CreateConnectionAsync(stoppingToken);
        _channel = await _connection.CreateChannelAsync(cancellationToken: stoppingToken);

        await _channel.QueueDeclareAsync(
            queue: "orders",
            durable: true,
            exclusive: false,
            autoDelete: false,
            cancellationToken: stoppingToken);

        var consumer = new AsyncEventingBasicConsumer(_channel);
        consumer.ReceivedAsync += async (_, ea) =>
        {
            var body = Encoding.UTF8.GetString(ea.Body.ToArray());
            _logger.LogInformation("Received message: {Message}", body);

            try
            {
                using var scope = _scopeFactory.CreateScope();
                var processor = scope.ServiceProvider
                    .GetRequiredService<IOrderProcessor>();

                var order = JsonSerializer.Deserialize<OrderMessage>(body)!;
                await processor.ProcessAsync(order);

                await _channel.BasicAckAsync(ea.DeliveryTag, false);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Error processing message");
                await _channel.BasicNackAsync(ea.DeliveryTag, false, requeue: true);
            }
        };

        await _channel.BasicConsumeAsync("orders", autoAck: false,
            consumer: consumer, cancellationToken: stoppingToken);

        // Keep alive until cancellation
        await Task.Delay(Timeout.Infinite, stoppingToken);
    }

    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        _channel?.Dispose();
        _connection?.Dispose();
        await base.StopAsync(cancellationToken);
    }
}
```

---

## Running as a Windows Service

```bash
dotnet add package Microsoft.Extensions.Hosting.WindowsServices
```

```csharp
// Program.cs
var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddWindowsService(options =>
{
    options.ServiceName = "My Order Processor";
});

builder.Services.AddHostedService<Worker>();
var host = builder.Build();
host.Run();
```

```bash
# Publish
dotnet publish -c Release -o ./publish

# Install as Windows Service
sc create "MyOrderProcessor" binPath="C:\path\to\publish\MyWorkerService.exe"
sc start MyOrderProcessor
```

---

## Running as a Linux Systemd Service

```bash
dotnet add package Microsoft.Extensions.Hosting.Systemd
```

```csharp
var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddSystemd();    // Enable systemd integration

builder.Services.AddHostedService<Worker>();
var host = builder.Build();
host.Run();
```

```ini
# /etc/systemd/system/myworker.service
[Unit]
Description=My Order Processor
After=network.target

[Service]
Type=notify
ExecStart=/usr/bin/dotnet /opt/myworker/MyWorkerService.dll
WorkingDirectory=/opt/myworker
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable myworker
sudo systemctl start myworker
sudo systemctl status myworker
```

---

## Summary

| Concept                  | Description                                     |
|-------------------------|-------------------------------------------------|
| Worker Service           | Project template for background-only apps      |
| `Host.CreateApplicationBuilder` | Configures DI, config, logging (no HTTP)|
| Multiple workers         | Register multiple `AddHostedService<T>()`      |
| Queue consumer           | Process messages from RabbitMQ, Azure Bus, etc.|
| Windows Service          | `AddWindowsService()` + `sc create`            |
| Linux daemon             | `AddSystemd()` + systemd unit file             |
| No HTTP server           | Lighter than Web API for background-only work  |
