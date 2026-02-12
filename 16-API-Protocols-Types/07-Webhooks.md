# Webhooks

## What Are Webhooks?

Webhooks are **HTTP callbacks** — when an event occurs in one system, it sends an HTTP POST request to a URL you've registered. Instead of constantly polling for changes, the source system pushes notifications to you in real time.

```
Polling (you ask repeatedly):
  Your App → "Any new payments?" → Stripe → "No"
  Your App → "Any new payments?" → Stripe → "No"
  Your App → "Any new payments?" → Stripe → "Yes, here's the data"
  → Wastes API calls, delayed detection

Webhook (they tell you):
  Payment happens → Stripe → POST http://myapp.com/webhooks/stripe
  → Instant notification, no wasted calls
```

```
┌──────────┐    Event occurs    ┌──────────────┐
│  Stripe   │ ─────────────────→│  Your App     │
│  (Source)  │  POST /webhooks   │  (Receiver)   │
│           │  { event data }   │               │
└──────────┘                    └──────────────┘

Your app registered: "Send payment events to https://myapp.com/webhooks/stripe"
```

---

## Receiving Webhooks

### Basic Webhook Endpoint

```csharp
[ApiController]
[Route("webhooks")]
public class WebhooksController : ControllerBase
{
    private readonly ILogger<WebhooksController> _logger;

    public WebhooksController(ILogger<WebhooksController> logger)
        => _logger = logger;

    [HttpPost("stripe")]
    public async Task<IActionResult> HandleStripeWebhook()
    {
        // Read raw body (needed for signature verification)
        using var reader = new StreamReader(Request.Body);
        var payload = await reader.ReadToEndAsync();

        // Verify signature
        var signature = Request.Headers["Stripe-Signature"].ToString();
        if (!VerifyStripeSignature(payload, signature))
            return Unauthorized();

        // Parse event
        var webhookEvent = JsonSerializer.Deserialize<StripeWebhookEvent>(payload);

        switch (webhookEvent?.Type)
        {
            case "payment_intent.succeeded":
                await HandlePaymentSucceeded(webhookEvent.Data);
                break;

            case "payment_intent.payment_failed":
                await HandlePaymentFailed(webhookEvent.Data);
                break;

            case "customer.subscription.deleted":
                await HandleSubscriptionCancelled(webhookEvent.Data);
                break;

            default:
                _logger.LogInformation("Unhandled webhook type: {Type}", webhookEvent?.Type);
                break;
        }

        // Always return 200 quickly — process async if needed
        return Ok();
    }
}
```

---

## Signature Verification

Webhooks come from external systems — you must verify they're authentic:

### HMAC-SHA256 Verification

```csharp
public static class WebhookVerification
{
    public static bool VerifySignature(
        string payload,
        string signature,
        string secret)
    {
        using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
        var computedHash = hmac.ComputeHash(Encoding.UTF8.GetBytes(payload));
        var computedSignature = Convert.ToHexString(computedHash).ToLower();

        return CryptographicOperations.FixedTimeEquals(
            Encoding.UTF8.GetBytes(computedSignature),
            Encoding.UTF8.GetBytes(signature));
    }
}
```

```csharp
// Stripe-specific signature verification
private bool VerifyStripeSignature(string payload, string signatureHeader)
{
    var secret = _configuration["Stripe:WebhookSecret"]!;

    // Stripe signature format: t=timestamp,v1=signature
    var parts = signatureHeader.Split(',')
        .Select(p => p.Split('='))
        .ToDictionary(p => p[0], p => p[1]);

    var timestamp = parts["t"];
    var expectedSignature = parts["v1"];

    var signedPayload = $"{timestamp}.{payload}";

    using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
    var hash = hmac.ComputeHash(Encoding.UTF8.GetBytes(signedPayload));
    var computedSignature = Convert.ToHexString(hash).ToLower();

    return CryptographicOperations.FixedTimeEquals(
        Encoding.UTF8.GetBytes(computedSignature),
        Encoding.UTF8.GetBytes(expectedSignature));
}
```

