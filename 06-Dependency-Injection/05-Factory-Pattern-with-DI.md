# Factory Pattern with DI

## Why Use Factories with DI?

Sometimes you can't resolve a service at startup — you need to create it **at runtime** based on a condition, user input, or configuration. Factories bridge the gap between DI and runtime decisions.

```
Without Factory:
  if (type == "email") new EmailSender();      ← manual creation, no DI
  if (type == "sms") new SmsSender();

With Factory:
  var sender = _senderFactory.Create(type);    ← DI-aware, testable
```

---

## Simple Factory with DI

### The Problem

```csharp
// ❌ Hard-coded creation — services don't get their dependencies injected
public class NotificationController : ControllerBase
{
    [HttpPost]
    public IActionResult Send(string channel, string message)
    {
        INotificationSender sender = channel switch
        {
            "email" => new EmailSender(),       // What about EmailSender's dependencies?
            "sms" => new SmsSender(),            // SmsSender needs IConfiguration...
            "push" => new PushSender(),
            _ => throw new ArgumentException("Unknown channel")
        };

        sender.Send(message);
        return Ok();
    }
}
```

### The Solution: Factory Pattern

```csharp
// Define the interface
public interface INotificationSender
{
    Task SendAsync(string to, string message);
}

// Implementations with their own dependencies
public class EmailSender : INotificationSender
{
    private readonly ISmtpClient _smtp;
    public EmailSender(ISmtpClient smtp) => _smtp = smtp;

    public async Task SendAsync(string to, string message)
        => await _smtp.SendEmailAsync(to, "Notification", message);
}

public class SmsSender : INotificationSender
{
    private readonly ITwilioClient _twilio;
    public SmsSender(ITwilioClient twilio) => _twilio = twilio;

    public async Task SendAsync(string to, string message)
        => await _twilio.SendSmsAsync(to, message);
}

public class PushSender : INotificationSender
{
    private readonly IFirebaseClient _firebase;
    public PushSender(IFirebaseClient firebase) => _firebase = firebase;

    public async Task SendAsync(string to, string message)
        => await _firebase.SendPushAsync(to, message);
}
```

```csharp
// Factory interface
public interface INotificationSenderFactory
{
    INotificationSender Create(string channel);
}

// Factory implementation — uses IServiceProvider to resolve DI-managed services
public class NotificationSenderFactory : INotificationSenderFactory
{
    private readonly IServiceProvider _serviceProvider;

    public NotificationSenderFactory(IServiceProvider serviceProvider)
        => _serviceProvider = serviceProvider;

    public INotificationSender Create(string channel)
    {
        return channel.ToLower() switch
        {
            "email" => _serviceProvider.GetRequiredService<EmailSender>(),
            "sms" => _serviceProvider.GetRequiredService<SmsSender>(),
            "push" => _serviceProvider.GetRequiredService<PushSender>(),
            _ => throw new ArgumentException($"Unknown channel: {channel}")
        };
    }
}
```

```csharp
// Registration
builder.Services.AddScoped<EmailSender>();
builder.Services.AddScoped<SmsSender>();
builder.Services.AddScoped<PushSender>();
builder.Services.AddScoped<INotificationSenderFactory, NotificationSenderFactory>();

// Usage in controller
[ApiController]
[Route("api/[controller]")]
public class NotificationsController : ControllerBase
{
    private readonly INotificationSenderFactory _factory;

    public NotificationsController(INotificationSenderFactory factory)
        => _factory = factory;

    [HttpPost]
    public async Task<IActionResult> Send(SendNotificationRequest request)
    {
        var sender = _factory.Create(request.Channel);
        await sender.SendAsync(request.To, request.Message);
        return Ok();
    }
}
```

---

## Factory Using Func<T> Delegate

For simpler cases, register a `Func<T>` as a factory:

```csharp
// Register a factory delegate
builder.Services.AddScoped<IReportGenerator, PdfReportGenerator>();

builder.Services.AddScoped<Func<string, IReportGenerator>>(sp => format =>
{
    return format.ToLower() switch
    {
        "pdf" => sp.GetRequiredService<PdfReportGenerator>(),
        "excel" => sp.GetRequiredService<ExcelReportGenerator>(),
        "csv" => sp.GetRequiredService<CsvReportGenerator>(),
        _ => throw new ArgumentException($"Unknown format: {format}")
    };
});

// Register implementations
builder.Services.AddScoped<PdfReportGenerator>();
builder.Services.AddScoped<ExcelReportGenerator>();
builder.Services.AddScoped<CsvReportGenerator>();

// Usage
public class ReportService
{
    private readonly Func<string, IReportGenerator> _generatorFactory;

    public ReportService(Func<string, IReportGenerator> generatorFactory)
        => _generatorFactory = generatorFactory;

    public async Task<byte[]> GenerateAsync(string format, ReportData data)
    {
        var generator = _generatorFactory(format);
        return await generator.GenerateAsync(data);
    }
}
```

---

## Abstract Factory Pattern

When you need to create families of related objects:

