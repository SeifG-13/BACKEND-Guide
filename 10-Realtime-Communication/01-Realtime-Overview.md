# Real-Time Communication Overview

## What Is Real-Time Communication?

Real-time communication allows the server to **push data to clients instantly** without the client having to poll or refresh. Data arrives the moment it's available.

```
Traditional (Request-Response):
  Client → "Any new messages?" → Server → "No"
  Client → "Any new messages?" → Server → "No"
  Client → "Any new messages?" → Server → "Yes, here's one"
  → Wasteful, delayed

Real-Time (Push):
  Server → "New message!" → Client (instantly)
  → Efficient, immediate
```

---

## Real-Time Technologies Compared

| Technology              | Direction         | Protocol    | Best For                          |
|------------------------|-------------------|-------------|-----------------------------------|
| **SignalR**            | Bidirectional     | WebSocket+  | Chat, dashboards, notifications   |
| **WebSockets**         | Bidirectional     | WS/WSS     | Low-level real-time, gaming       |
| **Server-Sent Events** | Server → Client  | HTTP        | Live feeds, notifications         |
| **Long Polling**       | Simulated push    | HTTP        | Fallback when WS not available    |
| **gRPC Streaming**     | Bidirectional     | HTTP/2      | Microservice communication        |

---

## How Each Technology Works

### WebSockets

```
1. Client → HTTP Upgrade request → Server
2. Server → 101 Switching Protocols → Client
3. Both sides can send messages at any time (full-duplex)
4. Single persistent TCP connection

Timeline:
  Client ←──────── Persistent Connection ────────→ Server
         ← Message
         → Message
         ← Message
```

### Server-Sent Events (SSE)

```
1. Client → GET /events (Accept: text/event-stream) → Server
2. Server holds connection open
3. Server sends events as they occur (one-way: server → client)
4. Client auto-reconnects if connection drops

Timeline:
  Client ← Event ── ← Event ── ← Event ──  Server
  (Client can't send data back through this connection)
```

### Long Polling

```
1. Client → Request → Server
2. Server holds the request until data is available
3. Server responds with data
4. Client immediately makes a new request
5. Repeat

Timeline:
  Client → Request ──── wait ────── ← Response (data!)
  Client → Request ──── wait ── ← Response
  Client → Request ── ← Response
  (Simulates push but with HTTP overhead each cycle)
```

### SignalR (Abstraction)

```
SignalR automatically picks the best transport:
  1. Try WebSockets        ← Best performance
  2. Try Server-Sent Events ← Good fallback
  3. Try Long Polling       ← Universal fallback

Developer writes code once → SignalR handles transport negotiation
```

---

## When to Use What

| Scenario                        | Recommended Technology          |
|--------------------------------|----------------------------------|
| Chat application                | SignalR (Hub pattern)           |
| Live dashboard / metrics        | SignalR or SSE                  |
| Notifications / alerts          | SignalR or SSE                  |
| Online gaming                   | WebSockets (low latency)       |
| Stock ticker / live prices      | SSE (one-way feed)             |
| Collaborative editing           | SignalR (bidirectional sync)    |
| IoT data streaming              | WebSockets or gRPC Streaming   |
| Microservice events             | gRPC Streaming or Message Queue|
| Simple progress updates         | SSE                             |
| Browser compatibility needed    | SignalR (auto-fallback)        |

---

## Performance Considerations

| Aspect              | WebSocket / SignalR         | SSE                      | Long Polling           |
|--------------------|-----------------------------|--------------------------|-----------------------|
| Latency             | Lowest                     | Low                      | Higher                |
| Server resources    | 1 connection per client    | 1 connection per client  | Many short connections|
| Scalability         | Need sticky sessions*      | Simpler                  | Simplest              |
| Firewall friendly   | Some may block WS          | Works everywhere (HTTP)  | Works everywhere      |
| Browser support     | All modern browsers        | All except old IE        | Universal             |

*Use Azure SignalR Service or Redis backplane for scaling SignalR across servers.

---

## Architecture Decision

```
Need bidirectional communication?
  ├── Yes → Is it .NET to .NET?
  │           ├── Yes → gRPC Streaming
  │           └── No  → SignalR (or raw WebSocket for custom protocol)
  │
  └── No (server → client only)
      ├── Need auto-reconnect + event IDs? → SSE
      ├── Simple notification feed?         → SSE
      └── Must work with old browsers?      → Long Polling (or SignalR auto-fallback)
```

---

## Summary

| Technology     | Direction       | Connection    | Complexity | Use Case              |
|---------------|-----------------|---------------|------------|-----------------------|
| SignalR        | Bidirectional   | Persistent    | Low        | Most .NET real-time   |
| WebSocket      | Bidirectional   | Persistent    | Medium     | Custom protocols      |
| SSE            | Server→Client   | Persistent    | Low        | Live feeds, updates   |
| Long Polling   | Simulated push  | Repeated HTTP | Low        | Fallback              |
| gRPC Stream    | Bidirectional   | HTTP/2        | Medium     | Microservices         |
