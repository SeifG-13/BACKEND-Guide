# Real-Time Communication — Quick Revision Cheat Sheet

## Technology Comparison
```
SignalR          → Full-duplex, auto-reconnect, groups, RPC, fallback transports
WebSockets       → Raw full-duplex, low-level, custom protocol
SSE              → Server → Client only, auto-reconnect, simple
Long Polling     → Client holds request, server responds when data ready, HTTP-based
```

## SignalR
```csharp
// Server Hub
public class ChatHub : Hub {
    public async Task SendMessage(string user, string message)
        => await Clients.All.SendAsync("ReceiveMessage", user, message);

    public async Task JoinGroup(string group) {
        await Groups.AddToGroupAsync(Context.ConnectionId, group);
        await Clients.Group(group).SendAsync("UserJoined", Context.ConnectionId);
    }
}

// Program.cs
builder.Services.AddSignalR();
app.MapHub<ChatHub>("/chatHub");

// Strongly-typed hub
public interface IChatClient {
    Task ReceiveMessage(string user, string message);
}
public class ChatHub : Hub<IChatClient> {
    public async Task Send(string user, string msg) => await Clients.All.ReceiveMessage(user, msg);
}
```

```javascript
// Client
const conn = new signalR.HubConnectionBuilder().withUrl("/chatHub").build();
conn.on("ReceiveMessage", (user, msg) => console.log(`${user}: ${msg}`));
await conn.start();
conn.invoke("SendMessage", "Alice", "Hello!");
```

## SignalR Targets
```csharp
Clients.All.SendAsync(...)                          // Everyone
Clients.Caller.SendAsync(...)                       // Just the caller
Clients.Others.SendAsync(...)                       // Everyone except caller
Clients.Client(connectionId).SendAsync(...)         // Specific client
Clients.Group("room1").SendAsync(...)               // Group members
Clients.User(userId).SendAsync(...)                 // Specific user (all connections)
```

## WebSockets (Raw)
```csharp
app.UseWebSockets();
app.Map("/ws", async context => {
    var ws = await context.WebSockets.AcceptWebSocketAsync();
    var buffer = new byte[1024];
    while (ws.State == WebSocketState.Open) {
        var result = await ws.ReceiveAsync(buffer, CancellationToken.None);
        await ws.SendAsync(buffer[..result.Count], WebSocketMessageType.Text, true, CancellationToken.None);
    }
});
```

## Server-Sent Events (SSE)
```csharp
app.MapGet("/sse", async (HttpContext ctx) => {
    ctx.Response.ContentType = "text/event-stream";
    while (!ctx.RequestAborted.IsCancellationRequested) {
        await ctx.Response.WriteAsync($"data: {DateTime.UtcNow}\n\n");
        await ctx.Response.Body.FlushAsync();
        await Task.Delay(1000);
    }
});
```
```javascript
const source = new EventSource("/sse");
source.onmessage = (e) => console.log(e.data);
```

## Long Polling
```csharp
app.MapGet("/poll", async (CancellationToken ct) => {
    var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
    cts.CancelAfter(TimeSpan.FromSeconds(30));           // Timeout
    try {
        var data = await WaitForDataAsync(cts.Token);    // Hold until data
        return Results.Ok(data);
    } catch (OperationCanceledException) {
        return Results.NoContent();                       // Timeout, client retries
    }
});
```

## Scaling SignalR
```csharp
// Redis backplane for multiple server instances
builder.Services.AddSignalR().AddStackExchangeRedis("redis-connection-string");
```

## When to Use What
```
Chat, live dashboards, collaboration  → SignalR
Custom protocol, IoT, gaming          → WebSockets
Notifications, feeds, logs            → SSE
Legacy browser support, simple        → Long Polling
```
