# Content Negotiation

## What Is Content Negotiation?

Content negotiation is the process where the **client and server agree on the format** of the data being exchanged. The client says what it can accept, and the server responds in a compatible format.

```
Client Request:
  Accept: application/json       ← "I want JSON"

Server Response:
  Content-Type: application/json ← "Here's JSON"
  { "name": "Ahmed", "age": 25 }

Client Request:
  Accept: application/xml        ← "I want XML"

Server Response:
  Content-Type: application/xml  ← "Here's XML"
  <User><Name>Ahmed</Name><Age>25</Age></User>
```

---

## How It Works in ASP.NET Core

ASP.NET Core uses the `Accept` header to determine the response format:

| Header                    | Format    |
|---------------------------|-----------|
| `Accept: application/json` | JSON     |
| `Accept: application/xml`  | XML      |
| `Accept: text/plain`       | Text     |
| `Accept: */*`             | Default (JSON) |
| No Accept header           | Default (JSON) |

---

## Default Behavior

By default, ASP.NET Core only supports **JSON**:

```csharp
builder.Services.AddControllers();

// Only JSON is configured by default
// If client requests XML → returns JSON anyway (or 406 if configured)
```

---

## Adding XML Support

```csharp
builder.Services.AddControllers(options =>
{
    // Return 406 Not Acceptable when format isn't supported
    options.ReturnHttpNotAcceptable = true;
})
.AddXmlSerializerFormatters();  // Add XML input/output support

// Now your API supports both JSON and XML based on Accept header
```

### Testing Content Negotiation

```bash
# Request JSON
curl -H "Accept: application/json" https://localhost:7001/api/products

# Request XML
curl -H "Accept: application/xml" https://localhost:7001/api/products

# Request unsupported format → 406 Not Acceptable
curl -H "Accept: application/yaml" https://localhost:7001/api/products
```

---

## Controlling Output Format

### At Controller Level

```csharp
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]  // This controller ONLY returns JSON
public class ProductsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll() { }
}
```

### At Action Level

```csharp
[HttpGet]
[Produces("application/json", "application/xml")]  // Supports both
public IActionResult GetAll()
{
    return Ok(products);
}

[HttpGet("report")]
[Produces("text/csv")]  // Only CSV for this endpoint
public IActionResult GetReport()
{
    return Ok(csvData);
}
```

### Controlling Input Format

```csharp
[HttpPost]
[Consumes("application/json")]  // Only accepts JSON body
public IActionResult Create([FromBody] CreateProductRequest request) { }

[HttpPost("upload")]
[Consumes("multipart/form-data")]  // Only accepts form data
public IActionResult Upload([FromForm] IFormFile file) { }
```

---

## Custom Output Formatters

Create a formatter for a custom content type:

```csharp
public class CsvOutputFormatter : TextOutputFormatter
{
    public CsvOutputFormatter()
    {
        SupportedMediaTypes.Add("text/csv");
        SupportedEncodings.Add(Encoding.UTF8);
    }

    protected override bool CanWriteType(Type? type)
    {
        // Support IEnumerable of any type
        if (type == null) return false;
        return typeof(IEnumerable).IsAssignableFrom(type);
    }

    public override async Task WriteResponseBodyAsync(
        OutputFormatterWriteContext context,
        Encoding selectedEncoding)
    {
        var response = context.HttpContext.Response;
        var items = (IEnumerable<object>)context.Object!;

        // Get properties from first item
        var properties = items.First().GetType().GetProperties();

        // Write header
        var header = string.Join(",", properties.Select(p => p.Name));
        await response.WriteAsync(header + "\n");

        // Write rows
        foreach (var item in items)
        {
            var values = properties.Select(p => p.GetValue(item)?.ToString() ?? "");
            await response.WriteAsync(string.Join(",", values) + "\n");
        }
    }
}

// Register in Program.cs
builder.Services.AddControllers(options =>
{
    options.OutputFormatters.Add(new CsvOutputFormatter());
});
```

```bash
# Request CSV format
curl -H "Accept: text/csv" https://localhost:7001/api/products
# Response:
# Id,Name,Price,Category
# 1,Laptop,999.99,Electronics
# 2,Phone,699.99,Electronics
```

---

## Format via URL (Format Suffix)

Allow format selection via the URL instead of headers:

```csharp
builder.Services.AddControllers(options =>
{
    options.FormatterMappings.SetMediaTypeMappingForFormat("json", "application/json");
    options.FormatterMappings.SetMediaTypeMappingForFormat("xml", "application/xml");
    options.FormatterMappings.SetMediaTypeMappingForFormat("csv", "text/csv");
});

[HttpGet("{id}.{format?}")]
[FormatFilter]
public IActionResult GetById(int id)
{
    var product = _service.GetById(id);
    return Ok(product);
}

// GET /api/products/5.json  → JSON response
// GET /api/products/5.xml   → XML response
// GET /api/products/5.csv   → CSV response
// GET /api/products/5       → Default (JSON)
```

---

## Summary

| Concept                 | Description                                          |
|------------------------|------------------------------------------------------|
| `Accept` header         | Client tells server what format it wants            |
| `Content-Type` header   | Server/client tells what format the body is in      |
| `[Produces]`            | Restrict output formats for a controller/action     |
| `[Consumes]`            | Restrict input formats for a controller/action      |
| `ReturnHttpNotAcceptable` | Return 406 when format isn't supported            |
| `AddXmlSerializerFormatters` | Enable XML support                             |
| Custom formatter        | Extend `TextOutputFormatter` for custom formats     |
| `[FormatFilter]`        | Allow format selection via URL extension            |
