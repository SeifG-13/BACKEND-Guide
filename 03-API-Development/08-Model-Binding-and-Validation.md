# Model Binding & Validation

## What Is Model Binding?

Model binding is the process of **mapping HTTP request data** (route values, query strings, form data, JSON body, headers) into **C# method parameters** or objects.

```
HTTP Request                          C# Parameter
─────────────────                     ─────────────────
URL: /api/users/42        ──→         int id = 42
Query: ?page=2&size=10    ──→         int page = 2, int size = 10
Body: {"name":"Ahmed"}    ──→         CreateUserRequest { Name = "Ahmed" }
Header: X-Api-Key: abc    ──→         string apiKey = "abc"
```

---

## Binding Sources

### Automatic Binding (with [ApiController])

When `[ApiController]` is present, ASP.NET Core **infers** the binding source:

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    // int id ← from route (simple types from route by default)
    [HttpGet("{id}")]
    public IActionResult Get(int id) { }

    // string? search ← from query string (simple types not in route)
    [HttpGet]
    public IActionResult Search(string? search, int page = 1) { }

    // CreateUserRequest ← from body (complex types from body by default)
    [HttpPost]
    public IActionResult Create(CreateUserRequest request) { }
}
```

### Explicit Binding Attributes

Override the default inference:

```csharp
[HttpPost("{categoryId}")]
public IActionResult Create(
    [FromRoute]   int categoryId,                    // From URL path
    [FromQuery]   string? tag,                       // From query string
    [FromBody]    CreateProductRequest request,       // From JSON body
    [FromHeader(Name = "X-Request-Id")] string? requestId,  // From header
    [FromForm]    IFormFile? image,                   // From form upload
    [FromServices] ILogger<ProductsController> logger // From DI container
)
{ }
```

### Binding Source Summary

| Attribute        | Source              | Default For                        |
|-----------------|---------------------|------------------------------------|
| `[FromRoute]`    | URL path            | Simple types matching route params |
| `[FromQuery]`    | Query string        | Simple types not in route          |
| `[FromBody]`     | Request body (JSON) | Complex types                      |
| `[FromHeader]`   | HTTP headers        | Never auto-inferred                |
| `[FromForm]`     | Form data           | `IFormFile` types                  |
| `[FromServices]` | DI container        | Never auto-inferred                |

---

## Binding Complex Objects

### From Query String

```csharp
public class ProductFilter
{
    public string? Search { get; set; }
    public decimal? MinPrice { get; set; }
    public decimal? MaxPrice { get; set; }
    public string? Category { get; set; }
    public string SortBy { get; set; } = "Name";
    public string SortOrder { get; set; } = "asc";
    public int Page { get; set; } = 1;
    public int PageSize { get; set; } = 10;
}

// All properties bound from query string
// GET /api/products?search=laptop&minPrice=500&category=electronics&page=2
[HttpGet]
public IActionResult GetAll([FromQuery] ProductFilter filter)
{
    // filter.Search = "laptop"
    // filter.MinPrice = 500
    // filter.Category = "electronics"
    // filter.Page = 2
    // filter.PageSize = 10 (default)
}
```

### From Body (JSON)

```csharp
public class CreateOrderRequest
{
    public int CustomerId { get; set; }
    public string ShippingAddress { get; set; } = string.Empty;
    public List<OrderItemRequest> Items { get; set; } = new();
}

public class OrderItemRequest
{
    public int ProductId { get; set; }
    public int Quantity { get; set; }
}

// Body: { "customerId": 1, "shippingAddress": "123 Main St", "items": [{ "productId": 5, "quantity": 2 }] }
[HttpPost]
public IActionResult Create([FromBody] CreateOrderRequest request) { }
```

---

## Validation with Data Annotations

### Common Validation Attributes

```csharp
public class CreateUserRequest
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(100, MinimumLength = 2, ErrorMessage = "Name must be 2-100 characters")]
    public string Name { get; set; } = string.Empty;

    [Required]
    [EmailAddress(ErrorMessage = "Invalid email format")]
    [StringLength(255)]
    public string Email { get; set; } = string.Empty;

    [Required]
    [MinLength(8, ErrorMessage = "Password must be at least 8 characters")]
    [RegularExpression(@"^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).+$",
        ErrorMessage = "Password must contain uppercase, lowercase, and a digit")]
    public string Password { get; set; } = string.Empty;

    [Required]
    [Compare(nameof(Password), ErrorMessage = "Passwords do not match")]
    public string ConfirmPassword { get; set; } = string.Empty;

    [Range(18, 120, ErrorMessage = "Age must be between 18 and 120")]
    public int Age { get; set; }

    [Phone]
    public string? PhoneNumber { get; set; }

    [Url]
    public string? Website { get; set; }

    [CreditCard]
    public string? CreditCardNumber { get; set; }
}
```

### All Built-In Validation Attributes

| Attribute                | Validates                                    |
|--------------------------|----------------------------------------------|
| `[Required]`             | Not null or empty                            |
| `[StringLength(max)]`    | String max (and optional min) length         |
| `[MinLength(n)]`         | Minimum length for strings/collections       |
| `[MaxLength(n)]`         | Maximum length for strings/collections       |
| `[Range(min, max)]`      | Numeric range                                |
| `[RegularExpression]`    | Regex pattern match                          |
| `[EmailAddress]`         | Valid email format                           |
| `[Phone]`                | Valid phone format                           |
| `[Url]`                  | Valid URL format                             |
| `[CreditCard]`           | Valid credit card number (Luhn algorithm)    |
| `[Compare]`              | Two properties match                         |
| `[DataType]`             | Hint for the data type                       |

---

## Automatic Validation Response

With `[ApiController]`, invalid models automatically return **400 Bad Request**:

```json
// POST /api/users with invalid data
// Request: { "name": "", "email": "not-an-email", "age": 15 }

