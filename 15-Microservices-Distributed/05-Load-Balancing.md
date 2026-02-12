# Load Balancing

## What Is Load Balancing?

Load balancing distributes incoming network traffic across **multiple server instances** so no single server gets overwhelmed. It improves performance, availability, and reliability.

```
Without Load Balancer:
  All traffic → Server 1 (overloaded, crashes)

With Load Balancer:
  Traffic → Load Balancer → Server 1 (33%)
                          → Server 2 (33%)
                          → Server 3 (33%)
```

```
┌──────────┐
│  Client   │
└─────┬────┘
      ↓
┌─────────────────┐
│  Load Balancer   │
└──┬──────┬──────┬┘
   ↓      ↓      ↓
┌─────┐┌─────┐┌─────┐
│ S1  ││ S2  ││ S3  │
└─────┘└─────┘└─────┘
```

---

## Load Balancing Algorithms

| Algorithm            | How It Works                                       | Best For                    |
|---------------------|----------------------------------------------------|-----------------------------|
| Round Robin          | Rotate: S1 → S2 → S3 → S1 → S2...               | Equal-capacity servers      |
| Weighted Round Robin | Higher weight = more traffic (S1:3, S2:1)          | Different-capacity servers  |
| Least Connections    | Send to server with fewest active connections      | Variable request duration   |
| IP Hash              | Same client IP always goes to same server          | Session affinity            |
| Random               | Pick a random server                               | Simple, stateless services  |

```
Round Robin:
  Request 1 → Server 1
  Request 2 → Server 2
  Request 3 → Server 3
  Request 4 → Server 1  (back to start)

Least Connections:
  Server 1: 5 active connections
  Server 2: 2 active connections  ← next request goes here
  Server 3: 8 active connections
```

---

## Layer 4 vs Layer 7 Load Balancing

| Feature        | Layer 4 (Transport)           | Layer 7 (Application)           |
|---------------|-------------------------------|----------------------------------|
| Operates on    | TCP/UDP packets              | HTTP requests                    |
| Routing by     | IP address, port             | URL, headers, cookies, body      |
| Performance    | Faster (less processing)     | Slower (inspects content)        |
| SSL            | Pass-through or terminate    | Terminate and inspect            |
| Use case       | Simple TCP distribution      | Content-based routing            |

```
Layer 7 routing example:
  /api/users/*     → User Service cluster
  /api/products/*  → Product Service cluster
  /api/orders/*    → Order Service cluster
  /static/*        → CDN / Static file server
```

---

## Load Balancers in .NET Ecosystem

### Nginx

```nginx
# nginx.conf
upstream api_servers {
    least_conn;
    server api1:8080;
    server api2:8080;
    server api3:8080;
}

server {
    listen 80;

    location /api/ {
        proxy_pass http://api_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Docker Compose with Nginx

```yaml
services:
  nginx:
    image: nginx:alpine
    ports: ["80:80"]
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on: [api1, api2, api3]

  api1:
    build: .
    environment:
      - ASPNETCORE_URLS=http://+:8080

  api2:
    build: .
    environment:
      - ASPNETCORE_URLS=http://+:8080

  api3:
    build: .
    environment:
      - ASPNETCORE_URLS=http://+:8080
```

---

## YARP (Yet Another Reverse Proxy)

Microsoft's .NET-native reverse proxy and load balancer:

```bash
dotnet add package Yarp.ReverseProxy
```

```json
// appsettings.json
{
  "ReverseProxy": {
    "Routes": {
      "users-route": {
        "ClusterId": "users-cluster",
        "Match": { "Path": "/api/users/{**catch-all}" }
      },
      "products-route": {
        "ClusterId": "products-cluster",
        "Match": { "Path": "/api/products/{**catch-all}" }
      }
    },
    "Clusters": {
      "users-cluster": {
        "LoadBalancingPolicy": "RoundRobin",
        "Destinations": {
          "user1": { "Address": "http://user-service-1:8080" },
          "user2": { "Address": "http://user-service-2:8080" }
        }
      },
      "products-cluster": {
        "LoadBalancingPolicy": "LeastRequests",
        "Destinations": {
          "product1": { "Address": "http://product-service-1:8080" },
          "product2": { "Address": "http://product-service-2:8080" },
          "product3": { "Address": "http://product-service-3:8080" }
        }
      }
    }
  }
}
```

```csharp
// Program.cs
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

var app = builder.Build();
app.MapReverseProxy();
```

---

## Health Check Integration

Load balancers use health checks to detect unhealthy instances:

```json
{
  "Clusters": {
    "users-cluster": {
      "LoadBalancingPolicy": "RoundRobin",
      "HealthCheck": {
        "Active": {
          "Enabled": true,
          "Interval": "00:00:10",
          "Timeout": "00:00:05",
          "Path": "/health"
        }
      },
      "Destinations": {
        "user1": { "Address": "http://user-service-1:8080" },
        "user2": { "Address": "http://user-service-2:8080" }
      }
    }
  }
}
```

```
Load Balancer checks /health every 10 seconds:
  Server 1: /health → 200 OK     → Keep routing traffic ✓
  Server 2: /health → 503 Error  → Remove from rotation ✗
  Server 3: /health → 200 OK     → Keep routing traffic ✓
```

---

## Azure Load Balancer / Application Gateway

```
Azure options:
  Azure Load Balancer    → Layer 4 (TCP/UDP), simple distribution
  Azure Application Gateway → Layer 7 (HTTP), URL routing, SSL, WAF
  Azure Front Door       → Global (CDN + load balancing + WAF)
  Azure Traffic Manager  → DNS-based, geo-routing
```

---

## Sticky Sessions (Session Affinity)

Route the same user to the same server — needed if you store session state in memory:

```json
{
  "Clusters": {
    "api-cluster": {
      "SessionAffinity": {
        "Enabled": true,
        "Policy": "Cookie",
        "AffinityKeyName": ".Yarp.Affinity"
      }
    }
  }
}
```

> **Best practice**: Avoid sticky sessions. Use distributed state (Redis) so any server can handle any request.

---

## Scaling Patterns

```
Vertical Scaling (Scale Up):
  Small server (2 CPU, 4 GB) → Big server (16 CPU, 64 GB)
  Limit: hardware maximum

Horizontal Scaling (Scale Out):
  1 server → 5 servers → 20 servers (behind load balancer)
  Limit: virtually unlimited

Auto-scaling:
  CPU > 70% for 5 minutes → Add 2 more instances
  CPU < 30% for 10 minutes → Remove 1 instance
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Load balancing             | Distribute traffic across multiple servers       |
| Round Robin                | Rotate requests evenly                           |
| Least Connections          | Route to least busy server                       |
| Layer 4                    | Route by IP/port (faster)                        |
| Layer 7                    | Route by URL/headers (smarter)                   |
| YARP                       | .NET-native reverse proxy                        |
| Nginx                      | Popular reverse proxy / load balancer            |
| Health checks              | Detect and remove unhealthy servers              |
| Sticky sessions            | Same user → same server (avoid if possible)      |
| Horizontal scaling         | Add more servers behind load balancer            |
