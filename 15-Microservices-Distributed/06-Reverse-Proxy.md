# Reverse Proxy (YARP, Nginx)

## What Is a Reverse Proxy?

A reverse proxy sits **between clients and your backend servers**, forwarding requests and returning responses. Clients talk to the proxy, not directly to your services.

```
Without Reverse Proxy:
  Client → https://api1.myapp.com:5001  (User Service)
  Client → https://api2.myapp.com:5002  (Product Service)
  Client → https://api3.myapp.com:5003  (Order Service)
  → Client must know all service addresses

With Reverse Proxy:
  Client → https://api.myapp.com  (single entry point)
    /api/users/*    → User Service (internal)
    /api/products/* → Product Service (internal)
    /api/orders/*   → Order Service (internal)
  → Client only knows one URL
```

---

## Why Use a Reverse Proxy?

| Feature              | Description                                       |
|---------------------|---------------------------------------------------|
| Single entry point   | One URL for clients, routes internally           |
| SSL termination      | Handle HTTPS at the proxy, HTTP internally       |
| Load balancing       | Distribute traffic across instances              |
| Caching              | Cache responses at the proxy level               |
| Compression          | Compress responses before sending to client      |
| Rate limiting        | Throttle requests before they hit your services  |
| Security             | Hide internal topology, add WAF rules            |
| Request routing      | Route by URL, header, method to different services|

---

## YARP (Yet Another Reverse Proxy)

Microsoft's .NET-native reverse proxy — runs as an ASP.NET Core middleware:

### Setup

```bash
dotnet new web -n ApiGateway
cd ApiGateway
dotnet add package Yarp.ReverseProxy
```

### Configuration

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();

app.MapReverseProxy();
app.Run();
```

```json
// appsettings.json
{
  "ReverseProxy": {
    "Routes": {
      "users-route": {
        "ClusterId": "users-cluster",
        "Match": {
          "Path": "/api/users/{**catch-all}"
        }
      },
      "products-route": {
        "ClusterId": "products-cluster",
        "Match": {
          "Path": "/api/products/{**catch-all}"
        }
      },
      "orders-route": {
        "ClusterId": "orders-cluster",
        "Match": {
          "Path": "/api/orders/{**catch-all}"
        }
      },
      "auth-route": {
        "ClusterId": "auth-cluster",
        "Match": {
          "Path": "/api/auth/{**catch-all}"
        }
      }
    },
    "Clusters": {
      "users-cluster": {
        "Destinations": {
          "user-service": {
            "Address": "http://user-service:8080"
          }
        }
      },
      "products-cluster": {
        "LoadBalancingPolicy": "RoundRobin",
        "Destinations": {
          "product-1": { "Address": "http://product-service-1:8080" },
          "product-2": { "Address": "http://product-service-2:8080" }
        }
      },
      "orders-cluster": {
        "Destinations": {
          "order-service": {
            "Address": "http://order-service:8080"
          }
        }
      },
      "auth-cluster": {
        "Destinations": {
          "auth-service": {
            "Address": "http://auth-service:8080"
          }
        }
      }
    }
  }
}
```

### YARP with Transforms

```csharp
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"))
    .AddTransforms(transforms =>
    {
        // Add custom header to all proxied requests
        transforms.AddRequestHeader("X-Forwarded-By", "YARP-Gateway");

        // Strip path prefix
        transforms.AddPathRemovePrefix("/api/v1");
    });
```

### YARP with Authentication

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => { /* JWT config */ });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("authenticated", p => p.RequireAuthenticatedUser());
});

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
app.MapReverseProxy();
```

```json
{
  "Routes": {
    "protected-route": {
      "ClusterId": "orders-cluster",
      "AuthorizationPolicy": "authenticated",
      "Match": { "Path": "/api/orders/{**catch-all}" }
    },
    "public-route": {
      "ClusterId": "products-cluster",
      "AuthorizationPolicy": "anonymous",
      "Match": { "Path": "/api/products/{**catch-all}" }
    }
  }
}
```

### YARP with Rate Limiting

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("api-limit", opt =>
    {
        opt.PermitLimit = 100;
        opt.Window = TimeSpan.FromMinutes(1);
    });
});

app.UseRateLimiter();
app.MapReverseProxy();
```

```json
{
  "Routes": {
    "rate-limited-route": {
      "ClusterId": "api-cluster",
      "RateLimiterPolicy": "api-limit",
      "Match": { "Path": "/api/{**catch-all}" }
    }
  }
}
```

---

## Nginx as Reverse Proxy

### Basic Configuration

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    upstream user_service {
        server user-service:8080;
    }

    upstream product_service {
        server product-service-1:8080;
        server product-service-2:8080;
    }

    upstream order_service {
        server order-service:8080;
    }

    server {
        listen 80;
        server_name api.myapp.com;

        # SSL redirect
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        server_name api.myapp.com;

        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;

        # Compression
        gzip on;
        gzip_types application/json text/plain;

        # Route to services
        location /api/users/ {
            proxy_pass http://user_service;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location /api/products/ {
            proxy_pass http://product_service;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        location /api/orders/ {
            proxy_pass http://order_service;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
        }

        # Rate limiting
        limit_req_zone $binary_remote_addr zone=api:10m rate=100r/m;
        location /api/ {
            limit_req zone=api burst=20;
        }
    }
}
```

---

## SSL Termination

The proxy handles HTTPS — backend services use plain HTTP:

```
Client → HTTPS (443) → Reverse Proxy → HTTP (8080) → Service

Benefits:
  ✓ SSL certificates managed in one place
  ✓ Backend services don't need SSL configuration
  ✓ Proxy handles TLS handshake (CPU-intensive)
  ✓ Internal traffic on trusted network (no encryption needed)
```

```csharp
// ASP.NET Core: trust the proxy's forwarded headers
builder.Services.Configure<ForwardedHeadersOptions>(options =>
{
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor
                             | ForwardedHeaders.XForwardedProto;
});

app.UseForwardedHeaders();
```

---

## YARP vs Nginx

| Feature             | YARP                        | Nginx                         |
|--------------------|-----------------------------|---------------------------------|
| Language            | C# / .NET                  | C / config files                |
| Configuration       | JSON or code                | nginx.conf                      |
| Custom middleware   | Full ASP.NET Core pipeline | Lua scripts (limited)           |
| Authentication      | ASP.NET Core auth           | Basic/external modules          |
| Performance         | Very good                   | Excellent                       |
| Dynamic config      | Yes (reload from code/DB)  | Requires reload signal          |
| .NET integration    | Native                      | External process                |
| Best for            | .NET teams, custom logic   | General purpose, static config  |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Reverse proxy              | Intermediary between clients and backend services|
| YARP                       | .NET-native reverse proxy (ASP.NET Core middleware)|
| Nginx                      | High-performance reverse proxy and web server    |
| SSL termination            | Proxy handles HTTPS, backends use HTTP           |
| Path-based routing         | /api/users → User Service, /api/products → Product Service |
| Forwarded headers          | X-Forwarded-For, X-Forwarded-Proto               |
| Load balancing             | Built into both YARP and Nginx                   |
| Rate limiting              | Throttle at the gateway level                    |
| Authentication at gateway  | Validate tokens before routing to services       |
