# SignalR

## What Is SignalR?

SignalR is a library for ASP.NET Core that enables **real-time, bidirectional communication** between server and clients. It abstracts WebSockets, Server-Sent Events, and Long Polling behind a simple Hub-based API.

```
Server ←→ Hub ←→ Connected Clients

Hub methods:
  Server → Client:  Clients.All.SendAsync("ReceiveMessage", message)
  Client → Server:  hub.invoke("SendMessage", message)
```

---

## Setup

```bash
dotnet add package Microsoft.AspNetCore.SignalR
# SignalR is included in ASP.NET Core — no extra package needed for basic usage
```

```csharp
// Program.cs
builder.Services.AddSignalR(options =>
{
    options.EnableDetailedErrors = builder.Environment.IsDevelopment();
    options.KeepAliveInterval = TimeSpan.FromSeconds(15);
    options.ClientTimeoutInterval = TimeSpan.FromSeconds(30);
    options.MaximumReceiveMessageSize = 64 * 1024;  // 64 KB
});

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

// Map hub endpoint
app.MapHub<ChatHub>("/hubs/chat");
app.MapHub<NotificationHub>("/hubs/notifications");
```

---

## Creating a Hub

### Basic Chat Hub

```csharp
using Microsoft.AspNetCore.SignalR;

public class ChatHub : Hub
{
    // Client calls this method
    public async Task SendMessage(string user, string message)
    {
        // Send to ALL connected clients
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }

    // Send to specific user
    public async Task SendPrivateMessage(string targetUserId, string message)
    {
        await Clients.User(targetUserId)
            .SendAsync("ReceivePrivateMessage", Context.UserIdentifier, message);
    }

    // Send to a group
    public async Task SendToGroup(string groupName, string message)
    {
        await Clients.Group(groupName)
            .SendAsync("ReceiveGroupMessage", Context.UserIdentifier, message);
    }

    // Join a group
    public async Task JoinGroup(string groupName)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, groupName);
        await Clients.Group(groupName)
            .SendAsync("UserJoined", Context.UserIdentifier);
    }

    // Leave a group
    public async Task LeaveGroup(string groupName)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, groupName);
        await Clients.Group(groupName)
            .SendAsync("UserLeft", Context.UserIdentifier);
    }

    // Called when a client connects
    public override async Task OnConnectedAsync()
    {
        var userId = Context.UserIdentifier;
        var connectionId = Context.ConnectionId;

        await Clients.Others.SendAsync("UserConnected", userId);
        await base.OnConnectedAsync();
    }

    // Called when a client disconnects
    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        await Clients.Others.SendAsync("UserDisconnected", Context.UserIdentifier);
        await base.OnDisconnectedAsync(exception);
    }
}
```

---

## Client Targeting

```csharp
// Send to ALL connected clients
await Clients.All.SendAsync("Method", data);

// Send to the calling client only
await Clients.Caller.SendAsync("Method", data);

// Send to all EXCEPT the caller
await Clients.Others.SendAsync("Method", data);

// Send to a specific client by connection ID
await Clients.Client(connectionId).SendAsync("Method", data);

// Send to multiple specific clients
await Clients.Clients(new[] { connId1, connId2 }).SendAsync("Method", data);

// Send to a specific user (by user ID — works across multiple connections)
await Clients.User(userId).SendAsync("Method", data);

// Send to multiple users
await Clients.Users(new[] { userId1, userId2 }).SendAsync("Method", data);

// Send to a group
await Clients.Group("room-1").SendAsync("Method", data);

// Send to multiple groups
await Clients.Groups(new[] { "room-1", "room-2" }).SendAsync("Method", data);

// Send to a group EXCEPT specific connections
await Clients.GroupExcept("room-1", new[] { connectionId }).SendAsync("Method", data);

// Send to all EXCEPT specific connections
await Clients.AllExcept(new[] { connectionId }).SendAsync("Method", data);
```

---

## Strongly-Typed Hubs

Define client methods as an interface for compile-time safety:

```csharp
// Define what the client can receive
public interface IChatClient
{
    Task ReceiveMessage(string user, string message);
    Task ReceivePrivateMessage(string fromUser, string message);
    Task UserConnected(string userId);
    Task UserDisconnected(string userId);
    Task UserJoined(string groupName, string userId);
    Task OnlineUsers(List<string> users);
}

// Strongly-typed hub
public class ChatHub : Hub<IChatClient>
{
    public async Task SendMessage(string message)
    {
        var user = Context.UserIdentifier ?? "Anonymous";

        // Compile-time checked — no magic strings!
        await Clients.All.ReceiveMessage(user, message);
    }

    public async Task SendPrivateMessage(string targetUserId, string message)
    {
        await Clients.User(targetUserId)
            .ReceivePrivateMessage(Context.UserIdentifier!, message);
    }

    public override async Task OnConnectedAsync()
    {
        await Clients.Others.UserConnected(Context.UserIdentifier!);
        await base.OnConnectedAsync();
    }
}
```

---

## Authentication with SignalR

```csharp
// Hub with [Authorize]
[Authorize]
public class ChatHub : Hub<IChatClient>
{
    public async Task SendMessage(string message)
    {
        // Context.UserIdentifier is automatically set from ClaimTypes.NameIdentifier
        var userId = Context.UserIdentifier!;
        var userName = Context.User!.Identity!.Name!;

        await Clients.All.ReceiveMessage(userName, message);
    }
}

// Role-based hub methods
[Authorize(Roles = "Admin")]
public async Task BroadcastAnnouncement(string message)
{
    await Clients.All.ReceiveMessage("SYSTEM", message);
}
```

