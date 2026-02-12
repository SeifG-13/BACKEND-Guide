# WebSockets

## What Are WebSockets?

WebSockets provide a **persistent, full-duplex communication channel** over a single TCP connection. Unlike HTTP (request-response), both client and server can send data at any time.

```
HTTP:       Client → Request → Server → Response → Done (connection closed)
WebSocket:  Client ←→ Persistent Connection ←→ Server (both can send anytime)
```

---

## When to Use Raw WebSockets vs SignalR

| Use Raw WebSockets When...               | Use SignalR When...                    |
|-----------------------------------------|----------------------------------------|
| Need custom binary protocol              | Standard real-time features            |
| Interop with non-.NET WebSocket servers   | .NET clients and server               |
| Maximum performance / minimal overhead    | Need groups, user targeting, fallback  |
| Gaming or IoT with custom wire format     | Chat, notifications, dashboards       |
| Already have WS infrastructure            | Starting a new project                |

---

## Setup

```csharp
// Program.cs
var app = builder.Build();

// Enable WebSocket middleware
app.UseWebSockets(new WebSocketOptions
{
    KeepAliveInterval = TimeSpan.FromSeconds(30),  // Ping interval
});

app.UseAuthentication();
app.UseAuthorization();

// Map WebSocket endpoint
app.Map("/ws", async (HttpContext context) =>
{
    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = StatusCodes.Status400BadRequest;
        return;
    }

    var webSocket = await context.WebSockets.AcceptWebSocketAsync();
    await HandleWebSocketAsync(webSocket);
});
```

---

## Basic Echo Server

```csharp
async Task HandleWebSocketAsync(WebSocket webSocket)
{
    var buffer = new byte[4096];

    while (webSocket.State == WebSocketState.Open)
    {
        var result = await webSocket.ReceiveAsync(
            new ArraySegment<byte>(buffer), CancellationToken.None);

        if (result.MessageType == WebSocketMessageType.Close)
        {
            await webSocket.CloseAsync(
                WebSocketCloseStatus.NormalClosure,
                "Closing",
                CancellationToken.None);
            break;
        }

        if (result.MessageType == WebSocketMessageType.Text)
        {
            var message = Encoding.UTF8.GetString(buffer, 0, result.Count);
            Console.WriteLine($"Received: {message}");

            // Echo back
            var responseBytes = Encoding.UTF8.GetBytes($"Echo: {message}");
            await webSocket.SendAsync(
                new ArraySegment<byte>(responseBytes),
                WebSocketMessageType.Text,
                endOfMessage: true,
                CancellationToken.None);
        }
    }
}
```

---

## WebSocket Manager (Multiple Clients)

```csharp
public class WebSocketManager
{
    private readonly ConcurrentDictionary<string, WebSocket> _connections = new();

    public string AddConnection(WebSocket socket)
    {
        var connectionId = Guid.NewGuid().ToString();
        _connections.TryAdd(connectionId, socket);
        return connectionId;
    }

    public void RemoveConnection(string connectionId)
    {
        _connections.TryRemove(connectionId, out _);
    }

    public async Task SendToAllAsync(string message)
    {
        var bytes = Encoding.UTF8.GetBytes(message);

        foreach (var (id, socket) in _connections)
        {
            if (socket.State == WebSocketState.Open)
            {
                await socket.SendAsync(
                    new ArraySegment<byte>(bytes),
                    WebSocketMessageType.Text,
                    endOfMessage: true,
                    CancellationToken.None);
            }
            else
            {
                RemoveConnection(id);
            }
        }
    }

    public async Task SendToAsync(string connectionId, string message)
    {
        if (_connections.TryGetValue(connectionId, out var socket)
            && socket.State == WebSocketState.Open)
        {
            var bytes = Encoding.UTF8.GetBytes(message);
            await socket.SendAsync(
                new ArraySegment<byte>(bytes),
                WebSocketMessageType.Text,
                endOfMessage: true,
                CancellationToken.None);
        }
    }

    public int ConnectionCount => _connections.Count;
}
```

### Using the Manager

