# SOAP (Simple Object Access Protocol)

## What Is SOAP?

SOAP is a **protocol** for exchanging structured messages between services using XML. Unlike REST (which is an architectural style), SOAP is a strict specification with built-in standards for security, transactions, and reliability.

```
REST vs SOAP at a glance:
  REST: GET /api/products/5 → JSON response
  SOAP: POST /ProductService → XML envelope → XML response

REST:
  { "id": 5, "name": "Laptop", "price": 999.99 }

SOAP:
  <soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
    <soap:Body>
      <GetProductResponse>
        <Product>
          <Id>5</Id>
          <Name>Laptop</Name>
          <Price>999.99</Price>
        </Product>
      </GetProductResponse>
    </soap:Body>
  </soap:Envelope>
```

---

## SOAP Message Structure

```xml
<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <!-- Optional: metadata, auth, routing -->
  <soap:Header>
    <AuthToken>abc123</AuthToken>
  </soap:Header>

  <!-- Required: the actual request/response data -->
  <soap:Body>
    <GetProduct xmlns="http://myapp.com/services">
      <ProductId>5</ProductId>
    </GetProduct>
  </soap:Body>
</soap:Envelope>
```

```
SOAP Envelope structure:
  ┌──────────────────────┐
  │ Envelope             │
  │  ┌──────────────────┐│
  │  │ Header (optional)││  ← Auth, routing, metadata
  │  └──────────────────┘│
  │  ┌──────────────────┐│
  │  │ Body (required)  ││  ← Request/Response data
  │  │                  ││
  │  │  ┌──────────────┐││
  │  │  │ Fault (error)│││  ← Error details (if failed)
  │  │  └──────────────┘││
  │  └──────────────────┘│
  └──────────────────────┘
```

---

## WSDL (Web Services Description Language)

WSDL is an XML document that describes a SOAP service — its operations, message formats, and endpoints:

```
WSDL describes:
  What operations are available?    → GetProduct, CreateOrder
  What are the input/output types? → ProductId (int) → Product (object)
  Where is the service?            → http://myapp.com/ProductService.svc
  What protocol?                   → SOAP over HTTP

Client tools read WSDL to auto-generate proxy classes.
```

---

## SOAP in .NET — WCF (Legacy)

WCF (Windows Communication Foundation) was the primary .NET SOAP framework:

### Service Contract

```csharp
[ServiceContract]
public interface IProductService
{
    [OperationContract]
    Product GetProduct(int id);

    [OperationContract]
    List<Product> GetAllProducts();

    [OperationContract]
    int CreateProduct(Product product);
}

[DataContract]
public class Product
{
    [DataMember] public int Id { get; set; }
    [DataMember] public string Name { get; set; } = default!;
    [DataMember] public decimal Price { get; set; }
}
```

---

## SOAP in .NET — CoreWCF (Modern)

CoreWCF brings WCF-style SOAP services to .NET 6+:

```bash
dotnet add package CoreWCF.Primitives
dotnet add package CoreWCF.Http
```

### Service Implementation

```csharp
[ServiceContract]
public interface ICalculatorService
{
    [OperationContract]
    int Add(int a, int b);

    [OperationContract]
    int Multiply(int a, int b);
}

public class CalculatorService : ICalculatorService
{
    public int Add(int a, int b) => a + b;
    public int Multiply(int a, int b) => a * b;
}
```

### Hosting

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddServiceModelServices();
builder.Services.AddServiceModelMetadata();
builder.Services.AddSingleton<IServiceBehavior, UseRequestHeadersForMetadataAddressBehavior>();

var app = builder.Build();

app.UseServiceModel(serviceBuilder =>
{
    serviceBuilder.AddService<CalculatorService>();
    serviceBuilder.AddServiceEndpoint<CalculatorService, ICalculatorService>(
        new BasicHttpBinding(), "/CalculatorService.svc");

    var serviceMetadataBehavior = app.Services.GetRequiredService<ServiceMetadataBehavior>();
    serviceMetadataBehavior.HttpGetEnabled = true;
});

