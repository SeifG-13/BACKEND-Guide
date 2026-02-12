# Server-Sent Events (SSE)

## What Are Server-Sent Events?

SSE is a **one-way, server-to-client** push technology over standard HTTP. The server holds an HTTP connection open and sends events as they happen. It's simpler than WebSockets and works through firewalls and proxies without issues.

```
WebSocket:  Client ←→ Server (bidirectional)
SSE:        Client ←── Server (server pushes only)
```

---

## When to Use SSE

| Use SSE When...                            | Use WebSocket/SignalR When...          |
|-------------------------------------------|----------------------------------------|
| Server → client only (notifications)      | Need bidirectional communication       |
| Live feeds, dashboards, progress updates  | Chat, collaborative editing            |
| Simplicity is preferred                    | Need complex features (groups, etc.)  |
| Need auto-reconnect (built-in)            | Need binary data support              |
| Working through restrictive firewalls     | Need lowest possible latency           |

---

## Basic SSE Endpoint

### Minimal API

```csharp
app.MapGet("/api/events", async (HttpContext context, CancellationToken ct) =>
{
    // Set SSE headers
    context.Response.Headers.Append("Content-Type", "text/event-stream");
    context.Response.Headers.Append("Cache-Control", "no-cache");
    context.Response.Headers.Append("Connection", "keep-alive");

    // Send events in a loop
    var counter = 0;
    while (!ct.IsCancellationRequested)
    {
        counter++;
        var data = JsonSerializer.Serialize(new
        {
            id = counter,
            message = $"Event #{counter}",
            timestamp = DateTime.UtcNow
        });

        // SSE format: "data: {json}\n\n"
        await context.Response.WriteAsync($"data: {data}\n\n", ct);
        await context.Response.Body.FlushAsync(ct);

        await Task.Delay(TimeSpan.FromSeconds(3), ct);
    }
});
```

### Controller-Based

```csharp
[ApiController]
[Route("api/[controller]")]
public class EventsController : ControllerBase
{
    [HttpGet("stream")]
    public async Task Stream(CancellationToken ct)
    {
        Response.Headers.Append("Content-Type", "text/event-stream");
        Response.Headers.Append("Cache-Control", "no-cache");
        Response.Headers.Append("Connection", "keep-alive");

        var counter = 0;
        while (!ct.IsCancellationRequested)
        {
            counter++;

            // Named event
            await Response.WriteAsync($"event: heartbeat\n", ct);
            await Response.WriteAsync($"id: {counter}\n", ct);
            await Response.WriteAsync($"data: {{\"time\":\"{DateTime.UtcNow:O}\"}}\n\n", ct);
            await Response.Body.FlushAsync(ct);

            await Task.Delay(5000, ct);
        }
    }
}
```

---

## SSE Format

```
Each event consists of fields followed by a blank line:

data: Simple text message\n\n

data: {"json": "data"}\n\n

event: customEvent\n
data: {"type": "notification"}\n\n

id: 42\n
event: message\n
data: {"user": "John", "text": "Hello"}\n\n

retry: 5000\n\n

Fields:
  data:    → The event payload (required)
  event:   → Event type name (optional, default is "message")
  id:      → Event ID for reconnection (optional)
  retry:   → Reconnection delay in ms (optional)
  \n\n     → Blank line marks end of event
```

---

## Real-World: Notification Stream

```csharp
public class NotificationService
{
    // Channel for broadcasting notifications
    private readonly Channel<NotificationEvent> _channel =
        Channel.CreateUnbounded<NotificationEvent>();

    public ChannelReader<NotificationEvent> Reader => _channel.Reader;

    public async Task PublishAsync(NotificationEvent notification)
    {
        await _channel.Writer.WriteAsync(notification);
    }
}

public record NotificationEvent(
    string UserId,
    string Type,       // "order", "message", "alert"
    string Title,
    string Message,
    DateTime Timestamp);
```

```csharp
// Register as singleton
builder.Services.AddSingleton<NotificationService>();

// SSE endpoint — per-user notification stream
app.MapGet("/api/notifications/stream", async (
    HttpContext context,
    NotificationService notifications,
    CancellationToken ct) =>
{
    var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    if (userId is null)
    {
        context.Response.StatusCode = 401;
        return;
    }

    context.Response.Headers.Append("Content-Type", "text/event-stream");
    context.Response.Headers.Append("Cache-Control", "no-cache");

    var eventId = 0;
    await foreach (var notification in notifications.Reader.ReadAllAsync(ct))
    {
        // Only send events for this user
        if (notification.UserId != userId) continue;

        eventId++;
        var data = JsonSerializer.Serialize(notification);

        await context.Response.WriteAsync($"id: {eventId}\n", ct);
        await context.Response.WriteAsync($"event: {notification.Type}\n", ct);
        await context.Response.WriteAsync($"data: {data}\n\n", ct);
        await context.Response.Body.FlushAsync(ct);
    }
}).RequireAuthorization();

// Publish from controllers/services
app.MapPost("/api/orders", async (
    CreateOrderRequest request,
    IOrderService orderService,
    NotificationService notifications) =>
{
    var order = await orderService.CreateAsync(request);

    await notifications.PublishAsync(new NotificationEvent(
        order.UserId,
        "order",
        "Order Confirmed",
        $"Order #{order.Id} has been placed",
        DateTime.UtcNow));

    return Results.Created($"/api/orders/{order.Id}", order);
});
```