```csharp
// Abstract factory — creates a family of related services
public interface IPaymentProcessorFactory
{
    IPaymentGateway CreateGateway();
    IRefundProcessor CreateRefundProcessor();
    IPaymentValidator CreateValidator();
}

// Stripe family
public class StripePaymentProcessorFactory : IPaymentProcessorFactory
{
    private readonly IServiceProvider _sp;
    public StripePaymentProcessorFactory(IServiceProvider sp) => _sp = sp;

    public IPaymentGateway CreateGateway()
        => _sp.GetRequiredService<StripeGateway>();

    public IRefundProcessor CreateRefundProcessor()
        => _sp.GetRequiredService<StripeRefundProcessor>();

    public IPaymentValidator CreateValidator()
        => _sp.GetRequiredService<StripeValidator>();
}

// PayPal family
public class PayPalPaymentProcessorFactory : IPaymentProcessorFactory
{
    private readonly IServiceProvider _sp;
    public PayPalPaymentProcessorFactory(IServiceProvider sp) => _sp = sp;

    public IPaymentGateway CreateGateway()
        => _sp.GetRequiredService<PayPalGateway>();

    public IRefundProcessor CreateRefundProcessor()
        => _sp.GetRequiredService<PayPalRefundProcessor>();

    public IPaymentValidator CreateValidator()
        => _sp.GetRequiredService<PayPalValidator>();
}

// Registration
builder.Services.AddScoped<StripeGateway>();
builder.Services.AddScoped<StripeRefundProcessor>();
builder.Services.AddScoped<StripeValidator>();
builder.Services.AddScoped<PayPalGateway>();
builder.Services.AddScoped<PayPalRefundProcessor>();
builder.Services.AddScoped<PayPalValidator>();

builder.Services.AddScoped<Func<string, IPaymentProcessorFactory>>(sp => provider =>
{
    return provider.ToLower() switch
    {
        "stripe" => new StripePaymentProcessorFactory(sp),
        "paypal" => new PayPalPaymentProcessorFactory(sp),
        _ => throw new ArgumentException($"Unknown provider: {provider}")
    };
});
```

---

## Factory with Configuration

Create services based on app settings:

```json
// appsettings.json
{
  "Storage": {
    "Provider": "azure",
    "AzureConnectionString": "DefaultEndpointsProtocol=...",
    "AwsRegion": "us-east-1"
  }
}
```

```csharp
public interface IFileStorage
{
    Task<string> UploadAsync(Stream file, string fileName);
    Task<Stream> DownloadAsync(string path);
}

public class LocalFileStorage : IFileStorage { /* ... */ }
public class AzureBlobStorage : IFileStorage { /* ... */ }
public class AwsS3Storage : IFileStorage { /* ... */ }

// Register the correct implementation based on config
builder.Services.AddScoped<IFileStorage>(sp =>
{
    var config = sp.GetRequiredService<IConfiguration>();
    var provider = config["Storage:Provider"];

    return provider?.ToLower() switch
    {
        "local" => ActivatorUtilities.CreateInstance<LocalFileStorage>(sp),
        "azure" => ActivatorUtilities.CreateInstance<AzureBlobStorage>(sp),
        "aws"   => ActivatorUtilities.CreateInstance<AwsS3Storage>(sp),
        _ => throw new InvalidOperationException($"Unknown storage provider: {provider}")
    };
});
```

### ActivatorUtilities

`ActivatorUtilities` creates instances while resolving their constructor dependencies from DI:

```csharp
// Creates an instance of MyService, injecting its constructor dependencies from sp
var service = ActivatorUtilities.CreateInstance<MyService>(sp);

// You can also pass additional parameters
var service = ActivatorUtilities.CreateInstance<MyService>(sp, "extraParam", 42);
```

---

## Strategy Pattern with DI (Dictionary-Based)

Register multiple strategies and select at runtime:

```csharp
public interface IDiscountStrategy
{
    string Name { get; }
    decimal CalculateDiscount(decimal price, int quantity);
}

public class PercentageDiscount : IDiscountStrategy
{
    public string Name => "percentage";
    public decimal CalculateDiscount(decimal price, int quantity)
        => price * 0.10m; // 10% off
}

public class BulkDiscount : IDiscountStrategy
{
    public string Name => "bulk";
    public decimal CalculateDiscount(decimal price, int quantity)
        => quantity >= 10 ? price * 0.20m : 0;
}

public class SeasonalDiscount : IDiscountStrategy
{
    public string Name => "seasonal";
    public decimal CalculateDiscount(decimal price, int quantity)
        => price * 0.15m;
}

// Register all strategies
builder.Services.AddScoped<IDiscountStrategy, PercentageDiscount>();
builder.Services.AddScoped<IDiscountStrategy, BulkDiscount>();
builder.Services.AddScoped<IDiscountStrategy, SeasonalDiscount>();

// Consumer picks the right strategy
public class PricingService
{
    private readonly Dictionary<string, IDiscountStrategy> _strategies;

    public PricingService(IEnumerable<IDiscountStrategy> strategies)
    {
        _strategies = strategies.ToDictionary(s => s.Name, s => s);
    }

    public decimal ApplyDiscount(string strategyName, decimal price, int quantity)
    {
        if (!_strategies.TryGetValue(strategyName, out var strategy))
            throw new ArgumentException($"Unknown strategy: {strategyName}");

        return price - strategy.CalculateDiscount(price, quantity);
    }
}
```

---

## Summary

| Pattern                | When to Use                                     |
|-----------------------|-------------------------------------------------|
| Simple Factory         | Choose implementation at runtime by key         |
| Func<T> delegate       | Lightweight factory for simple cases            |
| Abstract Factory       | Create families of related objects              |
| Config-based Factory   | Implementation depends on appsettings.json      |
| ActivatorUtilities     | Create DI-aware instances outside the container |
| Strategy + Dictionary  | Multiple algorithms, selected at runtime        |
| IServiceProvider       | Resolve services manually inside factories      |