```
Why verify signatures?
  Without verification:
    Anyone can POST to /webhooks/stripe with fake data
    → Attacker sends "payment succeeded" → you ship product for free

  With verification:
    Only Stripe knows the webhook secret
    → Signature proves the request genuinely came from Stripe
```

---

## Idempotency

Webhook providers may send the same event multiple times (retries). Handle this:

```csharp
[HttpPost("stripe")]
public async Task<IActionResult> HandleStripeWebhook(
    [FromServices] AppDbContext db)
{
    using var reader = new StreamReader(Request.Body);
    var payload = await reader.ReadToEndAsync();

    var webhookEvent = JsonSerializer.Deserialize<StripeWebhookEvent>(payload);
    var eventId = webhookEvent!.Id;

    // Check if already processed
    var alreadyProcessed = await db.ProcessedWebhooks
        .AnyAsync(w => w.EventId == eventId);

    if (alreadyProcessed)
        return Ok();  // Already handled — skip

    // Process the event
    await ProcessEventAsync(webhookEvent);

    // Record as processed
    db.ProcessedWebhooks.Add(new ProcessedWebhook
    {
        EventId = eventId,
        ProcessedAt = DateTime.UtcNow
    });
    await db.SaveChangesAsync();

    return Ok();
}
```

---

## Sending Webhooks (Your API as Source)

### Webhook Registration

```csharp
public class WebhookSubscription
{
    public Guid Id { get; set; }
    public string Url { get; set; } = default!;
    public string Secret { get; set; } = default!;
    public List<string> Events { get; set; } = [];  // ["order.created", "order.shipped"]
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; }
}
```

```csharp
[ApiController]
[Route("api/webhook-subscriptions")]
[Authorize]
public class WebhookSubscriptionsController : ControllerBase
{
    private readonly AppDbContext _db;

    public WebhookSubscriptionsController(AppDbContext db) => _db = db;

    [HttpPost]
    public async Task<ActionResult<WebhookSubscription>> Subscribe(
        CreateWebhookDto dto)
    {
        var subscription = new WebhookSubscription
        {
            Id = Guid.NewGuid(),
            Url = dto.Url,
            Secret = Convert.ToHexString(RandomNumberGenerator.GetBytes(32)),
            Events = dto.Events,
            IsActive = true,
            CreatedAt = DateTime.UtcNow
        };

        _db.WebhookSubscriptions.Add(subscription);
        await _db.SaveChangesAsync();

        return CreatedAtAction(nameof(GetById),
            new { id = subscription.Id }, subscription);
    }
}
```

### Webhook Dispatcher

```csharp
public class WebhookDispatcher
{
    private readonly AppDbContext _db;
    private readonly HttpClient _httpClient;
    private readonly ILogger<WebhookDispatcher> _logger;

    public WebhookDispatcher(
        AppDbContext db,
        HttpClient httpClient,
        ILogger<WebhookDispatcher> logger)
    {
        _db = db;
        _httpClient = httpClient;
        _logger = logger;
    }

    public async Task DispatchAsync<T>(string eventType, T payload)
    {
        var subscriptions = await _db.WebhookSubscriptions
            .Where(s => s.IsActive && s.Events.Contains(eventType))
            .ToListAsync();

        foreach (var subscription in subscriptions)
        {
            await SendWebhookAsync(subscription, eventType, payload);
        }
    }

    private async Task SendWebhookAsync<T>(
        WebhookSubscription subscription,
        string eventType,
        T payload)
    {
        var body = JsonSerializer.Serialize(new
        {
            Id = Guid.NewGuid(),
            Type = eventType,
            Timestamp = DateTime.UtcNow,
            Data = payload
        });

        // Sign the payload
        using var hmac = new HMACSHA256(
            Encoding.UTF8.GetBytes(subscription.Secret));
        var signature = Convert.ToHexString(
            hmac.ComputeHash(Encoding.UTF8.GetBytes(body))).ToLower();

        var request = new HttpRequestMessage(HttpMethod.Post, subscription.Url)
        {
            Content = new StringContent(body, Encoding.UTF8, "application/json")
        };
        request.Headers.Add("X-Webhook-Signature", signature);
        request.Headers.Add("X-Webhook-Event", eventType);

        try
        {
            var response = await _httpClient.SendAsync(request);

            if (!response.IsSuccessStatusCode)
                _logger.LogWarning("Webhook to {Url} returned {Status}",
                    subscription.Url, response.StatusCode);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Webhook delivery failed to {Url}",
                subscription.Url);
            // Queue for retry...
        }
    }
}
```

