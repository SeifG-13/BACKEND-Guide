# WebSockets

## What Are WebSockets?

WebSockets provide a **persistent, full-duplex communication channel** over a single TCP connection. Unlike HTTP's request-response model, WebSockets allow both the client and server to send messages at any time without waiting for the other side.

```
HTTP (Request-Response):
  Client → "Give me updates"    → Server → Response
  Client → "Any updates?"       → Server → Response
  Client → "Updates now?"       → Server → Response
  → Client must keep asking (polling)

WebSocket (Full-Duplex):
  Client ←→ Server  (persistent connection)
  Server → "New order received"     (server pushes anytime)
  Client → "Subscribe to orders"    (client sends anytime)
  Server → "Order #5 updated"       (instant push)
  → Both sides send whenever they want
```

```
┌──────────┐                    ┌──────────┐
│  Client   │ ── HTTP Upgrade ─→ │  Server   │
│           │                    │           │
│           │ ←═══ WebSocket ═══→│           │
│           │   Full-duplex      │           │
│           │   Persistent       │           │
└──────────┘                    └──────────┘
```

---

## WebSocket Handshake

WebSocket starts as an HTTP request, then upgrades:

```
1. Client sends HTTP upgrade request:
   GET /ws HTTP/1.1
   Host: server.com
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
   Sec-WebSocket-Version: 13

2. Server accepts:
   HTTP/1.1 101 Switching Protocols
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

3. Connection upgraded — now speaking WebSocket protocol
```

---

## Raw WebSocket in ASP.NET Core

### Server

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.UseWebSockets(new WebSocketOptions
{
    KeepAliveInterval = TimeSpan.FromSeconds(30)
});

app.Map("/ws", async context =>
{
    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = 400;
        return;
    }

    using var webSocket = await context.WebSockets.AcceptWebSocketAsync();
    await HandleWebSocketAsync(webSocket);
});

app.Run();

async Task HandleWebSocketAsync(WebSocket webSocket)
{
    var buffer = new byte[1024 * 4];

    while (webSocket.State == WebSocketState.Open)
    {
        var result = await webSocket.ReceiveAsync(
            new ArraySegment<byte>(buffer), CancellationToken.None);

        if (result.MessageType == WebSocketMessageType.Close)
        {
            await webSocket.CloseAsync(
                WebSocketCloseStatus.NormalClosure,
                "Closed by server",
                CancellationToken.None);
            break;
        }

        // Echo the message back
        var message = Encoding.UTF8.GetString(buffer, 0, result.Count);
        Console.WriteLine($"Received: {message}");

        var response = Encoding.UTF8.GetBytes($"Echo: {message}");
        await webSocket.SendAsync(
            new ArraySegment<byte>(response),
            WebSocketMessageType.Text,
            endOfMessage: true,
            CancellationToken.None);
    }
}
```

### JavaScript Client

```javascript
const ws = new WebSocket('ws://localhost:5000/ws');

ws.onopen = () => {
    console.log('Connected');
    ws.send('Hello Server!');
};

ws.onmessage = (event) => {
    console.log('Received:', event.data);
};

ws.onclose = () => {
    console.log('Disconnected');
};

ws.onerror = (error) => {
    console.error('Error:', error);
};
```

---

## Managing Multiple Connections

```csharp
public class WebSocketManager
{
    private readonly ConcurrentDictionary<string, WebSocket> _connections = new();

    public string AddConnection(WebSocket socket)
    {
        var connectionId = Guid.NewGuid().ToString("N");
        _connections.TryAdd(connectionId, socket);
        return connectionId;
    }

    public void RemoveConnection(string connectionId)
    {
        _connections.TryRemove(connectionId, out _);
    }

    // Send to a specific connection
    public async Task SendToAsync(string connectionId, string message)
    {
        if (_connections.TryGetValue(connectionId, out var socket)
            && socket.State == WebSocketState.Open)
        {
            var bytes = Encoding.UTF8.GetBytes(message);
            await socket.SendAsync(
                new ArraySegment<byte>(bytes),
                WebSocketMessageType.Text,
                true,
                CancellationToken.None);
        }
    }

    // Broadcast to all connections
    public async Task BroadcastAsync(string message)
    {
        var bytes = Encoding.UTF8.GetBytes(message);
        var tasks = _connections.Values
            .Where(s => s.State == WebSocketState.Open)
            .Select(s => s.SendAsync(
                new ArraySegment<byte>(bytes),
                WebSocketMessageType.Text,
                true,
                CancellationToken.None).AsTask());

        await Task.WhenAll(tasks);
    }
}
```

```csharp
// Registration and usage
builder.Services.AddSingleton<WebSocketManager>();