```csharp
// Register as singleton
builder.Services.AddSingleton<WebSocketManager>();

// Endpoint
app.Map("/ws", async (HttpContext context, WebSocketManager manager) =>
{
    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = 400;
        return;
    }

    var socket = await context.WebSockets.AcceptWebSocketAsync();
    var connectionId = manager.AddConnection(socket);

    try
    {
        await manager.SendToAllAsync($"User {connectionId} connected");
        await ProcessMessagesAsync(socket, connectionId, manager);
    }
    finally
    {
        manager.RemoveConnection(connectionId);
        await manager.SendToAllAsync($"User {connectionId} disconnected");
    }
});

async Task ProcessMessagesAsync(
    WebSocket socket, string connectionId, WebSocketManager manager)
{
    var buffer = new byte[4096];

    while (socket.State == WebSocketState.Open)
    {
        var result = await socket.ReceiveAsync(
            new ArraySegment<byte>(buffer), CancellationToken.None);

        if (result.MessageType == WebSocketMessageType.Close)
        {
            await socket.CloseAsync(
                WebSocketCloseStatus.NormalClosure, "Bye", CancellationToken.None);
            break;
        }

        var message = Encoding.UTF8.GetString(buffer, 0, result.Count);

        // Broadcast to all clients
        await manager.SendToAllAsync($"{connectionId}: {message}");
    }
}
```

---

## JSON Message Protocol

```csharp
public record WebSocketMessage(string Type, JsonElement? Payload);

public record ChatMessage(string User, string Content, DateTime Timestamp);

async Task ProcessMessagesAsync(WebSocket socket, string userId, WebSocketManager manager)
{
    var buffer = new byte[4096];

    while (socket.State == WebSocketState.Open)
    {
        var result = await socket.ReceiveAsync(
            new ArraySegment<byte>(buffer), CancellationToken.None);

        if (result.MessageType == WebSocketMessageType.Close) break;

        var json = Encoding.UTF8.GetString(buffer, 0, result.Count);
        var message = JsonSerializer.Deserialize<WebSocketMessage>(json);

        switch (message?.Type)
        {
            case "chat":
                var chatMsg = new ChatMessage(userId,
                    message.Payload?.GetProperty("content").GetString() ?? "",
                    DateTime.UtcNow);
                await manager.SendToAllAsync(
                    JsonSerializer.Serialize(new { type = "chat", payload = chatMsg }));
                break;

            case "ping":
                await manager.SendToAsync(userId,
                    JsonSerializer.Serialize(new { type = "pong" }));
                break;

            case "typing":
                await manager.SendToAllAsync(
                    JsonSerializer.Serialize(new { type = "typing", userId }));
                break;
        }
    }
}
```

---

## Authentication

```csharp
app.Map("/ws", async (HttpContext context, WebSocketManager manager) =>
{
    // Verify authentication before accepting WebSocket
    if (!context.User.Identity?.IsAuthenticated ?? true)
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        return;
    }

    // Or validate token from query string
    var token = context.Request.Query["token"].FirstOrDefault();
    if (string.IsNullOrEmpty(token) || !ValidateToken(token))
    {
        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
        return;
    }

    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = 400;
        return;
    }

    var socket = await context.WebSockets.AcceptWebSocketAsync();
    var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value!;

    // ... handle connection
}).RequireAuthorization();
```

---

## JavaScript Client

```javascript
// Connect
const ws = new WebSocket("wss://localhost:5001/ws?token=your-jwt-token");

ws.onopen = () => {
    console.log("Connected");
    ws.send(JSON.stringify({ type: "chat", payload: { content: "Hello!" } }));
};

ws.onmessage = (event) => {
    const message = JSON.parse(event.data);
    console.log("Received:", message);
};

ws.onclose = (event) => {
    console.log("Disconnected:", event.code, event.reason);
    // Reconnect logic
    setTimeout(() => connectWebSocket(), 3000);
};

ws.onerror = (error) => {
    console.error("WebSocket error:", error);
};
```

---

## Summary

| Concept                  | Description                                     |
|-------------------------|-------------------------------------------------|
| WebSocket                | Persistent, full-duplex TCP connection         |
| `AcceptWebSocketAsync()` | Upgrade HTTP to WebSocket                      |
| `ReceiveAsync()`         | Read messages from client                      |
| `SendAsync()`            | Send messages to client                        |
| `CloseAsync()`           | Gracefully close the connection                |
| WebSocketManager         | Track and manage multiple connections          |
| Binary support           | WebSockets support both text and binary        |
| Auth via query string    | Pass token in `?token=` (WS can't use headers)|
| Use SignalR instead      | Unless you need custom protocol/performance    |
