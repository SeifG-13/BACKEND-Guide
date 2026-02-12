# Long Polling

## What Is Long Polling?

Long polling is a technique where the client sends a request to the server, and the server **holds the request open** until new data is available (or a timeout occurs). Once the client receives a response, it immediately sends a new request — creating a near-real-time communication loop.

```
Regular Polling (Short Polling):
  Client → "Any updates?" → Server → "No"     (wasted request)
  Client → "Any updates?" → Server → "No"     (wasted request)
  Client → "Any updates?" → Server → "Yes! Here's data"
  Problem: Many empty responses, high server load

Long Polling:
  Client → "Any updates?" → Server holds connection... waits... → "Yes! Here's data"
  Client → "Any updates?" → Server holds connection... waits... → "Yes! Here's data"
  Fewer requests, data arrives as soon as it's available
```

---

## How It Works

```
1. Client sends HTTP request
2. Server checks for new data
   - If data exists → respond immediately
   - If no data → hold the connection open (wait)
3. Server responds when:
   - New data becomes available, OR
   - Timeout expires (e.g., 30 seconds)
4. Client receives response → immediately sends new request
5. Repeat from step 1

┌────────┐                          ┌────────┐
│ Client │ ── GET /api/poll ──────→ │ Server │
│        │                          │ (waits)│
│        │                          │  ...   │
│        │                          │  ...   │
│        │ ←── 200 OK + data ────── │  data! │
│        │ ── GET /api/poll ──────→ │ (waits)│
│        │                          │  ...   │
│        │ ←── 204 No Content ───── │timeout!│
│        │ ── GET /api/poll ──────→ │ (waits)│
└────────┘                          └────────┘
```

---

## Comparison with Other Techniques

| Feature             | Short Polling       | Long Polling          | SSE                 | WebSocket            |
|--------------------|---------------------|-----------------------|---------------------|----------------------|
| Direction           | Client → Server    | Client → Server      | Server → Client    | Bidirectional        |
| Connection          | New each time      | Held open            | Persistent stream  | Persistent           |
| Latency             | High (interval)    | Low (near-instant)   | Low                | Lowest               |
| Server load         | High               | Moderate             | Low                | Low                  |
| Complexity          | Simple             | Moderate             | Simple             | Complex              |
| Firewall-friendly   | Yes                | Yes                  | Yes                | Sometimes blocked    |
| HTTP compatible     | Yes                | Yes                  | Yes                | Upgrade required     |

---

## Server Implementation

### Basic Long Polling Endpoint

```csharp
[ApiController]
[Route("api/[controller]")]
public class NotificationsController : ControllerBase
{
    private readonly INotificationService _notificationService;

    public NotificationsController(INotificationService notificationService)
        => _notificationService = notificationService;

    [HttpGet("poll")]
    public async Task<IActionResult> Poll(
        [FromQuery] DateTime? since,
        CancellationToken cancellationToken)
    {
        var timeout = TimeSpan.FromSeconds(30);
        var deadline = DateTime.UtcNow.Add(timeout);

        while (DateTime.UtcNow < deadline)
        {
            // Check for new data
            var notifications = await _notificationService
                .GetNewNotificationsAsync(since ?? DateTime.UtcNow.AddMinutes(-1));

            if (notifications.Any())
            {
                return Ok(new PollResponse
                {
                    Data = notifications,
                    Timestamp = DateTime.UtcNow
                });
            }

            // Wait before checking again
            try
            {
                await Task.Delay(1000, cancellationToken);  // Check every 1 second
            }
            catch (TaskCanceledException)
            {
                // Client disconnected
                return NoContent();
            }
        }

        // Timeout — no new data
        return Ok(new PollResponse
        {
            Data = [],
            Timestamp = DateTime.UtcNow
        });
    }
}

public class PollResponse
{
    public IEnumerable<NotificationDto> Data { get; set; } = [];
    public DateTime Timestamp { get; set; }
}
```

### Event-Driven Long Polling (More Efficient)

Instead of polling the database repeatedly, use a signal to wake up waiting requests:

```csharp
public class NotificationHub
{
    private readonly SemaphoreSlim _signal = new(0);
    private readonly ConcurrentQueue<NotificationDto> _queue = new();

    // Called when new data is available
    public void Publish(NotificationDto notification)
    {
        _queue.Enqueue(notification);
        _signal.Release();  // Wake up waiting requests
    }

    // Called by long polling endpoint
    public async Task<List<NotificationDto>> WaitForNotificationsAsync(
        TimeSpan timeout,
        CancellationToken cancellationToken)
    {
        // Wait until signaled or timeout
        await _signal.WaitAsync(timeout, cancellationToken);

        var results = new List<NotificationDto>();
        while (_queue.TryDequeue(out var notification))
        {
            results.Add(notification);
        }

        return results;
    }
}

// Register as singleton
builder.Services.AddSingleton<NotificationHub>();
```

