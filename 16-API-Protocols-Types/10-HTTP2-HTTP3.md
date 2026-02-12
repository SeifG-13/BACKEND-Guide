# HTTP/2 and HTTP/3

## Evolution of HTTP

```
HTTP/1.0 (1996):
  → New TCP connection per request
  → No persistent connections
  → Slow for multiple resources

HTTP/1.1 (1997):
  → Persistent connections (keep-alive)
  → Pipelining (send multiple requests, but responses must be in order)
  → Still suffers from head-of-line blocking

HTTP/2 (2015):
  → Multiplexing — multiple requests/responses on one connection
  → Binary framing — more efficient than text
  → Header compression (HPACK)
  → Server push

HTTP/3 (2022):
  → Built on QUIC (UDP) instead of TCP
  → No TCP head-of-line blocking
  → Faster connection establishment
  → Built-in encryption (TLS 1.3)
```

---

## HTTP/1.1 Limitations

```
Problem 1 — Head-of-Line Blocking:
  Request 1 (large file) → ████████████████████ → Response 1
  Request 2 (tiny API)   → waits...             → Response 2 (delayed!)
  → Request 2 can't complete until Request 1 finishes

Problem 2 — Multiple Connections:
  Browser opens 6 TCP connections per domain (workaround)
  → Resource waste, TCP handshake overhead per connection

Problem 3 — Redundant Headers:
  Every request sends full headers (cookies, user-agent, etc.)
  → Same 800 bytes of headers sent with every request
```

---

## HTTP/2

### Key Features

| Feature              | Description                                         |
|---------------------|-----------------------------------------------------|
| Multiplexing         | Multiple requests/responses on a single connection |
| Binary framing       | Binary format instead of text (more efficient)     |
| Header compression   | HPACK reduces repeated header overhead             |
| Stream prioritization| Client hints which resources are more important    |
| Server push          | Server sends resources before client requests them |

```
HTTP/1.1 (Sequential):
  Connection 1: GET /style.css  → wait → response
  Connection 2: GET /script.js  → wait → response
  Connection 3: GET /image.png  → wait → response
  → 3 separate TCP connections

HTTP/2 (Multiplexed):
  Single Connection:
    Stream 1: GET /style.css  →──→ response ──→
    Stream 2: GET /script.js  →──→ response ──→
    Stream 3: GET /image.png  →──→ response ──→
  → All on ONE connection, interleaved frames
```

### Binary Framing

```
HTTP/1.1 (Text):
  GET /api/products HTTP/1.1\r\n
  Host: api.myapp.com\r\n
  Accept: application/json\r\n
  \r\n

HTTP/2 (Binary Frames):
  ┌──────────────────────────────────┐
  │ Length (24 bits)                  │
  │ Type (8 bits): HEADERS           │
  │ Flags (8 bits): END_HEADERS      │
  │ Stream ID (31 bits): 1           │
  │ Payload: compressed headers      │
  └──────────────────────────────────┘
```

### Header Compression (HPACK)

```
HTTP/1.1 — every request sends full headers:
  Request 1: Host: api.myapp.com, Accept: application/json, Cookie: session=abc...
  Request 2: Host: api.myapp.com, Accept: application/json, Cookie: session=abc...
  → Same headers repeated (wasted bandwidth)

HTTP/2 — HPACK compression:
  Request 1: Full headers sent, indexed in a table
  Request 2: Only the differences sent (index references)
  → ~85% header size reduction
```

---

## HTTP/2 in ASP.NET Core

### Kestrel Configuration

```csharp
// Program.cs
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.Protocols = HttpProtocols.Http1AndHttp2;
        listenOptions.UseHttps();
    });

    // HTTP/2 only (no HTTP/1.1 fallback)
    options.ListenAnyIP(5002, listenOptions =>
    {
        listenOptions.Protocols = HttpProtocols.Http2;
        listenOptions.UseHttps();
    });
});
```

### appsettings.json

```json
{
  "Kestrel": {
    "EndpointDefaults": {
      "Protocols": "Http1AndHttp2"
    },
    "Endpoints": {
      "Https": {
        "Url": "https://localhost:5001",
        "Protocols": "Http1AndHttp2"
      },
      "GrpcEndpoint": {
        "Url": "https://localhost:5002",
        "Protocols": "Http2"
      }
    }
  }
}
```

### Detecting HTTP Version

```csharp
app.MapGet("/api/info", (HttpContext context) =>
{
    var httpVersion = context.Request.Protocol;  // "HTTP/1.1", "HTTP/2", "HTTP/3"
    return Results.Ok(new { Protocol = httpVersion });
});
```

---

## HTTP/2 and gRPC

gRPC requires HTTP/2 for its features:

```
Why gRPC needs HTTP/2:
  ✓ Multiplexing   → multiple RPC calls on one connection
  ✓ Binary framing → efficient protobuf transport
  ✓ Streaming      → server/client/bidirectional streaming
  ✓ Header compression → reduce metadata overhead

  gRPC over HTTP/1.1 = not possible (except gRPC-Web workaround)
```

---

## HTTP/3

### Why HTTP/3?

```
HTTP/2 over TCP still has a problem:
  TCP treats ALL streams as one connection
  If one packet is lost → ALL streams pause (TCP head-of-line blocking)

  Stream 1: ████ ← packet lost
  Stream 2: ████ ← waits for Stream 1's retransmission!
  Stream 3: ████ ← also waiting!

HTTP/3 over QUIC (UDP):
  Each stream is independent at the transport layer
  Packet loss in one stream doesn't affect others

  Stream 1: ██ ← packet lost, only THIS stream retransmits
  Stream 2: ████████ ← continues unaffected
  Stream 3: ████████ ← continues unaffected
```

