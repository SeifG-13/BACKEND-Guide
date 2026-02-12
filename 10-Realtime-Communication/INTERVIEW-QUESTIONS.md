# Real-Time Communication — Interview Questions

**Q: What is SignalR and how does it work?**
> SignalR is a library for real-time bidirectional communication. It uses Hubs for RPC-style method calls between server and client. It automatically chooses the best transport: WebSocket → SSE → Long Polling. It handles connection management, reconnection, and groups.

**Q: What is the difference between WebSocket and SignalR?**
> WebSocket is a raw protocol — you handle connection management, message format, reconnection yourself. SignalR is built on top of WebSocket, adding: auto-reconnect, RPC-style hubs, groups, user tracking, fallback transports, strongly-typed clients, and scaling via Redis backplane.

**Q: Explain the SignalR transport fallback mechanism.**
> SignalR negotiates the best transport: tries WebSocket first (full-duplex, best). If unavailable, falls back to SSE (server-push only). Last resort: Long Polling (HTTP requests). This ensures connectivity even in restricted environments (old browsers, firewalls blocking WebSocket).

**Q: What are SignalR Groups and how do they work?**
> Groups are named collections of connections. `Groups.AddToGroupAsync(connectionId, "room1")` adds a connection. `Clients.Group("room1").SendAsync(...)` sends to all group members. Use for chat rooms, notification channels, or multi-tenant broadcasting.

**Q: How do you scale SignalR across multiple servers?**
> Use a backplane (Redis, Azure SignalR Service). Without it, each server only knows its own connections. Redis backplane: `AddSignalR().AddStackExchangeRedis()` — messages are published to Redis and forwarded to all server instances.

**Q: What is Server-Sent Events (SSE) and when would you use it over WebSocket?**
> SSE is a one-way protocol (server → client only) over HTTP. It auto-reconnects, supports event types, and works through proxies/firewalls. Use for: notifications, live feeds, dashboards. Use WebSocket when you need bidirectional communication.

**Q: What is Long Polling and when would you use it?**
> The client sends a request, the server holds it until data is available or timeout. Client immediately sends another request. Simulates real-time over HTTP. Use when WebSocket and SSE aren't available (legacy browsers, restrictive networks).

**Q: How do you authenticate WebSocket/SignalR connections?**
> For SignalR: pass the token in the query string (WebSocket doesn't support custom headers). Configure: `options.Events.OnMessageReceived` to read the token from `context.Request.Query["access_token"]`. Authenticate before the connection is established.

**Q: How would you send a notification to a specific user in SignalR?**
> Use `Clients.User(userId).SendAsync(...)`. SignalR maps user identity via `IUserIdProvider` (defaults to `ClaimTypes.NameIdentifier`). A user can have multiple connections (different devices) — all receive the message.