app.Map("/ws", async (HttpContext context, WebSocketManager manager) =>
{
    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = 400;
        return;
    }

    using var socket = await context.WebSockets.AcceptWebSocketAsync();
    var connectionId = manager.AddConnection(socket);

    try
    {
        await manager.BroadcastAsync($"User {connectionId} joined");
        await ReceiveMessagesAsync(socket, connectionId, manager);
    }
    finally
    {
        manager.RemoveConnection(connectionId);
        await manager.BroadcastAsync($"User {connectionId} left");
    }
});
```

---

## Chat Room Example

```csharp
public class ChatRoom
{
    private readonly ConcurrentDictionary<string, (WebSocket Socket, string Username)> _users = new();

    public async Task JoinAsync(string connectionId, WebSocket socket, string username)
    {
        _users.TryAdd(connectionId, (socket, username));
        await BroadcastAsync($"{username} joined the chat", connectionId);
    }

    public async Task LeaveAsync(string connectionId)
    {
        if (_users.TryRemove(connectionId, out var user))
        {
            await BroadcastAsync($"{user.Username} left the chat", connectionId);
        }
    }

    public async Task SendMessageAsync(string connectionId, string text)
    {
        if (!_users.TryGetValue(connectionId, out var sender)) return;

        var message = JsonSerializer.Serialize(new
        {
            Type = "message",
            User = sender.Username,
            Text = text,
            Timestamp = DateTime.UtcNow
        });

        await BroadcastAsync(message, excludeId: null);
    }

    private async Task BroadcastAsync(string message, string? excludeId)
    {
        var bytes = Encoding.UTF8.GetBytes(message);
        var tasks = _users
            .Where(u => u.Key != excludeId && u.Value.Socket.State == WebSocketState.Open)
            .Select(u => u.Value.Socket.SendAsync(
                new ArraySegment<byte>(bytes),
                WebSocketMessageType.Text, true,
                CancellationToken.None).AsTask());

        await Task.WhenAll(tasks);
    }
}
```

---

## WebSocket vs SignalR

```
Raw WebSocket:
  ✓ Lightweight, minimal overhead
  ✓ Full control over protocol
  ✗ Manual connection management
  ✗ Manual reconnection logic
  ✗ No built-in groups, rooms, or RPC

SignalR (built on WebSocket):
  ✓ Automatic reconnection
  ✓ Groups and user management
  ✓ RPC-style method calls
  ✓ Fallback transports (SSE, Long Polling)
  ✓ Strongly-typed hubs
  ✗ More overhead
  ✗ Less control over raw protocol
```

| Feature              | Raw WebSocket              | SignalR                      |
|---------------------|----------------------------|------------------------------|
| Connection handling  | Manual                    | Automatic                    |
| Reconnection         | Manual                    | Built-in                     |
| Message format       | Raw bytes/text            | JSON/MessagePack RPC         |
| Groups               | Manual implementation     | Built-in                     |
| Scaling              | Manual                    | Redis backplane              |
| Browser fallback     | None                      | SSE, Long Polling            |
| Best for             | Custom protocols, IoT     | Web apps, dashboards, chat   |

---

## WebSocket with Authentication

```csharp
app.Map("/ws", async (HttpContext context, WebSocketManager manager) =>
{
    // Authenticate before accepting WebSocket
    if (!context.User.Identity?.IsAuthenticated ?? true)
    {
        context.Response.StatusCode = 401;
        return;
    }

    if (!context.WebSockets.IsWebSocketRequest)
    {
        context.Response.StatusCode = 400;
        return;
    }

    var userId = context.User.FindFirstValue(ClaimTypes.NameIdentifier)!;
    using var socket = await context.WebSockets.AcceptWebSocketAsync();

    // Associate connection with user
    manager.AddUserConnection(userId, socket);
    // ...
});
```

```javascript
// Client sends token via query string (common pattern)
const ws = new WebSocket('ws://localhost:5000/ws?access_token=eyJhbG...');

// Or via subprotocol
const ws = new WebSocket('ws://localhost:5000/ws', ['access_token', 'eyJhbG...']);
```

---

## Connection Health (Ping/Pong)

```csharp
app.UseWebSockets(new WebSocketOptions
{
    KeepAliveInterval = TimeSpan.FromSeconds(30)  // Server sends ping every 30s
});

// Client-side heartbeat
setInterval(() => {
    if (ws.readyState === WebSocket.OPEN) {
        ws.send(JSON.stringify({ type: 'ping' }));
    }
}, 30000);
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| WebSocket                  | Persistent full-duplex connection over TCP       |
| HTTP upgrade               | WebSocket starts as HTTP, then upgrades          |
| Full-duplex                | Both sides send/receive simultaneously           |
| Binary/Text frames         | WebSocket supports both message types            |
| Connection management      | Track connections with ConcurrentDictionary      |
| Broadcast                  | Send to all connected clients                    |
| Ping/Pong                  | Keep-alive mechanism for connection health       |
| KeepAliveInterval          | ASP.NET Core auto-ping setting                   |
| SignalR                    | Higher-level abstraction built on WebSocket      |
| Authentication             | Validate before accepting the upgrade            |
