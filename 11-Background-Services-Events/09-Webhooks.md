# Webhooks (Sending & Receiving)

## What Are Webhooks?

Webhooks are **HTTP callbacks** — when an event occurs in one system, it sends an HTTP POST request to a URL registered by another system. Instead of polling for changes, you get notified automatically.

```
Polling (Pull):
  Your App → "Any new payments?" → Stripe → "No"
  Your App → "Any new payments?" → Stripe → "No"
  Your App → "Any new payments?" → Stripe → "Yes!"
  Problem: Many wasted requests

Webhooks (Push):
  Stripe → Event happens → POST https://yourapp.com/api/webhooks/stripe
  Your App receives the data immediately
```

```
┌──────────┐    Event occurs    ┌──────────┐
│  Stripe   │ ────────────────→ │ Your API  │
│ (Source)  │   POST /webhook   │(Receiver) │
│           │   { event data }  │           │
└──────────┘                    └──────────┘
```

---

## Receiving Webhooks

### Basic Webhook Endpoint

```csharp
[ApiController]
[Route("api/webhooks")]
public class WebhooksController : ControllerBase
{
    private readonly ILogger<WebhooksController> _logger;

    public WebhooksController(ILogger<WebhooksController> logger)
        => _logger = logger;

    [HttpPost("stripe")]
    public async Task<IActionResult> StripeWebhook()
    {
        // Read raw body (needed for signature verification)
        using var reader = new StreamReader(Request.Body);
        var body = await reader.ReadToEndAsync();

        _logger.LogInformation("Received Stripe webhook: {Body}", body);

        var payload = JsonSerializer.Deserialize<StripeWebhookPayload>(body);

        switch (payload?.Type)
        {
            case "payment_intent.succeeded":
                await HandlePaymentSucceeded(payload);
                break;
            case "payment_intent.failed":
                await HandlePaymentFailed(payload);
                break;
            case "customer.subscription.created":
                await HandleSubscriptionCreated(payload);
                break;
            default:
                _logger.LogWarning("Unhandled webhook type: {Type}", payload?.Type);
                break;
        }

        // Always return 200 to acknowledge receipt
        return Ok();
    }

    private Task HandlePaymentSucceeded(StripeWebhookPayload payload)
    {
        // Update order status, send confirmation email, etc.
        return Task.CompletedTask;
    }

    private Task HandlePaymentFailed(StripeWebhookPayload payload)
    {
        // Notify customer, retry payment, etc.
        return Task.CompletedTask;
    }

    private Task HandleSubscriptionCreated(StripeWebhookPayload payload)
    {
        // Activate user's subscription
        return Task.CompletedTask;
    }
}

public class StripeWebhookPayload
{
    public string Type { get; set; } = string.Empty;
    public string Id { get; set; } = string.Empty;
    public JsonElement Data { get; set; }
    public DateTime Created { get; set; }
}
```

---

## Verifying Webhook Signatures

Always verify that the webhook actually came from the expected sender:

### Stripe Signature Verification

```csharp
[HttpPost("stripe")]
public async Task<IActionResult> StripeWebhook(
    [FromServices] IConfiguration config)
{
    var secret = config["Stripe:WebhookSecret"]!;

    using var reader = new StreamReader(Request.Body);
    var body = await reader.ReadToEndAsync();

    // Verify signature from Stripe header
    var signature = Request.Headers["Stripe-Signature"].FirstOrDefault();
    if (string.IsNullOrEmpty(signature))
        return BadRequest("Missing signature");

    if (!VerifyStripeSignature(body, signature, secret))
        return Unauthorized("Invalid signature");

    // Process the webhook...
    return Ok();
}

private bool VerifyStripeSignature(string payload, string header, string secret)
{
    // Parse the header: t=timestamp,v1=signature
    var parts = header.Split(',')
        .Select(p => p.Split('=', 2))
        .ToDictionary(p => p[0], p => p[1]);

    var timestamp = parts["t"];
    var expectedSignature = parts["v1"];

    // Compute HMAC
    var signedPayload = $"{timestamp}.{payload}";
    using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
    var hash = hmac.ComputeHash(Encoding.UTF8.GetBytes(signedPayload));
    var computedSignature = BitConverter.ToString(hash)
        .Replace("-", "").ToLowerInvariant();

    return CryptographicOperations.FixedTimeEquals(
        Encoding.UTF8.GetBytes(computedSignature),
        Encoding.UTF8.GetBytes(expectedSignature));
}
```

### Generic HMAC Signature Verification