app.Run();
```

---

## Consuming a SOAP Service

### Using Connected Services (Visual Studio)

```
1. Right-click project → Add → Connected Service
2. Choose "Microsoft WCF Web Service Reference Provider"
3. Enter WSDL URL: http://example.com/Service.svc?wsdl
4. Visual Studio generates proxy classes automatically
```

### Manual HttpClient Approach

```csharp
public class SoapClient
{
    private readonly HttpClient _httpClient;

    public SoapClient(HttpClient httpClient) => _httpClient = httpClient;

    public async Task<string> GetProductAsync(int productId)
    {
        var soapRequest = $@"<?xml version=""1.0"" encoding=""utf-8""?>
            <soap:Envelope xmlns:soap=""http://schemas.xmlsoap.org/soap/envelope/""
                           xmlns:srv=""http://myapp.com/services"">
                <soap:Body>
                    <srv:GetProduct>
                        <srv:ProductId>{productId}</srv:ProductId>
                    </srv:GetProduct>
                </soap:Body>
            </soap:Envelope>";

        var content = new StringContent(soapRequest, Encoding.UTF8, "text/xml");
        content.Headers.Add("SOAPAction", "http://myapp.com/services/GetProduct");

        var response = await _httpClient.PostAsync("/ProductService.svc", content);
        return await response.Content.ReadAsStringAsync();
    }
}
```

---

## SOAP Fault (Error Handling)

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <soap:Fault>
      <faultcode>soap:Client</faultcode>
      <faultstring>Product not found</faultstring>
      <detail>
        <ErrorInfo>
          <Code>PRODUCT_404</Code>
          <Message>No product with ID 999 exists</Message>
        </ErrorInfo>
      </detail>
    </soap:Fault>
  </soap:Body>
</soap:Envelope>
```

```
Fault codes:
  soap:Client  → Client sent a bad request
  soap:Server  → Server failed to process
  soap:MustUnderstand → Required header not understood
```

---

## REST vs SOAP

| Feature              | REST                          | SOAP                             |
|---------------------|-------------------------------|----------------------------------|
| Protocol             | Architectural style over HTTP | Strict protocol (XML-based)     |
| Data format          | JSON, XML, any               | XML only                        |
| Transport            | HTTP                          | HTTP, SMTP, TCP, MQ            |
| Contract             | OpenAPI/Swagger (optional)   | WSDL (required)                 |
| Security             | HTTPS, OAuth, JWT            | WS-Security (built-in)         |
| Transactions         | Not built-in                 | WS-AtomicTransaction           |
| State                | Stateless                    | Can be stateful                 |
| Performance          | Lightweight (JSON)           | Heavier (XML overhead)         |
| Tooling              | Broad (any HTTP client)      | Code generation from WSDL      |
| Best for             | Web APIs, mobile, SPAs       | Enterprise, banking, compliance |

---

## When to Use SOAP

```
Use SOAP when:
  ✓ Enterprise integration requiring strict contracts (WSDL)
  ✓ Built-in WS-Security for message-level encryption
  ✓ ACID transactions across services (WS-AtomicTransaction)
  ✓ Reliable messaging with WS-ReliableMessaging
  ✓ Integrating with legacy systems that only speak SOAP
  ✓ Compliance requirements mandate it (banking, government)

Use REST when:
  ✓ Building web/mobile APIs
  ✓ Performance matters (JSON is smaller than XML)
  ✓ Simplicity is preferred
  ✓ Public-facing APIs
  ✓ Microservices communication
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| SOAP                       | XML-based protocol for structured messaging      |
| Envelope                   | Root element wrapping Header and Body            |
| Header                     | Optional metadata (auth, routing)                |
| Body                       | Required request/response data                   |
| Fault                      | Standardized error format in SOAP                |
| WSDL                       | XML contract describing service operations       |
| WCF                        | .NET Framework SOAP framework (legacy)           |
| CoreWCF                    | Modern .NET SOAP hosting (WCF on .NET 6+)        |
| WS-Security                | Built-in message-level security                  |
| Code generation            | Auto-generate clients from WSDL                  |
