# Microservices & Distributed Systems — Quick Revision Cheat Sheet

## Microservices Architecture
```
Monolith:       One codebase, one database, one deployment
Microservices:  Independent services, own databases, own deployments

Principles:
  → Single responsibility per service
  → Own database (no shared DB)
  → Communicate via APIs or messages
  → Deploy independently
  → Fail independently (resilience)
```

## Communication Patterns
```
Synchronous:   HTTP/REST, gRPC       → Request-response, immediate
Asynchronous:  RabbitMQ, Azure SB    → Fire-and-forget, decoupled

REST:  Simple, HTTP-based, JSON, broad compatibility
gRPC:  Fast, binary (Protobuf), streaming, code generation, service-to-service
```

## gRPC
```protobuf
service ProductService {
  rpc GetProduct (GetProductRequest) returns (ProductResponse);
  rpc StreamProducts (Empty) returns (stream ProductResponse);    // Server streaming
}
```
```csharp
// Server
public override async Task<ProductResponse> GetProduct(GetProductRequest req, ServerCallContext ctx)
    => new ProductResponse { Id = req.Id, Name = "Widget" };

// Client
builder.Services.AddGrpcClient<ProductService.ProductServiceClient>(o => o.Address = new Uri("https://..."));
var product = await _client.GetProductAsync(new GetProductRequest { Id = 1 });
```

## Message Queues (RabbitMQ / MassTransit)
```csharp
// MassTransit setup
builder.Services.AddMassTransit(x => {
    x.AddConsumer<OrderCreatedConsumer>();
    x.UsingRabbitMq((ctx, cfg) => { cfg.Host("rabbitmq"); cfg.ConfigureEndpoints(ctx); });
});

// Publish
await _publishEndpoint.Publish(new OrderCreatedEvent { OrderId = id });

// Consume
public class OrderCreatedConsumer : IConsumer<OrderCreatedEvent> {
    public async Task Consume(ConsumeContext<OrderCreatedEvent> ctx) { /* process */ }
}
```

## CAP Theorem
```
C — Consistency:   Every read gets the latest write
A — Availability:  Every request gets a response
P — Partition Tolerance: System works despite network failures

Pick 2: CP (consistent but may reject requests) or AP (available but may return stale data)
Most microservices choose AP with eventual consistency.
```

## Load Balancing
```
Round Robin         → Rotate evenly (S1 → S2 → S3 → S1)
Least Connections   → Route to least busy server
Layer 4 (TCP)       → Fast, route by IP/port
Layer 7 (HTTP)      → Smart, route by URL/headers

YARP:  .NET-native, config-driven, middleware-based
Nginx: High-performance, config-file, general-purpose
```

## Reverse Proxy & API Gateway
```
Reverse Proxy:  Route requests to backend services, SSL termination
API Gateway:    Reverse proxy + auth + rate limiting + aggregation

YARP config: Routes (path matching) → Clusters (destinations + load balancing)
BFF Pattern:  Mobile Gateway, Web Gateway, Admin Gateway (per client type)
```

## SSL Termination
```
Client → HTTPS → Proxy → HTTP → Backend
Proxy handles TLS, backend runs plain HTTP (simpler, faster)
app.UseForwardedHeaders();   // Trust proxy's X-Forwarded-Proto/For
```

## Service Discovery
```
Docker Compose DNS:  Container names resolve automatically
Consul:              Service registry + health checks
Kubernetes DNS:      Built-in, automatic, load balanced
```

## Saga Pattern
```
Choreography:  Services react to events (no coordinator)
  OrderCreated → Reserve Items → ItemsReserved → Charge Payment → Confirm Order

Orchestration: Central coordinator directs flow
  Orchestrator → "Reserve items" → "Charge payment" → "Confirm order"

Compensation:  Undo steps on failure (release items, cancel order)
```

## Outbox Pattern
```
Problem:  Save to DB + publish event = two operations, can fail partially
Solution: Save entity + outbox message in ONE transaction
          Background worker reads outbox → publishes to message broker

MassTransit: builder.Services.AddMassTransit(x => x.AddEntityFrameworkOutbox<AppDbContext>(...));
```