### Key Features

| Feature                | HTTP/2 (TCP)                    | HTTP/3 (QUIC/UDP)               |
|-----------------------|---------------------------------|---------------------------------|
| Transport              | TCP                            | QUIC (over UDP)                 |
| Head-of-line blocking  | At TCP level (all streams)     | Per-stream only                 |
| Connection setup       | TCP + TLS = 2-3 round trips   | 1 round trip (0-RTT possible)  |
| Encryption             | Optional TLS                   | Mandatory TLS 1.3              |
| Connection migration   | New connection on IP change    | Survives IP changes (mobile)   |
| Packet loss recovery   | All streams affected           | Only affected stream            |

```
Connection Establishment:
  HTTP/2 (TCP + TLS):
    Client → SYN          → Server     (TCP handshake)
    Client ← SYN-ACK      ← Server
    Client → ACK           → Server
    Client → ClientHello   → Server     (TLS handshake)
    Client ← ServerHello   ← Server
    Client → Finished      → Server
    → 3 round trips before first data

  HTTP/3 (QUIC):
    Client → Initial       → Server     (QUIC + TLS combined)
    Client ← Handshake     ← Server
    → 1 round trip before first data
    → 0-RTT possible for repeat connections!
```

---

## HTTP/3 in ASP.NET Core

### Kestrel Configuration

```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5001, listenOptions =>
    {
        listenOptions.Protocols = HttpProtocols.Http1AndHttp2AndHttp3;
        listenOptions.UseHttps();
    });
});
```

### Alt-Svc Header

Browsers discover HTTP/3 via the `Alt-Svc` response header:

```csharp
// ASP.NET Core automatically adds Alt-Svc header when HTTP/3 is enabled
// Response header: Alt-Svc: h3=":5001"; ma=86400
```

```
Browser HTTP/3 discovery:
  1. First request goes over HTTP/2 (TCP)
  2. Server responds with: Alt-Svc: h3=":443"
  3. Browser: "This server supports HTTP/3!"
  4. Next request uses HTTP/3 (QUIC/UDP)
  5. Falls back to HTTP/2 if QUIC is blocked
```

### HttpClient with HTTP/3

```csharp
// .NET HttpClient can use HTTP/3
var client = new HttpClient();
var request = new HttpRequestMessage(HttpMethod.Get, "https://api.myapp.com/products")
{
    Version = HttpVersion.Version30,
    VersionPolicy = HttpVersionPolicy.RequestVersionOrLower
};

var response = await client.SendAsync(request);
Console.WriteLine($"Protocol: {response.Version}");  // 3.0
```

---

## Connection Migration (HTTP/3)

```
HTTP/2 (TCP) — Connection lost on network change:
  Phone on WiFi → API call over TCP connection
  Phone switches to 4G → TCP connection breaks
  → New TCP + TLS handshake needed (slow)

HTTP/3 (QUIC) — Connection survives:
  Phone on WiFi → API call over QUIC connection
  Phone switches to 4G → same QUIC connection continues
  → QUIC uses Connection IDs, not IP addresses
  → Seamless transition
```

---

## Protocol Comparison

| Feature                | HTTP/1.1           | HTTP/2              | HTTP/3              |
|-----------------------|--------------------|--------------------|---------------------|
| Year                   | 1997              | 2015               | 2022                |
| Transport              | TCP               | TCP                | QUIC (UDP)          |
| Multiplexing           | No                | Yes                | Yes                 |
| Header compression     | No                | HPACK              | QPACK               |
| Binary                 | No (text)         | Yes                | Yes                 |
| Server push            | No                | Yes                | Yes                 |
| Head-of-line blocking  | Per connection    | At TCP level       | Per stream only     |
| Connection setup       | 1 RTT (TCP)       | 2-3 RTT (TCP+TLS) | 1 RTT (0-RTT)      |
| Encryption             | Optional          | Practically required| Mandatory (TLS 1.3)|
| Connection migration   | No                | No                 | Yes                 |
| Browser support        | All               | All modern         | Most modern         |

---

## When to Use Each

```
HTTP/1.1:
  ✓ Simple APIs with few concurrent requests
  ✓ Legacy client support
  ✓ Debugging (human-readable)

HTTP/2:
  ✓ Most web applications and APIs
  ✓ gRPC communication
  ✓ Lots of concurrent requests (multiplexing)
  ✓ Default choice for modern APIs

HTTP/3:
  ✓ Mobile-first applications (connection migration)
  ✓ High-latency or lossy networks
  ✓ Real-time applications needing lowest latency
  ✓ When packet loss shouldn't block all streams
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| HTTP/1.1                   | Text-based, sequential requests, keep-alive      |
| HTTP/2                     | Binary, multiplexed, header compression          |
| HTTP/3                     | QUIC (UDP), no TCP HOL blocking, 0-RTT           |
| Multiplexing               | Multiple requests on one connection              |
| HPACK / QPACK              | Header compression for HTTP/2 / HTTP/3           |
| Head-of-line blocking      | One slow response blocks others (HTTP/1.1, TCP)  |
| QUIC                       | UDP-based transport with built-in TLS 1.3        |
| Connection migration       | HTTP/3 survives network changes (WiFi → 4G)      |
| Server push                | Server sends resources before client requests    |
| 0-RTT                      | HTTP/3 can send data on first packet (repeat conn)|
