# gRPC (Google Remote Procedure Call)

## What Is gRPC?

gRPC is a high-performance, open-source RPC framework that uses **Protocol Buffers (protobuf)** for serialization and **HTTP/2** for transport. It's designed for efficient service-to-service communication in microservices.

```
REST vs gRPC:
  REST:
    POST /api/orders HTTP/1.1
    Content-Type: application/json
    { "productId": 5, "quantity": 2 }        ← Text-based, human-readable

  gRPC:
    OrderService.CreateOrder(request)         ← Binary, strongly-typed
    Serialized with Protocol Buffers          ← 10x smaller than JSON
    Transported over HTTP/2                   ← Multiplexed, fast
```

```
┌──────────────┐         HTTP/2 + Protobuf        ┌──────────────┐
│  Order        │  ──── CreateOrder(request) ───→  │  Product      │
│  Service      │  ←─── OrderResponse ──────────  │  Service      │
│  (gRPC Client)│                                  │  (gRPC Server)│
└──────────────┘                                  └──────────────┘
```

---

## Why gRPC?

| Feature              | REST (JSON/HTTP)              | gRPC (Protobuf/HTTP2)           |
|---------------------|-------------------------------|---------------------------------|
| Serialization        | JSON (text, larger)          | Protobuf (binary, ~10x smaller)|
| Transport            | HTTP/1.1                     | HTTP/2 (multiplexed)           |
| Contract             | OpenAPI (optional)           | .proto file (required, strict) |
| Code generation      | Optional (NSwag)             | Built-in from .proto           |
| Streaming            | Limited (SSE, WebSocket)     | Native (client, server, bidirectional) |
| Performance          | Good                         | Excellent                      |
| Browser support      | Full                         | Limited (needs gRPC-Web)       |
| Human readable       | Yes (JSON)                   | No (binary)                    |

---

## Protocol Buffers (.proto)

The `.proto` file defines the service contract — shared between client and server:

```protobuf
// Protos/product.proto
syntax = "proto3";

option csharp_namespace = "ProductService.Grpc";

package product;

// Service definition
service ProductService {
  rpc GetProduct (GetProductRequest) returns (ProductResponse);
  rpc GetAllProducts (GetAllProductsRequest) returns (ProductListResponse);
  rpc CreateProduct (CreateProductRequest) returns (ProductResponse);
  rpc UpdateProduct (UpdateProductRequest) returns (ProductResponse);
  rpc DeleteProduct (DeleteProductRequest) returns (DeleteProductResponse);
}

// Messages
message GetProductRequest {
  int32 id = 1;
}

message GetAllProductsRequest {
  int32 page = 1;
  int32 page_size = 2;
}

message CreateProductRequest {
  string name = 1;
  double price = 2;
  string category = 3;
}

message UpdateProductRequest {
  int32 id = 1;
  string name = 2;
  double price = 3;
}

message DeleteProductRequest {
  int32 id = 1;
}

message ProductResponse {
  int32 id = 1;
  string name = 2;
  double price = 3;
  string category = 4;
}

message ProductListResponse {
  repeated ProductResponse products = 1;
  int32 total_count = 2;
}

message DeleteProductResponse {
  bool success = 1;
}
```

---

## gRPC Server (ASP.NET Core)

### Setup

```bash
dotnet new grpc -n ProductService
# Or add to existing project:
dotnet add package Grpc.AspNetCore
```

### Project File

```xml
<ItemGroup>
  <Protobuf Include="Protos\product.proto" GrpcServices="Server" />
</ItemGroup>
```

### Service Implementation

```csharp
public class ProductGrpcService : ProductService.ProductServiceBase
{
    private readonly AppDbContext _db;

    public ProductGrpcService(AppDbContext db) => _db = db;

    public override async Task<ProductResponse> GetProduct(
        GetProductRequest request, ServerCallContext context)
    {
        var product = await _db.Products.FindAsync(request.Id);

        if (product is null)
            throw new RpcException(new Status(
                StatusCode.NotFound, $"Product {request.Id} not found"));

        return new ProductResponse
        {
            Id = product.Id,
            Name = product.Name,
            Price = (double)product.Price,
            Category = product.Category
        };
    }

    public override async Task<ProductListResponse> GetAllProducts(
        GetAllProductsRequest request, ServerCallContext context)
    {
        var products = await _db.Products
            .Skip((request.Page - 1) * request.PageSize)
            .Take(request.PageSize)
            .ToListAsync();

        var response = new ProductListResponse
        {
            TotalCount = await _db.Products.CountAsync()
        };

        response.Products.AddRange(products.Select(p => new ProductResponse
        {
            Id = p.Id,
            Name = p.Name,
            Price = (double)p.Price,
            Category = p.Category
        }));

        return response;
    }

    public override async Task<ProductResponse> CreateProduct(
        CreateProductRequest request, ServerCallContext context)
    {
        var product = new Product
        {
            Name = request.Name,
            Price = (decimal)request.Price,
            Category = request.Category
        };

        _db.Products.Add(product);
        await _db.SaveChangesAsync();

        return new ProductResponse
        {
            Id = product.Id,
            Name = product.Name,
            Price = (double)product.Price,
            Category = product.Category
        };
    }
}
```