```csharp
[ApiController]
[Route("api/[controller]")]
public class NotificationsController : ControllerBase
{
    private readonly NotificationHub _hub;

    public NotificationsController(NotificationHub hub) => _hub = hub;

    [HttpGet("poll")]
    public async Task<IActionResult> Poll(CancellationToken cancellationToken)
    {
        var notifications = await _hub.WaitForNotificationsAsync(
            timeout: TimeSpan.FromSeconds(30),
            cancellationToken);

        return Ok(new { Data = notifications, Timestamp = DateTime.UtcNow });
    }
}
```

```csharp
// Publishing new data (from another controller, service, or background task)
[HttpPost("send")]
public IActionResult SendNotification(
    NotificationDto dto,
    [FromServices] NotificationHub hub)
{
    // Save to database...

    // Wake up all waiting long-poll requests
    hub.Publish(dto);

    return Ok();
}
```

---

## Per-User Long Polling

```csharp
public class UserNotificationHub
{
    private readonly ConcurrentDictionary<string, Channel<NotificationDto>> _userChannels = new();

    public Channel<NotificationDto> GetOrCreateChannel(string userId)
    {
        return _userChannels.GetOrAdd(userId,
            _ => Channel.CreateBounded<NotificationDto>(100));
    }

    public async Task PublishToUserAsync(string userId, NotificationDto notification)
    {
        if (_userChannels.TryGetValue(userId, out var channel))
        {
            await channel.Writer.WriteAsync(notification);
        }
    }

    public void RemoveChannel(string userId)
    {
        _userChannels.TryRemove(userId, out _);
    }
}
```

```csharp
[Authorize]
[HttpGet("poll")]
public async Task<IActionResult> Poll(
    [FromServices] UserNotificationHub hub,
    CancellationToken cancellationToken)
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)!.Value;
    var channel = hub.GetOrCreateChannel(userId);

    var notifications = new List<NotificationDto>();

    using var cts = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
    cts.CancelAfter(TimeSpan.FromSeconds(30));  // Timeout

    try
    {
        // Wait for first notification
        var notification = await channel.Reader.ReadAsync(cts.Token);
        notifications.Add(notification);

        // Drain any additional available notifications
        while (channel.Reader.TryRead(out var extra))
            notifications.Add(extra);
    }
    catch (OperationCanceledException)
    {
        // Timeout or client disconnect — return whatever we have
    }

    return Ok(new { Data = notifications, Timestamp = DateTime.UtcNow });
}
```

---

## JavaScript Client

```javascript
class LongPollClient {
    constructor(url) {
        this.url = url;
        this.running = false;
        this.lastTimestamp = null;
    }

    start(onData) {
        this.running = true;
        this.poll(onData);
    }

    stop() {
        this.running = false;
    }

    async poll(onData) {
        while (this.running) {
            try {
                const params = this.lastTimestamp
                    ? `?since=${this.lastTimestamp}`
                    : '';

                const response = await fetch(`${this.url}${params}`, {
                    headers: {
                        'Authorization': `Bearer ${getToken()}`
                    }
                });

                if (response.ok) {
                    const result = await response.json();
                    this.lastTimestamp = result.timestamp;

                    if (result.data.length > 0) {
                        onData(result.data);
                    }
                }
            } catch (error) {
                console.error('Poll error:', error);
                // Wait before retrying on error
                await new Promise(r => setTimeout(r, 5000));
            }
        }
    }
}

// Usage
const poller = new LongPollClient('/api/notifications/poll');
poller.start((notifications) => {
    notifications.forEach(n => console.log('New:', n));
});

// Stop when done
// poller.stop();
```

---

## When to Use Long Polling

```
Use Long Polling when:
  ✓ WebSockets are blocked by firewalls/proxies
  ✓ Simple infrastructure (no WebSocket support needed)
  ✓ Low-frequency updates (notifications, status changes)
  ✓ Compatibility with older clients/browsers
  ✓ SignalR fallback (SignalR uses long polling as last resort)

Don't use Long Polling when:
  ✗ High-frequency updates (use WebSockets/SignalR)
  ✗ Bidirectional communication needed (use WebSockets)
  ✗ Many concurrent users (each holds a connection)
  ✗ Real-time gaming or live streaming
```

---

## Summary

| Concept                  | Description                                       |
|-------------------------|---------------------------------------------------|
| Long polling             | Server holds request open until data is ready    |
| Timeout                  | Server returns empty after N seconds             |
| SemaphoreSlim signal     | Efficiently wake waiting requests                |
| Channel<T>              | Per-user queues for targeted notifications        |
| Immediate re-request     | Client polls again right after receiving data    |
| Fallback technique       | SignalR uses long polling when WebSockets fail   |
| CancellationToken        | Handle client disconnection gracefully           |
| Use for                  | Simple notifications behind strict firewalls     |