// Automatic response (400):
{
    "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
    "title": "One or more validation errors occurred.",
    "status": 400,
    "errors": {
        "Name": ["Name is required"],
        "Email": ["Invalid email format"],
        "Age": ["Age must be between 18 and 120"],
        "Password": ["Password is required"]
    }
}
```

### Customizing the Validation Response

```csharp
builder.Services.AddControllers()
    .ConfigureApiBehaviorOptions(options =>
    {
        options.InvalidModelStateResponseFactory = context =>
        {
            var errors = context.ModelState
                .Where(e => e.Value?.Errors.Count > 0)
                .ToDictionary(
                    e => e.Key,
                    e => e.Value!.Errors.Select(x => x.ErrorMessage).ToArray()
                );

            return new BadRequestObjectResult(new
            {
                Success = false,
                Message = "Validation failed",
                Errors = errors
            });
        };
    });
```

---

## Custom Validation Attributes

```csharp
// Validate that a date is in the future
public class FutureDateAttribute : ValidationAttribute
{
    protected override ValidationResult? IsValid(object? value, ValidationContext context)
    {
        if (value is DateTime date && date <= DateTime.UtcNow)
            return new ValidationResult("Date must be in the future");

        return ValidationResult.Success;
    }
}

// Validate that a file extension is allowed
public class AllowedExtensionsAttribute : ValidationAttribute
{
    private readonly string[] _extensions;

    public AllowedExtensionsAttribute(params string[] extensions)
    {
        _extensions = extensions;
    }

    protected override ValidationResult? IsValid(object? value, ValidationContext context)
    {
        if (value is IFormFile file)
        {
            var extension = Path.GetExtension(file.FileName).ToLower();
            if (!_extensions.Contains(extension))
                return new ValidationResult($"Allowed extensions: {string.Join(", ", _extensions)}");
        }
        return ValidationResult.Success;
    }
}

// Usage
public class CreateEventRequest
{
    [Required]
    public string Title { get; set; } = string.Empty;

    [FutureDate(ErrorMessage = "Event must be in the future")]
    public DateTime EventDate { get; set; }

    [AllowedExtensions(".jpg", ".png", ".webp")]
    public IFormFile? Banner { get; set; }
}
```

---

## IValidatableObject (Cross-Property Validation)

```csharp
public class DateRangeRequest : IValidatableObject
{
    [Required]
    public DateTime StartDate { get; set; }

    [Required]
    public DateTime EndDate { get; set; }

    public int? MaxDays { get; set; }

    public IEnumerable<ValidationResult> Validate(ValidationContext context)
    {
        if (EndDate <= StartDate)
        {
            yield return new ValidationResult(
                "End date must be after start date",
                new[] { nameof(EndDate) });
        }

        if (MaxDays.HasValue && (EndDate - StartDate).TotalDays > MaxDays.Value)
        {
            yield return new ValidationResult(
                $"Date range cannot exceed {MaxDays} days",
                new[] { nameof(EndDate) });
        }
    }
}
```

---

## FluentValidation (Alternative)

A popular, more powerful validation library:

```bash
dotnet add package FluentValidation.AspNetCore
```

```csharp
public class CreateProductValidator : AbstractValidator<CreateProductRequest>
{
    public CreateProductValidator(AppDbContext context)
    {
        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Name is required")
            .MaximumLength(100)
            .MustAsync(async (name, ct) =>
                !await context.Products.AnyAsync(p => p.Name == name, ct))
            .WithMessage("Product name already exists");

        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be positive")
            .LessThan(1_000_000);

        RuleFor(x => x.Category)
            .NotEmpty()
            .Must(c => new[] { "Electronics", "Clothing", "Food" }.Contains(c))
            .WithMessage("Invalid category");

        RuleFor(x => x.Email)
            .EmailAddress()
            .When(x => x.Email is not null);  // Only validate if provided
    }
}

// Register
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

---

## Summary

| Concept                     | Description                                       |
|----------------------------|---------------------------------------------------|
| Model Binding               | Maps HTTP data to C# parameters                  |
| `[FromRoute]`               | Binds from URL path                              |
| `[FromQuery]`               | Binds from query string                          |
| `[FromBody]`                | Binds from JSON body                             |
| `[FromHeader]`              | Binds from HTTP headers                          |
| `[Required]`                | Field must have a value                          |
| `[StringLength]`            | String length constraints                        |
| `[Range]`                   | Numeric range constraints                        |
| `[RegularExpression]`       | Regex pattern validation                         |
| `IValidatableObject`        | Cross-property validation                        |
| `FluentValidation`          | Powerful, testable alternative                   |
| Auto 400 response           | `[ApiController]` returns errors automatically   |
