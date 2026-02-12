# SSL Termination

## What Is SSL Termination?

SSL termination is the process of **decrypting HTTPS traffic at the reverse proxy/load balancer** instead of at the application server. The proxy handles the computationally expensive TLS handshake, then forwards the request to backend services over plain HTTP.

```
Without SSL Termination:
  Client → HTTPS → Server 1 (handles SSL)
  Client → HTTPS → Server 2 (handles SSL)
  Client → HTTPS → Server 3 (handles SSL)
  → Each server manages certificates and TLS processing

With SSL Termination:
  Client → HTTPS → Load Balancer/Proxy → HTTP → Server 1
                                        → HTTP → Server 2
                                        → HTTP → Server 3
  → Only the proxy manages certificates
  → Backend servers run plain HTTP (simpler, faster)
```

---

## Why Terminate SSL at the Proxy?

| Benefit                  | Description                                     |
|-------------------------|--------------------------------------------------|
| Centralized certificates | Manage SSL certs in one place, not per server   |
| Better performance       | Proxy is optimized for TLS (hardware acceleration)|
| Simpler backend          | Services don't need SSL configuration           |
| Easy renewal             | Renew/rotate certs at the proxy only            |
| Inspection               | Proxy can inspect request content for routing   |

---

## SSL Termination with Nginx

```nginx
server {
    listen 443 ssl http2;
    server_name api.myapp.com;

    # SSL certificates
    ssl_certificate     /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

    # TLS settings
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 10m;

    # HSTS header
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Forward to backend over HTTP
    location / {
        proxy_pass http://backend_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto https;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name api.myapp.com;
    return 301 https://$host$request_uri;
}
```

---

## ASP.NET Core — Forwarded Headers

When your app is behind a proxy, `HttpContext.Request.Scheme` will show `http` instead of `https`. Configure forwarded headers to fix this:

```csharp
// Program.cs
builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor
                             | ForwardedHeaders.XForwardedProto;

    // Trust the proxy (required in production)
    options.KnownProxies.Add(IPAddress.Parse("10.0.0.1"));
    // Or trust all proxies in a network
    options.KnownNetworks.Add(new IPNetwork(IPAddress.Parse("10.0.0.0"), 8));
});

var app = builder.Build();

// Must be first middleware
app.UseForwardedHeaders();

// Now HttpContext.Request.Scheme correctly returns "https"
// even though the request arrived over HTTP from the proxy
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
```

### Why This Matters

```csharp
// Without forwarded headers, behind a proxy:
var scheme = HttpContext.Request.Scheme;     // "http" ← WRONG
var url = Url.Action("Callback", "Auth");   // "http://..." ← Broken redirects

// With forwarded headers:
var scheme = HttpContext.Request.Scheme;     // "https" ← CORRECT
var url = Url.Action("Callback", "Auth");   // "https://..." ← Works
```

---

## SSL Termination with YARP

YARP handles SSL termination automatically when you configure Kestrel with certificates:

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.WebHost.ConfigureKestrel(kestrel =>
{
    kestrel.ListenAnyIP(443, listenOptions =>
    {
        listenOptions.UseHttps("/certs/cert.pfx", "password");
    });
});

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();
app.MapReverseProxy();
```

---

## End-to-End Encryption (SSL Passthrough)

Sometimes you need encryption all the way to the backend (e.g., compliance):

```
SSL Termination (most common):
  Client → HTTPS → Proxy → HTTP → Backend
  ✓ Proxy can inspect/route/cache
  ✗ Internal traffic is unencrypted

SSL Passthrough:
  Client → HTTPS → Proxy → HTTPS → Backend
  ✗ Proxy can't inspect content (encrypted)
  ✓ End-to-end encryption

Re-encryption:
  Client → HTTPS → Proxy (decrypt, inspect) → HTTPS → Backend
  ✓ Proxy can inspect AND internal traffic is encrypted
  ✗ Double encryption overhead
```

```nginx
# Nginx SSL Passthrough
stream {
    upstream backend {
        server backend1:443;
        server backend2:443;
    }

    server {
        listen 443;
        proxy_pass backend;
        # No ssl_certificate — just pass through
    }
}
```

---

## Let's Encrypt (Free SSL Certificates)

### With Nginx (Certbot)

```bash
# Install certbot
apt install certbot python3-certbot-nginx

# Obtain certificate
certbot --nginx -d api.myapp.com

# Auto-renewal (cron job)
certbot renew --quiet
```

### With Docker

```yaml
services:
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
      - ./certs:/etc/letsencrypt
      - ./certbot-www:/var/www/certbot

  certbot:
    image: certbot/certbot
    volumes:
      - ./certs:/etc/letsencrypt
      - ./certbot-www:/var/www/certbot
    command: certonly --webroot -w /var/www/certbot -d api.myapp.com --agree-tos
```

---

## Security Headers

Add security headers at the proxy level:

```nginx
# Nginx security headers
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Content-Security-Policy "default-src 'self'" always;
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| SSL termination            | Decrypt HTTPS at the proxy, forward HTTP internally|
| SSL passthrough            | Proxy forwards encrypted traffic without decrypting|
| Re-encryption              | Decrypt at proxy, re-encrypt to backend          |
| Forwarded headers          | Tell the app the original scheme/IP              |
| `X-Forwarded-Proto`        | Original protocol (https)                        |
| `X-Forwarded-For`          | Original client IP                               |
| `UseForwardedHeaders()`    | ASP.NET Core middleware to read forwarded headers|
| Let's Encrypt              | Free, automated SSL certificates                 |
| Centralized certs          | Manage SSL in one place (proxy)                  |
| HSTS                       | Force browsers to always use HTTPS               |
