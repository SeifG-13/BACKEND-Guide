# HTTP / HTTPS

## What Is HTTP?

HTTP (HyperText Transfer Protocol) is the foundation of data communication on the web. It defines how clients (browsers, apps) and servers exchange messages. HTTPS is HTTP with encryption (TLS/SSL) added on top.

```
HTTP (Hypertext Transfer Protocol):
  Client → plaintext request → Server
  Server → plaintext response → Client
  → Anyone on the network can read the traffic

HTTPS (HTTP Secure):
  Client → encrypted request → Server
  Server → encrypted response → Client
  → Traffic encrypted with TLS — unreadable to eavesdroppers
```

---

## HTTP Request Structure

```
POST /api/products HTTP/1.1          ← Request line (method, path, version)
Host: api.myapp.com                  ← Headers
Content-Type: application/json
Authorization: Bearer eyJhbG...
Accept: application/json
Content-Length: 42
                                     ← Empty line separates headers from body
{"name": "Laptop", "price": 999.99}  ← Body (optional)
```

```
Request components:
  ┌─────────────────────────────────────────┐
  │ Method  │ URL Path   │ HTTP Version     │  ← Request Line
  │ POST    │ /api/items │ HTTP/1.1         │
  ├─────────────────────────────────────────┤
  │ Host: api.myapp.com                     │  ← Headers
  │ Content-Type: application/json          │
  │ Authorization: Bearer token             │
  ├─────────────────────────────────────────┤
  │ { "name": "Widget" }                    │  ← Body
  └─────────────────────────────────────────┘
```

---

## HTTP Response Structure

```
HTTP/1.1 201 Created                 ← Status line (version, code, reason)
Content-Type: application/json       ← Headers
Location: /api/products/42
Cache-Control: no-cache
                                     ← Empty line
{"id": 42, "name": "Laptop"}        ← Body
```

---

## HTTP Methods

| Method   | Purpose              | Idempotent | Safe | Has Body |
|----------|---------------------|------------|------|----------|
| GET      | Retrieve resource    | Yes        | Yes  | No       |
| POST     | Create resource      | No         | No   | Yes      |
| PUT      | Replace resource     | Yes        | No   | Yes      |
| PATCH    | Partial update       | No         | No   | Yes      |
| DELETE   | Remove resource      | Yes        | No   | Optional |
| HEAD     | GET without body     | Yes        | Yes  | No       |
| OPTIONS  | Get allowed methods  | Yes        | Yes  | No       |

```
Safe = doesn't change server state (read-only)
Idempotent = multiple identical requests = same result as one request

GET    → Safe + Idempotent  (read data)
POST   → Neither            (create new resource each time)
PUT    → Idempotent         (replace — same result every time)
DELETE → Idempotent         (delete once or delete many times = same result)
```

---

## Status Codes

### Categories

| Range | Category      | Meaning                                |
|-------|--------------|----------------------------------------|
| 1xx   | Informational | Request received, processing continues |
| 2xx   | Success       | Request succeeded                      |
| 3xx   | Redirection   | Further action needed                  |
| 4xx   | Client Error  | Client sent a bad request              |
| 5xx   | Server Error  | Server failed to process               |

### Common Codes

```
2xx Success:
  200 OK              → Request succeeded
  201 Created         → Resource created (POST)
  204 No Content      → Success, no response body (DELETE)

3xx Redirection:
  301 Moved Permanently → Resource has a new URL forever
  302 Found             → Resource temporarily at different URL
  304 Not Modified      → Cached version is still valid

4xx Client Error:
  400 Bad Request       → Invalid input
  401 Unauthorized      → Authentication required
  403 Forbidden         → Authenticated but not allowed
  404 Not Found         → Resource doesn't exist
  405 Method Not Allowed → Wrong HTTP method
  409 Conflict          → State conflict (duplicate)
  422 Unprocessable     → Validation failed
  429 Too Many Requests → Rate limit exceeded

5xx Server Error:
  500 Internal Server Error → Unhandled exception
  502 Bad Gateway           → Upstream server error
  503 Service Unavailable   → Server overloaded or in maintenance
  504 Gateway Timeout       → Upstream server didn't respond
```

---

## HTTP Headers

### Request Headers

| Header            | Purpose                          | Example                         |
|------------------|----------------------------------|---------------------------------|
| Host              | Target server                   | api.myapp.com                   |
| Authorization     | Authentication credentials      | Bearer eyJhbG...                |
| Content-Type      | Body format                     | application/json                |
| Accept            | Desired response format         | application/json                |
| User-Agent        | Client identifier               | Mozilla/5.0...                  |
| Cookie            | Session data                    | session=abc123                  |
| If-None-Match     | Conditional request (ETag)      | "33a64df5"                      |

### Response Headers