### Usage

```csharp
public class OrderService
{
    private readonly AppDbContext _db;
    private readonly WebhookDispatcher _webhooks;

    public OrderService(AppDbContext db, WebhookDispatcher webhooks)
    {
        _db = db;
        _webhooks = webhooks;
    }

    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        var order = new Order { /* ... */ };
        _db.Orders.Add(order);
        await _db.SaveChangesAsync();

        // Dispatch webhook to all subscribers of "order.created"
        await _webhooks.DispatchAsync("order.created", new
        {
            OrderId = order.Id,
            CustomerId = order.CustomerId,
            Total = order.TotalAmount
        });

        return order;
    }
}
```

---

## Retry with Exponential Backoff

```csharp
public class WebhookRetryService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public WebhookRetryService(IServiceScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            using var scope = _scopeFactory.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();

            var failedDeliveries = await db.WebhookDeliveries
                .Where(d => !d.Succeeded && d.RetryCount < 5
                    && d.NextRetryAt <= DateTime.UtcNow)
                .ToListAsync(stoppingToken);

            foreach (var delivery in failedDeliveries)
            {
                var success = await TrySendAsync(delivery);

                if (success)
                {
                    delivery.Succeeded = true;
                }
                else
                {
                    delivery.RetryCount++;
                    // Exponential backoff: 1m, 5m, 25m, 2h, 10h
                    delivery.NextRetryAt = DateTime.UtcNow.AddMinutes(
                        Math.Pow(5, delivery.RetryCount));
                }
            }

            await db.SaveChangesAsync(stoppingToken);
            await Task.Delay(TimeSpan.FromMinutes(1), stoppingToken);
        }
    }
}
```

---

## Webhook vs Other Patterns

| Feature              | Webhook              | Polling               | WebSocket            |
|---------------------|----------------------|-----------------------|----------------------|
| Direction            | Server → Your App   | Your App → Server    | Bidirectional        |
| Trigger              | Event-driven         | Timer-driven         | Persistent connection|
| Latency              | Near real-time       | Depends on interval  | Real-time            |
| Complexity           | Moderate             | Simple               | Complex              |
| Connection           | No persistent conn   | No persistent conn   | Persistent           |
| Reliability          | Retries needed       | Always gets latest   | Connection drops     |
| Best for             | Event notifications  | Checking status      | Live data streams    |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Webhook                    | HTTP callback triggered by an event              |
| Signature verification     | HMAC-SHA256 proves the request is authentic       |
| Idempotency                | Handle duplicate webhook deliveries safely       |
| Webhook subscription       | Register URL + events to receive notifications   |
| Webhook dispatcher         | Send webhooks to all subscribers of an event     |
| Retry with backoff         | Retry failed deliveries with exponential delay   |
| Return 200 quickly         | Acknowledge receipt, process asynchronously      |
| Event types                | "order.created", "payment.succeeded", etc.       |
| Secret key                 | Shared secret for HMAC signature generation      |
| Processed webhook table    | Track processed event IDs for idempotency        |