### JWT Authentication for SignalR

```csharp
// SignalR sends JWT via query string (WebSocket can't use headers)
builder.Services.AddAuthentication()
    .AddJwtBearer(options =>
    {
        options.Events = new JwtBearerEvents
        {
            OnMessageReceived = context =>
            {
                // Read token from query string for SignalR
                var accessToken = context.Request.Query["access_token"];
                var path = context.HttpContext.Request.Path;

                if (!string.IsNullOrEmpty(accessToken) &&
                    path.StartsWithSegments("/hubs"))
                {
                    context.Token = accessToken;
                }

                return Task.CompletedTask;
            }
        };
    });
```

---

## Sending from Outside the Hub (Controllers/Services)

Use `IHubContext` to send messages from anywhere in your application:

```csharp
[ApiController]
[Route("api/[controller]")]
public class OrdersController : ControllerBase
{
    private readonly IHubContext<NotificationHub, INotificationClient> _hubContext;
    private readonly IOrderService _orderService;

    public OrdersController(
        IHubContext<NotificationHub, INotificationClient> hubContext,
        IOrderService orderService)
    {
        _hubContext = hubContext;
        _orderService = orderService;
    }

    [HttpPost]
    public async Task<IActionResult> CreateOrder(CreateOrderRequest request)
    {
        var order = await _orderService.CreateAsync(request);

        // Notify the user their order was created
        await _hubContext.Clients.User(order.UserId)
            .OrderCreated(order.Id, order.Total);

        // Notify admins
        await _hubContext.Clients.Group("Admins")
            .NewOrderReceived(order.Id, order.Total);

        return CreatedAtAction(nameof(GetById), new { id = order.Id }, order);
    }
}
```

```csharp
// From a background service
public class OrderProcessingService : BackgroundService
{
    private readonly IHubContext<NotificationHub, INotificationClient> _hubContext;

    public OrderProcessingService(
        IHubContext<NotificationHub, INotificationClient> hubContext)
        => _hubContext = hubContext;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        // Process orders and notify clients
        await _hubContext.Clients.User(userId)
            .OrderStatusChanged(orderId, "Shipped");
    }
}
```

---

## Connection Management

### Track Online Users

```csharp
public class ChatHub : Hub<IChatClient>
{
    // Thread-safe dictionary of userId → connectionIds
    private static readonly ConcurrentDictionary<string, HashSet<string>>
        _onlineUsers = new();

    public override async Task OnConnectedAsync()
    {
        var userId = Context.UserIdentifier!;

        _onlineUsers.AddOrUpdate(userId,
            _ => new HashSet<string> { Context.ConnectionId },
            (_, connections) =>
            {
                connections.Add(Context.ConnectionId);
                return connections;
            });

        await Clients.All.OnlineUsers(_onlineUsers.Keys.ToList());
        await base.OnConnectedAsync();
    }

    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        var userId = Context.UserIdentifier!;

        if (_onlineUsers.TryGetValue(userId, out var connections))
        {
            connections.Remove(Context.ConnectionId);
            if (connections.Count == 0)
                _onlineUsers.TryRemove(userId, out _);
        }

        await Clients.All.OnlineUsers(_onlineUsers.Keys.ToList());
        await base.OnDisconnectedAsync(exception);
    }
}
```

---

## Scaling SignalR (Multiple Servers)

### Redis Backplane

```bash
dotnet add package Microsoft.AspNetCore.SignalR.StackExchangeRedis
```

```csharp
builder.Services.AddSignalR()
    .AddStackExchangeRedis(builder.Configuration.GetConnectionString("Redis")!, options =>
    {
        options.Configuration.ChannelPrefix = RedisChannel.Literal("MyApp");
    });
```

### Azure SignalR Service

```bash
dotnet add package Microsoft.Azure.SignalR
```

```csharp
builder.Services.AddSignalR()
    .AddAzureSignalR(builder.Configuration["Azure:SignalR:ConnectionString"]);
```

---

## JavaScript Client

```javascript
import * as signalR from "@microsoft/signalr";

const connection = new signalR.HubConnectionBuilder()
    .withUrl("/hubs/chat", {
        accessTokenFactory: () => localStorage.getItem("token")
    })
    .withAutomaticReconnect([0, 2000, 5000, 10000, 30000])
    .configureLogging(signalR.LogLevel.Information)
    .build();

// Listen for messages
connection.on("ReceiveMessage", (user, message) => {
    console.log(`${user}: ${message}`);
});

// Send a message
await connection.invoke("SendMessage", "Hello!");

// Start connection
await connection.start();
```

---

## Summary

| Concept                  | Description                                        |
|-------------------------|----------------------------------------------------|
| Hub                      | Server-side class handling client connections      |
| `Clients.All`            | Send to all connected clients                     |
| `Clients.User(id)`       | Send to a specific user (all connections)         |
| `Clients.Group(name)`    | Send to all clients in a group                    |
| `Groups.AddToGroupAsync` | Add a connection to a group                       |
| `IHubContext<T>`          | Send from controllers/services outside the hub   |
| Strongly-typed hub       | `Hub<IClient>` for compile-time safety            |
| `[Authorize]`            | Require authentication on hub/methods             |
| Redis backplane          | Scale across multiple servers                     |
| Auto-reconnect           | Client automatically reconnects on disconnect     |