| Header                | Purpose                      | Example                         |
|----------------------|------------------------------|---------------------------------|
| Content-Type          | Response format             | application/json                |
| Cache-Control         | Caching rules               | max-age=3600                    |
| Set-Cookie            | Store cookie on client      | session=abc; HttpOnly           |
| Location              | URL of created resource     | /api/products/42                |
| ETag                  | Resource version identifier | "33a64df5"                      |
| X-RateLimit-Remaining | API calls left              | 95                              |

---

## HTTPS and TLS

### How TLS Handshake Works

```
1. Client Hello:
   Client → Server: "I support TLS 1.3, these ciphers"

2. Server Hello:
   Server → Client: "Let's use TLS 1.3, this cipher"
   Server → Client: Here's my SSL certificate

3. Certificate Verification:
   Client checks: Is this certificate valid?
   - Issued by trusted CA?
   - Not expired?
   - Domain matches?

4. Key Exchange:
   Client + Server agree on a shared encryption key
   (using Diffie-Hellman key exchange)

5. Encrypted Communication:
   All HTTP traffic now encrypted with the shared key

┌──────────┐                    ┌──────────┐
│  Client   │ ── Client Hello → │  Server   │
│           │ ← Server Hello ── │           │
│           │ ← Certificate ──  │           │
│           │ ── Key Exchange → │           │
│           │ ←═══ Encrypted ══→│           │
└──────────┘   HTTP Traffic    └──────────┘
```

### HTTPS in ASP.NET Core

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// Redirect HTTP to HTTPS
app.UseHttpsRedirection();

// HSTS — tell browsers to always use HTTPS
app.UseHsts();
```

```csharp
// Kestrel HTTPS configuration
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(80);   // HTTP
    options.ListenAnyIP(443, listenOptions =>
    {
        listenOptions.UseHttps("/certs/cert.pfx", "password");
    });
});
```

---

## Cookies

```csharp
// Setting a cookie
Response.Cookies.Append("theme", "dark", new CookieOptions
{
    HttpOnly = true,       // Not accessible via JavaScript
    Secure = true,         // Only sent over HTTPS
    SameSite = SameSiteMode.Strict,  // CSRF protection
    MaxAge = TimeSpan.FromDays(30)
});

// Reading a cookie
var theme = Request.Cookies["theme"];  // "dark"

// Deleting a cookie
Response.Cookies.Delete("theme");
```

```
Cookie Security Attributes:
  HttpOnly  → Can't be read by JavaScript (prevents XSS theft)
  Secure    → Only sent over HTTPS connections
  SameSite  → Controls cross-site sending:
    Strict  → Never sent cross-site (most secure)
    Lax     → Sent on top-level navigations
    None    → Always sent (requires Secure)
```

---

## CORS (Cross-Origin Resource Sharing)

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("frontend", policy =>
    {
        policy.WithOrigins("https://myapp.com", "https://admin.myapp.com")
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials();
    });
});

app.UseCors("frontend");
```

```
CORS Flow:
  1. Browser on https://myapp.com calls https://api.myapp.com
  2. Browser sends preflight OPTIONS request:
     "Can https://myapp.com call your API with POST + JSON?"
  3. Server responds with CORS headers:
     "Yes, https://myapp.com is allowed"
  4. Browser sends actual request

  Without CORS headers → Browser blocks the request
```

---

## Content Types

| Content-Type                        | Format           | Use Case               |
|------------------------------------|------------------|------------------------|
| application/json                    | JSON             | REST APIs              |
| application/xml                     | XML              | SOAP, legacy APIs      |
| application/x-www-form-urlencoded   | Form data        | HTML form submissions  |
| multipart/form-data                 | Files + data     | File uploads           |
| text/plain                          | Plain text       | Simple text responses  |
| application/octet-stream            | Binary           | File downloads         |

---

## Connection Management

```
HTTP/1.0:
  New TCP connection per request → slow
  Request 1 → connect → request → response → disconnect
  Request 2 → connect → request → response → disconnect

HTTP/1.1 (Keep-Alive):
  Reuse TCP connection for multiple requests
  connect → request 1 → response 1 → request 2 → response 2 → disconnect
  → Faster, but requests are sequential (head-of-line blocking)

HTTP/2:
  Multiplex multiple requests on single connection
  connect → request 1 + request 2 + request 3 → responses arrive in any order
  → Much faster for multiple concurrent requests
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| HTTP                       | Text-based protocol for web communication        |
| HTTPS                      | HTTP encrypted with TLS                          |
| Request/Response           | Client sends request, server sends response      |
| Methods                    | GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS     |
| Status codes               | 2xx success, 4xx client error, 5xx server error  |
| Headers                    | Metadata about the request/response              |
| TLS handshake              | Certificate exchange + key agreement             |
| Cookies                    | Server-set client-side storage                   |
| CORS                       | Cross-origin access control via headers          |
| Content-Type               | Specifies the format of request/response body    |
