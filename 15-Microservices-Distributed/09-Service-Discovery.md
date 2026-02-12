# Service Discovery

## What Is Service Discovery?

In a microservices environment, service instances are **dynamic** — they start, stop, scale up, and move to different addresses. Service discovery automatically tracks where each service is running so other services can find it without hardcoding addresses.

```
Without Service Discovery:
  OrderService config: ProductService = "http://192.168.1.50:5002"
  → Server IP changes? → Everything breaks
  → New instance added? → Manual config update
  → Instance goes down? → Requests fail

With Service Discovery:
  OrderService: "I need ProductService"
  → Service Registry: "ProductService is at 10.0.0.5:8080 and 10.0.0.6:8080"
  → OrderService calls one of them
  → Instance goes down? → Registry removes it automatically
```

---

## How It Works

```
1. Service starts → Registers itself with the registry
2. Service needs another → Asks the registry for its address
3. Service goes down → Registry detects and removes it

┌──────────────┐
│   Service     │  1. Register("ProductService", "10.0.0.5:8080")
│   Registry    │  2. Discover("ProductService") → ["10.0.0.5:8080", "10.0.0.6:8080"]
│  (Consul/DNS) │  3. Health check fails → Remove "10.0.0.5:8080"
└──────┬───────┘
       │
  ┌────┴────┐──────────────┐──────────────┐
  │ User    │  Product     │  Order       │
  │ Service │  Service x2  │  Service     │
  └─────────┘──────────────┘──────────────┘
```

---

## Service Discovery Patterns

| Pattern               | How It Works                                    |
|----------------------|--------------------------------------------------|
| Client-Side Discovery | Client queries registry, picks a server         |
| Server-Side Discovery | Load balancer queries registry, routes request  |
| DNS-Based             | Services registered as DNS records              |
| Platform-Based        | Kubernetes / Docker Swarm handles it natively   |

### Client-Side Discovery

```
OrderService → "Where is ProductService?" → Registry
Registry → "10.0.0.5:8080, 10.0.0.6:8080"
OrderService → picks one → sends request to 10.0.0.5:8080
```

### Server-Side Discovery

```
OrderService → request → Load Balancer
Load Balancer → "Where is ProductService?" → Registry
Registry → "10.0.0.5:8080, 10.0.0.6:8080"
Load Balancer → picks one → forwards to 10.0.0.5:8080
```

---

## DNS-Based Discovery (Docker Compose)

Docker Compose provides **built-in service discovery** via container names:

```yaml
services:
  user-service:
    build: ./UserService
    # Accessible as "user-service" from other containers

  product-service:
    build: ./ProductService
    # Accessible as "product-service" from other containers

  order-service:
    build: ./OrderService
    environment:
      - Services__UserService=http://user-service:8080
      - Services__ProductService=http://product-service:8080
```

```csharp
// OrderService can reach other services by container name
var product = await httpClient.GetFromJsonAsync<Product>(
    "http://product-service:8080/api/products/1");
```

---

## Consul (HashiCorp)

Consul is a popular service registry with health checking:

```bash
# Run Consul
docker run -d --name consul -p 8500:8500 hashicorp/consul
```

### Register a Service

```bash
dotnet add package Consul
```

```csharp
public class ConsulRegistrationService : IHostedService
{
    private readonly IConsulClient _consul;
    private readonly string _serviceId;

    public ConsulRegistrationService(IConsulClient consul, IConfiguration config)
    {
        _consul = consul;
        _serviceId = $"product-service-{Guid.NewGuid():N}";
    }

    public async Task StartAsync(CancellationToken ct)
    {
        var registration = new AgentServiceRegistration
        {
            ID = _serviceId,
            Name = "product-service",
            Address = "product-service",
            Port = 8080,
            Check = new AgentServiceCheck
            {
                HTTP = "http://product-service:8080/health",
                Interval = TimeSpan.FromSeconds(10),
                Timeout = TimeSpan.FromSeconds(5),
                DeregisterCriticalServiceAfter = TimeSpan.FromMinutes(1)
            }
        };

        await _consul.Agent.ServiceRegister(registration, ct);
    }

    public async Task StopAsync(CancellationToken ct)
    {
        await _consul.Agent.ServiceDeregister(_serviceId, ct);
    }
}
```

### Discover a Service

```csharp
public class ServiceDiscovery
{
    private readonly IConsulClient _consul;

    public ServiceDiscovery(IConsulClient consul) => _consul = consul;

    public async Task<string?> GetServiceAddressAsync(string serviceName)
    {
        var services = await _consul.Health.Service(serviceName, passingOnly: true);

        if (services.Response.Length == 0)
            return null;

        // Simple round-robin
        var service = services.Response[Random.Shared.Next(services.Response.Length)];
        return $"http://{service.Service.Address}:{service.Service.Port}";
    }
}
```

```csharp
// Usage
var address = await _serviceDiscovery.GetServiceAddressAsync("product-service");
var product = await httpClient.GetFromJsonAsync<Product>($"{address}/api/products/1");
```

### Registration

```csharp
builder.Services.AddSingleton<IConsulClient>(new ConsulClient(config =>
{
    config.Address = new Uri("http://consul:8500");
}));

builder.Services.AddSingleton<ServiceDiscovery>();
builder.Services.AddHostedService<ConsulRegistrationService>();
```

---

## Kubernetes Service Discovery

Kubernetes has **built-in service discovery** via DNS:

```yaml
# Kubernetes Service
apiVersion: v1
kind: Service
metadata:
  name: product-service
spec:
  selector:
    app: product-service
  ports:
    - port: 80
      targetPort: 8080
```

```csharp
// Other services reach it by DNS name
var product = await httpClient.GetFromJsonAsync<Product>(
    "http://product-service/api/products/1");
// Kubernetes DNS resolves "product-service" to the right pod IPs
```

---

## HttpClient with Service Discovery

```csharp
// Named HttpClient with service discovery
builder.Services.AddHttpClient("ProductService", (sp, client) =>
{
    var discovery = sp.GetRequiredService<ServiceDiscovery>();
    var address = discovery.GetServiceAddressAsync("product-service").Result;
    client.BaseAddress = new Uri(address!);
});

// Usage
public class OrderService
{
    private readonly IHttpClientFactory _httpFactory;

    public OrderService(IHttpClientFactory httpFactory)
        => _httpFactory = httpFactory;

    public async Task<Product?> GetProductAsync(int id)
    {
        var client = _httpFactory.CreateClient("ProductService");
        return await client.GetFromJsonAsync<Product>($"/api/products/{id}");
    }
}
```

---

## Comparison

| Solution             | Pros                                  | Cons                              |
|---------------------|---------------------------------------|-----------------------------------|
| Docker Compose DNS   | Zero setup, built-in                 | Single host only, no health checks|
| Consul               | Health checks, KV store, multi-DC    | Extra infrastructure              |
| Kubernetes DNS       | Native, automatic, load balanced     | Requires Kubernetes               |
| Azure Service Fabric | Managed, built-in discovery          | Azure-specific                    |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Service discovery          | Automatically find service instances              |
| Service registry           | Central database of service addresses            |
| Registration               | Service registers itself on startup              |
| Discovery                  | Service queries registry for other services      |
| Health checking            | Registry removes unhealthy instances             |
| DNS-based                  | Container names resolve to IPs (Docker, K8s)     |
| Consul                     | Popular service registry with health checks      |
| Client-side discovery      | Client picks from available instances            |
| Server-side discovery      | Load balancer picks for the client               |
