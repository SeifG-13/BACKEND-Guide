# gRPC Communication

## What Is gRPC?

gRPC is a **high-performance, strongly-typed RPC (Remote Procedure Call) framework**. Instead of sending JSON over HTTP like REST, gRPC uses Protocol Buffers (protobuf) for serialization and HTTP/2 for transport — making it significantly faster.

```
REST:
  Client → HTTP/1.1 POST /api/products/1 → JSON body → Server
  Text-based, human-readable, larger payload

gRPC:
  Client → HTTP/2 ProductService.GetProduct(1) → Binary protobuf → Server
  Binary, strongly-typed, smaller payload, streaming support
```

---

## gRPC vs REST

| Feature             | REST                    | gRPC                        |
|--------------------|-------------------------|-----------------------------|
| Protocol            | HTTP/1.1 or HTTP/2     | HTTP/2 only                 |
| Format              | JSON (text)            | Protocol Buffers (binary)   |
| Contract            | OpenAPI/Swagger (loose)| .proto files (strict)       |
| Code generation     | Optional               | Automatic (from .proto)     |
| Streaming           | Limited (SSE)          | Full bidirectional          |
| Performance         | Good                   | ~10x faster serialization   |
| Browser support     | Full                   | Needs gRPC-Web proxy        |
| Best for            | Public APIs, web apps  | Service-to-service, internal|

---

## Setup

### 1. Create gRPC Service

```bash
dotnet new grpc -n ProductService.Grpc
```

### 2. Define the Contract (.proto)

```protobuf
// Protos/product.proto
syntax = "proto3";

option csharp_namespace = "ProductService.Grpc";

package product;

// Service definition
service ProductGrpc {
  rpc GetProduct (GetProductRequest) returns (ProductResponse);
  rpc GetProducts (GetProductsRequest) returns (ProductListResponse);
  rpc CreateProduct (CreateProductRequest) returns (ProductResponse);
  rpc UpdateProduct (UpdateProductRequest) returns (ProductResponse);
  rpc DeleteProduct (DeleteProductRequest) returns (Empty);

  // Server streaming
  rpc GetProductStream (GetProductsRequest) returns (stream ProductResponse);
}

// Messages
message GetProductRequest {
  int32 id = 1;
}

message GetProductsRequest {
  int32 page = 1;
  int32 page_size = 2;
  string category = 3;
}

message CreateProductRequest {
  string name = 1;
  double price = 2;
  int32 category_id = 3;
  string description = 4;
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
  string category_name = 4;
  string created_at = 5;
}

message ProductListResponse {
  repeated ProductResponse products = 1;
  int32 total_count = 2;
}

message Empty {}
```

### 3. Add .proto to Project

```xml
<!-- ProductService.Grpc.csproj -->
<ItemGroup>
  <Protobuf Include="Protos\product.proto" GrpcServices="Server" />
</ItemGroup>
```

---

## gRPC Server Implementation

```csharp
public class ProductGrpcService : ProductGrpc.ProductGrpcBase
{
    private readonly IProductService _productService;
    private readonly ILogger<ProductGrpcService> _logger;

    public ProductGrpcService(
        IProductService productService,
        ILogger<ProductGrpcService> logger)
    {
        _productService = productService;
        _logger = logger;
    }

    public override async Task<ProductResponse> GetProduct(
        GetProductRequest request, ServerCallContext context)
    {
        var product = await _productService.GetByIdAsync(request.Id);

        if (product is null)
            throw new RpcException(new Status(StatusCode.NotFound,
                $"Product {request.Id} not found"));

        return MapToResponse(product);
    }

    public override async Task<ProductListResponse> GetProducts(
        GetProductsRequest request, ServerCallContext context)
    {
        var (products, total) = await _productService.GetPagedAsync(
            request.Page, request.PageSize, request.Category);

        return new ProductListResponse
        {
            TotalCount = total,
            Products = { products.Select(MapToResponse) }
        };
    }

    public override async Task<ProductResponse> CreateProduct(
        CreateProductRequest request, ServerCallContext context)
    {
        var product = await _productService.CreateAsync(new CreateProductDto(
            request.Name, (decimal)request.Price, request.CategoryId, request.Description));

        return MapToResponse(product);
    }

    // Server streaming
    public override async Task GetProductStream(
        GetProductsRequest request,
        IServerStreamWriter<ProductResponse> responseStream,
        ServerCallContext context)
    {
        var products = await _productService.GetAllAsync();

        foreach (var product in products)
        {
            if (context.CancellationToken.IsCancellationRequested)
                break;

            await responseStream.WriteAsync(MapToResponse(product));
            await Task.Delay(100); // Simulate streaming delay
        }
    }

    private static ProductResponse MapToResponse(ProductDto p) => new()
    {
        Id = p.Id,
        Name = p.Name,
        Price = (double)p.Price,
        CategoryName = p.CategoryName ?? "",
        CreatedAt = p.CreatedAt.ToString("O")
    };
}
```