### Registration

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddGrpc();

var app = builder.Build();
app.MapGrpcService<ProductGrpcService>();
app.Run();
```

---

## gRPC Client

### Setup

```bash
dotnet add package Grpc.Net.Client
dotnet add package Google.Protobuf
dotnet add package Grpc.Tools
```

```xml
<ItemGroup>
  <Protobuf Include="Protos\product.proto" GrpcServices="Client" />
</ItemGroup>
```

### Typed Client

```csharp
// Register gRPC client
builder.Services.AddGrpcClient<ProductService.ProductServiceClient>(options =>
{
    options.Address = new Uri("https://product-service:5001");
});

// Usage
public class OrderService
{
    private readonly ProductService.ProductServiceClient _productClient;

    public OrderService(ProductService.ProductServiceClient productClient)
        => _productClient = productClient;

    public async Task<ProductResponse> GetProductAsync(int id)
    {
        return await _productClient.GetProductAsync(
            new GetProductRequest { Id = id });
    }
}
```

---

## Streaming

### Server Streaming (server sends multiple responses)

```protobuf
service ProductService {
  rpc StreamProducts (GetAllProductsRequest) returns (stream ProductResponse);
}
```

```csharp
// Server
public override async Task StreamProducts(
    GetAllProductsRequest request,
    IServerStreamWriter<ProductResponse> responseStream,
    ServerCallContext context)
{
    await foreach (var product in _db.Products.AsAsyncEnumerable())
    {
        await responseStream.WriteAsync(new ProductResponse
        {
            Id = product.Id,
            Name = product.Name,
            Price = (double)product.Price
        });
    }
}

// Client
var stream = _client.StreamProducts(new GetAllProductsRequest());
await foreach (var product in stream.ResponseStream.ReadAllAsync())
{
    Console.WriteLine($"{product.Name}: ${product.Price}");
}
```

### Client Streaming (client sends multiple requests)

```protobuf
service ProductService {
  rpc UploadProducts (stream CreateProductRequest) returns (UploadResult);
}
```

### Bidirectional Streaming

```protobuf
service ChatService {
  rpc Chat (stream ChatMessage) returns (stream ChatMessage);
}
```

```csharp
// Bidirectional
using var call = _client.Chat();

// Send messages
_ = Task.Run(async () =>
{
    foreach (var message in messages)
    {
        await call.RequestStream.WriteAsync(message);
    }
    await call.RequestStream.CompleteAsync();
});

// Receive messages
await foreach (var response in call.ResponseStream.ReadAllAsync())
{
    Console.WriteLine($"Received: {response.Text}");
}
```

---

## Error Handling

```csharp
// Server — throw RpcException with status codes
public override async Task<ProductResponse> GetProduct(
    GetProductRequest request, ServerCallContext context)
{
    if (request.Id <= 0)
        throw new RpcException(new Status(
            StatusCode.InvalidArgument, "ID must be positive"));

    var product = await _db.Products.FindAsync(request.Id);

    if (product is null)
        throw new RpcException(new Status(
            StatusCode.NotFound, $"Product {request.Id} not found"));

    return MapToResponse(product);
}

// Client — catch RpcException
try
{
    var product = await _client.GetProductAsync(new GetProductRequest { Id = 999 });
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.NotFound)
{
    Console.WriteLine($"Not found: {ex.Status.Detail}");
}
```

```
gRPC Status Codes:
  OK               → Success
  NotFound         → Resource doesn't exist
  InvalidArgument  → Bad input
  PermissionDenied → Not authorized
  Unauthenticated  → No credentials
  Internal         → Server error
  Unavailable      → Service temporarily down
  DeadlineExceeded → Timeout
```

---

## gRPC-Web (Browser Support)

Browsers can't use HTTP/2 gRPC directly. gRPC-Web is a compatibility layer:

```bash
dotnet add package Grpc.AspNetCore.Web
```

```csharp
var app = builder.Build();
app.UseGrpcWeb();
app.MapGrpcService<ProductGrpcService>().EnableGrpcWeb();
```

---

## When to Use gRPC

```
Use gRPC for:
  ✓ Service-to-service communication (microservices)
  ✓ High-performance, low-latency calls
  ✓ Streaming data (real-time feeds, file transfer)
  ✓ Polyglot environments (proto generates code for any language)

Use REST for:
  ✓ Public APIs consumed by browsers
  ✓ Simple CRUD operations
  ✓ Human-readable debugging
  ✓ Broad client compatibility
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| gRPC                       | High-performance RPC using Protobuf + HTTP/2     |
| Protocol Buffers           | Binary serialization format (~10x smaller than JSON) |
| .proto file                | Service contract shared between client and server |
| Code generation            | Auto-generate client/server code from .proto     |
| Server streaming           | Server sends multiple responses                  |
| Client streaming           | Client sends multiple requests                   |
| Bidirectional streaming    | Both stream simultaneously                       |
| RpcException               | gRPC error handling with status codes            |
| gRPC-Web                   | Browser compatibility layer                      |
| Deadline                   | Client-specified timeout for the call            |