---

## Progress Updates with SSE

```csharp
app.MapPost("/api/import", async (
    HttpContext context,
    IFormFile file,
    CancellationToken ct) =>
{
    context.Response.Headers.Append("Content-Type", "text/event-stream");
    context.Response.Headers.Append("Cache-Control", "no-cache");

    var totalRows = CountRows(file);
    var processedRows = 0;

    await foreach (var row in ParseCsvAsync(file, ct))
    {
        await ProcessRowAsync(row);
        processedRows++;

        if (processedRows % 100 == 0 || processedRows == totalRows)
        {
            var progress = new
            {
                processed = processedRows,
                total = totalRows,
                percentage = (int)((double)processedRows / totalRows * 100)
            };

            await context.Response.WriteAsync($"event: progress\n", ct);
            await context.Response.WriteAsync(
                $"data: {JsonSerializer.Serialize(progress)}\n\n", ct);
            await context.Response.Body.FlushAsync(ct);
        }
    }

    // Final event
    await context.Response.WriteAsync("event: complete\n", ct);
    await context.Response.WriteAsync(
        $"data: {{\"message\":\"Import complete\",\"totalRows\":{totalRows}}}\n\n", ct);
    await context.Response.Body.FlushAsync(ct);
});
```

---

## JavaScript Client

```javascript
// Basic EventSource (auto-reconnects!)
const eventSource = new EventSource("/api/notifications/stream");

// Default "message" event
eventSource.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log("Message:", data);
};

// Named events
eventSource.addEventListener("order", (event) => {
    const data = JSON.parse(event.data);
    console.log("Order event:", data);
    showNotification(data.title, data.message);
});

eventSource.addEventListener("alert", (event) => {
    const data = JSON.parse(event.data);
    console.log("Alert:", data);
});

// Connection events
eventSource.onopen = () => console.log("SSE connected");
eventSource.onerror = (error) => {
    console.error("SSE error:", error);
    // EventSource auto-reconnects!
};

// Close connection
eventSource.close();
```

### With Authentication (Token)

```javascript
// EventSource doesn't support custom headers
// Option 1: Token in query string
const eventSource = new EventSource(
    `/api/notifications/stream?access_token=${token}`
);

// Option 2: Use fetch API with ReadableStream
async function connectSSE() {
    const response = await fetch("/api/notifications/stream", {
        headers: { "Authorization": `Bearer ${token}` }
    });

    const reader = response.body.getReader();
    const decoder = new TextDecoder();

    while (true) {
        const { done, value } = await reader.read();
        if (done) break;

        const text = decoder.decode(value);
        // Parse SSE format manually
        const lines = text.split("\n");
        for (const line of lines) {
            if (line.startsWith("data: ")) {
                const data = JSON.parse(line.substring(6));
                handleEvent(data);
            }
        }
    }
}
```

---

## SSE vs WebSocket vs SignalR

| Feature                  | SSE               | WebSocket          | SignalR            |
|-------------------------|--------------------|--------------------|---------------------|
| Direction                | Server → Client   | Bidirectional      | Bidirectional       |
| Protocol                 | HTTP               | WS                 | WS + fallbacks     |
| Auto-reconnect           | Built-in          | Manual             | Built-in           |
| Event IDs/resume         | Built-in          | Manual             | Manual             |
| Binary data              | No (text only)    | Yes                | Yes                |
| Browser support          | All modern        | All modern         | All modern         |
| Firewall friendly        | Yes (plain HTTP)  | Sometimes blocked  | Auto-fallback      |
| Max connections/domain   | 6 (HTTP/1.1)      | No limit           | No limit           |
| Complexity               | Very simple       | Medium             | Low-Medium         |

---

## Summary

| Concept                  | Description                                    |
|-------------------------|-------------------------------------------------|
| SSE                      | Server-to-client push over HTTP               |
| `text/event-stream`      | Required Content-Type header                  |
| `data:` field            | Event payload                                 |
| `event:` field           | Named event type                              |
| `id:` field              | Event ID for reconnection resume              |
| `retry:` field           | Client reconnection interval                  |
| Auto-reconnect           | Browser handles reconnection automatically    |
| `EventSource` API        | Built-in JavaScript API for SSE               |
| Best for                 | Notifications, feeds, progress, dashboards    |
| Limitation               | One-way only, text only, 6 conn limit (HTTP/1)|