### Register gRPC Server

```csharp
// Program.cs (Server)
builder.Services.AddGrpc();

var app = builder.Build();

app.MapGrpcService<ProductGrpcService>();
```

---

## gRPC Client

### Install Client Package

```bash
dotnet add package Grpc.Net.Client
dotnet add package Google.Protobuf
dotnet add package Grpc.Tools
```

### Add .proto as Client

```xml
<!-- OrderService.csproj -->
<ItemGroup>
  <Protobuf Include="Protos\product.proto" GrpcServices="Client" />
</ItemGroup>
```

### Register gRPC Client

```csharp
// Program.cs (Client — e.g., OrderService)
builder.Services.AddGrpcClient<ProductGrpc.ProductGrpcClient>(options =>
{
    options.Address = new Uri("https://localhost:5002");
});
```

### Use the Client

```csharp
public class OrderService
{
    private readonly ProductGrpc.ProductGrpcClient _productClient;

    public OrderService(ProductGrpc.ProductGrpcClient productClient)
        => _productClient = productClient;

    public async Task<Order> CreateOrderAsync(CreateOrderDto dto)
    {
        // Call ProductService via gRPC
        var product = await _productClient.GetProductAsync(
            new GetProductRequest { Id = dto.ProductId });

        var order = new Order
        {
            ProductId = product.Id,
            ProductName = product.Name,
            Price = (decimal)product.Price,
            Quantity = dto.Quantity,
            Total = (decimal)product.Price * dto.Quantity
        };

        // Save order...
        return order;
    }
}
```

---

## Streaming

### Server Streaming (server sends multiple responses)

```csharp
// Client consuming a stream
using var call = _productClient.GetProductStream(
    new GetProductsRequest { Page = 1, PageSize = 100 });

await foreach (var product in call.ResponseStream.ReadAllAsync())
{
    Console.WriteLine($"Received: {product.Name} - ${product.Price}");
}
```

### Bidirectional Streaming

```protobuf
service Chat {
  rpc ChatStream (stream ChatMessage) returns (stream ChatMessage);
}
```

```csharp
// Both client and server send messages simultaneously
using var call = _chatClient.ChatStream();

// Send messages
_ = Task.Run(async () =>
{
    await call.RequestStream.WriteAsync(new ChatMessage { Text = "Hello" });
    await call.RequestStream.WriteAsync(new ChatMessage { Text = "How are you?" });
    await call.RequestStream.CompleteAsync();
});

// Receive messages
await foreach (var message in call.ResponseStream.ReadAllAsync())
{
    Console.WriteLine($"Server: {message.Text}");
}
```

---

## Error Handling

```csharp
// Server — throw RpcException with status codes
throw new RpcException(new Status(StatusCode.NotFound, "Product not found"));
throw new RpcException(new Status(StatusCode.InvalidArgument, "Price must be positive"));
throw new RpcException(new Status(StatusCode.PermissionDenied, "Admin role required"));

// Client — catch RpcException
try
{
    var product = await _productClient.GetProductAsync(
        new GetProductRequest { Id = 999 });
}
catch (RpcException ex) when (ex.StatusCode == StatusCode.NotFound)
{
    // Handle not found
}
catch (RpcException ex)
{
    _logger.LogError("gRPC error: {Status} - {Message}",
        ex.StatusCode, ex.Message);
}
```

---

## Authentication

```csharp
// Server: require auth
builder.Services.AddAuthorization();
app.MapGrpcService<ProductGrpcService>().RequireAuthorization();

// Client: send JWT token
builder.Services.AddGrpcClient<ProductGrpc.ProductGrpcClient>(options =>
{
    options.Address = new Uri("https://localhost:5002");
})
.AddCallCredentials(async (context, metadata) =>
{
    var token = await GetAccessTokenAsync();
    metadata.Add("Authorization", $"Bearer {token}");
});
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| gRPC                       | High-performance RPC framework using HTTP/2      |
| Protocol Buffers           | Binary serialization format (.proto files)       |
| Code generation            | Auto-generate client/server code from .proto     |
| Server streaming           | Server sends multiple responses                  |
| Bidirectional streaming    | Both sides send messages simultaneously          |
| RpcException               | gRPC error handling with status codes            |
| Best for                   | Service-to-service, internal microservices       |
| Not for                    | Browser clients (use REST or gRPC-Web)           |