```csharp
public class WebhookSignatureValidator
{
    public static bool Validate(string payload, string signature, string secret)
    {
        using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
        var hash = hmac.ComputeHash(Encoding.UTF8.GetBytes(payload));
        var computed = Convert.ToBase64String(hash);

        return CryptographicOperations.FixedTimeEquals(
            Encoding.UTF8.GetBytes(computed),
            Encoding.UTF8.GetBytes(signature));
    }
}
```

---

## Idempotency — Handle Duplicates

Webhook providers may send the same event multiple times. Your endpoint must be **idempotent**:

```csharp
[HttpPost("stripe")]
public async Task<IActionResult> StripeWebhook(
    [FromServices] AppDbContext context)
{
    using var reader = new StreamReader(Request.Body);
    var body = await reader.ReadToEndAsync();
    var payload = JsonSerializer.Deserialize<StripeWebhookPayload>(body)!;

    // Check if we've already processed this event
    var alreadyProcessed = await context.ProcessedWebhooks
        .AnyAsync(w => w.EventId == payload.Id);

    if (alreadyProcessed)
    {
        // Already handled — return 200 to stop retries
        return Ok();
    }

    // Process the event...
    await HandleEvent(payload);

    // Record that we've processed it
    context.ProcessedWebhooks.Add(new ProcessedWebhook
    {
        EventId = payload.Id,
        Type = payload.Type,
        ProcessedAt = DateTime.UtcNow
    });
    await context.SaveChangesAsync();

    return Ok();
}
```

---

## Sending Webhooks

### Webhook Registration Model

```csharp
public class WebhookSubscription
{
    public Guid Id { get; set; } = Guid.NewGuid();
    public string Url { get; set; } = string.Empty;          // Target URL
    public string Secret { get; set; } = string.Empty;       // Signing secret
    public string[] Events { get; set; } = [];               // Which events to send
    public bool IsActive { get; set; } = true;
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
}
```

### Webhook Sender Service

```csharp
public interface IWebhookSender
{
    Task SendAsync(string eventType, object payload);
}

public class WebhookSender : IWebhookSender
{
    private readonly AppDbContext _context;
    private readonly IHttpClientFactory _httpClientFactory;
    private readonly ILogger<WebhookSender> _logger;

    public WebhookSender(
        AppDbContext context,
        IHttpClientFactory httpClientFactory,
        ILogger<WebhookSender> logger)
    {
        _context = context;
        _httpClientFactory = httpClientFactory;
        _logger = logger;
    }

    public async Task SendAsync(string eventType, object payload)
    {
        // Find all active subscriptions for this event type
        var subscriptions = await _context.WebhookSubscriptions
            .Where(s => s.IsActive && s.Events.Contains(eventType))
            .ToListAsync();

        var tasks = subscriptions.Select(sub => SendToSubscriber(sub, eventType, payload));
        await Task.WhenAll(tasks);
    }

    private async Task SendToSubscriber(
        WebhookSubscription subscription, string eventType, object payload)
    {
        var webhookPayload = new
        {
            id = Guid.NewGuid().ToString(),
            type = eventType,
            timestamp = DateTime.UtcNow,
            data = payload
        };

        var json = JsonSerializer.Serialize(webhookPayload);

        // Sign the payload
        var signature = ComputeSignature(json, subscription.Secret);

        var client = _httpClientFactory.CreateClient();
        var request = new HttpRequestMessage(HttpMethod.Post, subscription.Url)
        {
            Content = new StringContent(json, Encoding.UTF8, "application/json")
        };
        request.Headers.Add("X-Webhook-Signature", signature);
        request.Headers.Add("X-Webhook-Event", eventType);

        try
        {
            var response = await client.SendAsync(request);

            if (!response.IsSuccessStatusCode)
            {
                _logger.LogWarning(
                    "Webhook delivery failed to {Url}: {Status}",
                    subscription.Url, response.StatusCode);
            }
        }
        catch (Exception ex)
        {
            _logger.LogError(ex,
                "Webhook delivery error to {Url}", subscription.Url);
        }
    }

    private static string ComputeSignature(string payload, string secret)
    {
        using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
        var hash = hmac.ComputeHash(Encoding.UTF8.GetBytes(payload));
        return Convert.ToBase64String(hash);
    }
}
```

### Using the Webhook Sender

