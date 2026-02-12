# API Gateway

## What Is an API Gateway?

An API Gateway is a **single entry point** for all client requests in a microservices architecture. It sits between clients and backend services, handling routing, authentication, rate limiting, and more — so individual services don't have to.

```
Without API Gateway:
  Mobile App → User Service (auth, rate limit)
  Mobile App → Product Service (auth, rate limit)
  Mobile App → Order Service (auth, rate limit)
  → Every service implements auth, rate limiting, CORS, etc.

With API Gateway:
  Mobile App → API Gateway (auth, rate limit, routing)
                  → User Service
                  → Product Service
                  → Order Service
  → Cross-cutting concerns handled once at the gateway
```

---

## API Gateway Responsibilities

| Responsibility         | Description                                        |
|-----------------------|-----------------------------------------------------|
| Request routing        | Route /api/users → User Service                    |
| Authentication         | Validate JWT tokens before forwarding              |
| Rate limiting          | Throttle excessive requests                        |
| Load balancing         | Distribute traffic across service instances        |
| SSL termination        | Handle HTTPS, forward HTTP internally              |
| Response caching       | Cache frequent responses at the gateway            |
| Request aggregation    | Combine responses from multiple services           |
| Protocol translation   | REST to gRPC, WebSocket handling                   |
| Logging / Monitoring   | Centralized request logging                        |
| CORS                   | Handle cross-origin policies in one place          |

---

## YARP as API Gateway

```bash
dotnet new web -n ApiGateway
cd ApiGateway
dotnet add package Yarp.ReverseProxy
```

### Full Gateway Implementation

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.Authority = builder.Configuration["Auth:Authority"];
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = builder.Configuration["Auth:Issuer"],
            ValidateAudience = true,
            ValidAudience = builder.Configuration["Auth:Audience"],
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Auth:Key"]!))
        };
    });

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("authenticated",
        p => p.RequireAuthenticatedUser());
    options.AddPolicy("admin",
        p => p.RequireRole("Admin"));
});

// Rate limiting
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("standard", opt =>
    {
        opt.PermitLimit = 100;
        opt.Window = TimeSpan.FromMinutes(1);
    });
    options.AddFixedWindowLimiter("strict", opt =>
    {
        opt.PermitLimit = 10;
        opt.Window = TimeSpan.FromMinutes(1);
    });
});

// CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("frontend", policy =>
    {
        policy.WithOrigins("https://myapp.com")
              .AllowAnyHeader()
              .AllowAnyMethod();
    });
});

// YARP
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));

// Health checks for downstream services
builder.Services.AddHealthChecks()
    .AddUrlGroup(new Uri("http://user-service:8080/health"), "user-service")
    .AddUrlGroup(new Uri("http://product-service:8080/health"), "product-service")
    .AddUrlGroup(new Uri("http://order-service:8080/health"), "order-service");

var app = builder.Build();

app.UseForwardedHeaders();
app.UseCors("frontend");
app.UseRateLimiter();
app.UseAuthentication();
app.UseAuthorization();
app.MapReverseProxy();
app.MapHealthChecks("/health");