```csharp
public class OrderService
{
    private readonly AppDbContext _context;
    private readonly IWebhookSender _webhookSender;

    public OrderService(AppDbContext context, IWebhookSender webhookSender)
    {
        _context = context;
        _webhookSender = webhookSender;
    }

    public async Task<Order> CreateAsync(CreateOrderDto dto)
    {
        var order = new Order { /* ... */ };
        _context.Orders.Add(order);
        await _context.SaveChangesAsync();

        // Send webhook to all subscribers
        await _webhookSender.SendAsync("order.created", new
        {
            orderId = order.Id,
            customerEmail = order.CustomerEmail,
            totalAmount = order.TotalAmount
        });

        return order;
    }
}
```

---

## Retry Logic for Sending

```csharp
public class WebhookSenderWithRetry : IWebhookSender
{
    private static readonly TimeSpan[] RetryDelays =
    [
        TimeSpan.FromSeconds(5),
        TimeSpan.FromSeconds(30),
        TimeSpan.FromMinutes(5),
        TimeSpan.FromMinutes(30),
        TimeSpan.FromHours(1)
    ];

    private async Task SendWithRetryAsync(
        WebhookSubscription subscription,
        string json,
        string signature)
    {
        var client = _httpClientFactory.CreateClient();

        for (int attempt = 0; attempt <= RetryDelays.Length; attempt++)
        {
            try
            {
                var request = new HttpRequestMessage(HttpMethod.Post, subscription.Url)
                {
                    Content = new StringContent(json, Encoding.UTF8, "application/json")
                };
                request.Headers.Add("X-Webhook-Signature", signature);

                var response = await client.SendAsync(request);

                if (response.IsSuccessStatusCode)
                    return;  // Success

                if (response.StatusCode == System.Net.HttpStatusCode.Gone)
                {
                    // Subscriber no longer exists — deactivate
                    subscription.IsActive = false;
                    return;
                }
            }
            catch (Exception ex)
            {
                _logger.LogWarning(ex,
                    "Webhook attempt {Attempt} failed for {Url}",
                    attempt + 1, subscription.Url);
            }

            if (attempt < RetryDelays.Length)
                await Task.Delay(RetryDelays[attempt]);
        }

        _logger.LogError(
            "Webhook delivery permanently failed for {Url} after {Attempts} attempts",
            subscription.Url, RetryDelays.Length + 1);
    }
}
```

---

## Webhook Registration API

```csharp
[Authorize]
[ApiController]
[Route("api/[controller]")]
public class WebhookSubscriptionsController : ControllerBase
{
    private readonly AppDbContext _context;

    public WebhookSubscriptionsController(AppDbContext context)
        => _context = context;

    [HttpPost]
    public async Task<IActionResult> Subscribe(CreateWebhookDto dto)
    {
        var subscription = new WebhookSubscription
        {
            Url = dto.Url,
            Events = dto.Events,
            Secret = Convert.ToBase64String(RandomNumberGenerator.GetBytes(32))
        };

        _context.WebhookSubscriptions.Add(subscription);
        await _context.SaveChangesAsync();

        return Ok(new
        {
            subscription.Id,
            subscription.Url,
            subscription.Events,
            subscription.Secret  // Show once — subscriber stores this
        });
    }

    [HttpDelete("{id}")]
    public async Task<IActionResult> Unsubscribe(Guid id)
    {
        var sub = await _context.WebhookSubscriptions.FindAsync(id);
        if (sub is null) return NotFound();

        _context.WebhookSubscriptions.Remove(sub);
        await _context.SaveChangesAsync();
        return NoContent();
    }
}
```

---

## Security Best Practices

```
Receiving Webhooks:
  ✓ Always verify signatures (HMAC-SHA256)
  ✓ Use HTTPS endpoints only
  ✓ Handle duplicate events (idempotency)
  ✓ Return 200 quickly, process asynchronously
  ✓ Validate payload structure before processing
  ✗ Don't trust the payload blindly — verify with the source API

Sending Webhooks:
  ✓ Sign payloads with HMAC
  ✓ Implement retry with exponential backoff
  ✓ Set reasonable timeouts (5-10 seconds)
  ✓ Log delivery attempts and failures
  ✓ Allow subscribers to verify endpoint ownership
  ✓ Deactivate subscriptions after repeated failures
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Webhook                    | HTTP callback triggered by an event              |
| Receiving                  | Expose POST endpoint, process incoming events    |
| Sending                    | POST to subscriber URLs when events occur        |
| Signature verification     | HMAC-SHA256 to prove authenticity                |
| Idempotency                | Handle duplicate deliveries safely               |
| Retry with backoff         | Retry failed deliveries with increasing delays   |
| Subscription model         | Let consumers register their webhook URLs        |
| Return 200 quickly         | Acknowledge receipt, process in background       |