app.Run();
```

### Gateway Route Configuration

```json
{
  "ReverseProxy": {
    "Routes": {
      "auth-route": {
        "ClusterId": "auth-cluster",
        "Match": { "Path": "/api/auth/{**catch-all}" }
      },
      "users-route": {
        "ClusterId": "users-cluster",
        "AuthorizationPolicy": "authenticated",
        "Match": { "Path": "/api/users/{**catch-all}" }
      },
      "products-public": {
        "ClusterId": "products-cluster",
        "Match": {
          "Path": "/api/products/{**catch-all}",
          "Methods": ["GET"]
        }
      },
      "products-admin": {
        "ClusterId": "products-cluster",
        "AuthorizationPolicy": "admin",
        "RateLimiterPolicy": "strict",
        "Match": {
          "Path": "/api/products/{**catch-all}",
          "Methods": ["POST", "PUT", "DELETE"]
        }
      },
      "orders-route": {
        "ClusterId": "orders-cluster",
        "AuthorizationPolicy": "authenticated",
        "RateLimiterPolicy": "standard",
        "Match": { "Path": "/api/orders/{**catch-all}" }
      }
    },
    "Clusters": {
      "auth-cluster": {
        "Destinations": {
          "auth": { "Address": "http://auth-service:8080" }
        }
      },
      "users-cluster": {
        "LoadBalancingPolicy": "RoundRobin",
        "Destinations": {
          "user1": { "Address": "http://user-service-1:8080" },
          "user2": { "Address": "http://user-service-2:8080" }
        }
      },
      "products-cluster": {
        "Destinations": {
          "product1": { "Address": "http://product-service:8080" }
        }
      },
      "orders-cluster": {
        "Destinations": {
          "order1": { "Address": "http://order-service:8080" }
        }
      }
    }
  }
}
```

---

## Request Aggregation (BFF Pattern)

Sometimes a client needs data from multiple services. The gateway combines them:

```csharp
// Custom endpoint that aggregates multiple service calls
app.MapGet("/api/dashboard", async (
    HttpClient httpClient,
    CancellationToken ct) =>
{
    var userTask = httpClient.GetFromJsonAsync<UserStats>(
        "http://user-service:8080/api/users/stats", ct);
    var orderTask = httpClient.GetFromJsonAsync<OrderStats>(
        "http://order-service:8080/api/orders/stats", ct);
    var productTask = httpClient.GetFromJsonAsync<ProductStats>(
        "http://product-service:8080/api/products/stats", ct);

    await Task.WhenAll(userTask, orderTask, productTask);

    return Results.Ok(new DashboardResponse
    {
        Users = userTask.Result,
        Orders = orderTask.Result,
        Products = productTask.Result
    });
}).RequireAuthorization("admin");
```

---

## Gateway Patterns

| Pattern                    | Description                                   |
|---------------------------|-----------------------------------------------|
| Single Gateway             | One gateway for all clients                  |
| BFF (Backend for Frontend) | Separate gateway per client type             |
| Gateway Routing             | Simple request forwarding                   |
| Gateway Aggregation         | Combine multiple service responses           |
| Gateway Offloading          | Cross-cutting concerns at gateway level     |

### BFF Pattern

```
Mobile App   → Mobile BFF Gateway   → Services
Web App      → Web BFF Gateway      → Services
Admin Panel  → Admin BFF Gateway    → Services

Each gateway is tailored to its client's needs:
  Mobile BFF: lighter payloads, fewer fields
  Web BFF: full payloads, pagination
  Admin BFF: full access, admin-only routes
```

---

## Docker Compose with Gateway

```yaml
services:
  gateway:
    build: ./src/Gateway/ApiGateway
    ports: ["5000:8080"]
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
    depends_on:
      - user-service
      - product-service
      - order-service

  user-service:
    build: ./src/Services/UserService
    expose: ["8080"]     # Internal only — not exposed to host

  product-service:
    build: ./src/Services/ProductService
    expose: ["8080"]

  order-service:
    build: ./src/Services/OrderService
    expose: ["8080"]
```

> Only the gateway exposes ports. Backend services are internal — clients can't reach them directly.

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| API Gateway                | Single entry point for all microservice requests |
| YARP                       | .NET-native reverse proxy for gateway            |
| Request routing            | Forward /api/users → User Service                |
| Authentication at gateway  | Validate tokens once, not in every service       |
| Rate limiting at gateway   | Throttle before requests hit services            |
| Request aggregation        | Combine multiple service responses               |
| BFF pattern                | Separate gateways per client type                |
| Health checks              | Monitor downstream service availability          |
| Internal services          | Backend services only accessible via gateway     |
