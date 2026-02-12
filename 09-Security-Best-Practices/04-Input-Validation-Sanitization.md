# Input Validation and Sanitization

## Why Validate Input?

Every piece of data from the client is **untrusted**. Input validation prevents invalid data, security attacks (SQL injection, XSS), and application crashes.

```
Rule #1: Never trust user input
Rule #2: Validate at the API boundary
Rule #3: Reject invalid data early
```

---

## Data Annotations (Built-In)

```csharp
public record CreateProductRequest
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(200, MinimumLength = 2,
        ErrorMessage = "Name must be between 2 and 200 characters")]
    public string Name { get; init; } = string.Empty;

    [StringLength(2000)]
    public string? Description { get; init; }

    [Required]
    [Range(0.01, 999999.99, ErrorMessage = "Price must be between 0.01 and 999,999.99")]
    public decimal Price { get; init; }

    [Required]
    [Range(1, int.MaxValue, ErrorMessage = "CategoryId must be positive")]
    public int CategoryId { get; init; }

    [EmailAddress(ErrorMessage = "Invalid email format")]
    public string? ContactEmail { get; init; }

    [Url(ErrorMessage = "Invalid URL")]
    public string? Website { get; init; }

    [RegularExpression(@"^[A-Z]{2}\d{4}$", ErrorMessage = "SKU must be 2 letters + 4 digits")]
    public string? Sku { get; init; }

    [Phone]
    public string? Phone { get; init; }
}
```

### Automatic Validation with [ApiController]

```csharp
[ApiController]  // Enables automatic model validation
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpPost]
    public IActionResult Create(CreateProductRequest request)
    {
        // If validation fails, ASP.NET Core automatically returns 400:
        // {
        //   "errors": {
        //     "Name": ["Name is required"],
        //     "Price": ["Price must be between 0.01 and 999,999.99"]
        //   }
        // }

        // Code only reaches here if ALL validations pass
        return Ok();
    }
}
```

---

## FluentValidation (Advanced)

```bash
dotnet add package FluentValidation
dotnet add package FluentValidation.DependencyInjection
```

```csharp
public class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>
{
    private readonly AppDbContext _context;

    public CreateProductRequestValidator(AppDbContext context)
    {
        _context = context;

        RuleFor(x => x.Name)
            .NotEmpty().WithMessage("Product name is required")
            .MinimumLength(2).WithMessage("Name must be at least 2 characters")
            .MaximumLength(200).WithMessage("Name cannot exceed 200 characters")
            .Matches(@"^[a-zA-Z0-9\s\-\.]+$")
                .WithMessage("Name contains invalid characters")
            .MustAsync(BeUniqueName).WithMessage("Product name already exists");

        RuleFor(x => x.Price)
            .GreaterThan(0).WithMessage("Price must be greater than zero")
            .LessThanOrEqualTo(999999.99m).WithMessage("Price exceeds maximum")
            .PrecisionScale(8, 2, true)
                .WithMessage("Price must have at most 2 decimal places");

        RuleFor(x => x.CategoryId)
            .GreaterThan(0)
            .MustAsync(CategoryMustExist)
                .WithMessage("Category does not exist");

        RuleFor(x => x.Description)
            .MaximumLength(2000)
            .When(x => x.Description is not null);

        RuleFor(x => x.ContactEmail)
            .EmailAddress().When(x => !string.IsNullOrEmpty(x.ContactEmail));

        RuleForEach(x => x.Tags)
            .NotEmpty()
            .MaximumLength(50)
            .Matches(@"^[a-zA-Z0-9\-]+$").WithMessage("Tags must be alphanumeric");
    }

    private async Task<bool> BeUniqueName(string name, CancellationToken ct)
        => !await _context.Products.AnyAsync(p => p.Name == name, ct);

    private async Task<bool> CategoryMustExist(int id, CancellationToken ct)
        => await _context.Categories.AnyAsync(c => c.Id == id, ct);
}
```

### Register FluentValidation

```csharp
// Program.cs
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

### Use in Endpoint Filter (Minimal APIs)

```csharp
public class ValidationFilter<T> : IEndpointFilter where T : class
{
    private readonly IValidator<T> _validator;

    public ValidationFilter(IValidator<T> validator) => _validator = validator;

    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var model = context.Arguments.OfType<T>().FirstOrDefault();
        if (model is null)
            return Results.BadRequest("Invalid request body");

        var result = await _validator.ValidateAsync(model);
        if (!result.IsValid)
        {
            return Results.ValidationProblem(
                result.ToDictionary());
        }

        return await next(context);
    }
}
```

### Use in MediatR Pipeline

```csharp
public class ValidationBehavior<TRequest, TResponse>
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public ValidationBehavior(IEnumerable<IValidator<TRequest>> validators)
        => _validators = validators;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken cancellationToken)
    {
        if (!_validators.Any())
            return await next();

        var context = new ValidationContext<TRequest>(request);
        var failures = (await Task.WhenAll(
            _validators.Select(v => v.ValidateAsync(context, cancellationToken))))
            .SelectMany(r => r.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count > 0)
            throw new ValidationException(failures);

        return await next();
    }
}
```

---

## Sanitization

Sanitization **cleans** input by removing or escaping dangerous content:

```csharp
public static class InputSanitizer
{
    // Remove HTML tags (prevent XSS)
    public static string StripHtml(string input)
    {
        if (string.IsNullOrEmpty(input)) return input;
        return Regex.Replace(input, "<.*?>", string.Empty);
    }

    // Trim and normalize whitespace
    public static string NormalizeWhitespace(string input)
    {
        if (string.IsNullOrEmpty(input)) return input;
        return Regex.Replace(input.Trim(), @"\s+", " ");
    }

    // Remove null bytes and control characters
    public static string RemoveControlCharacters(string input)
    {
        if (string.IsNullOrEmpty(input)) return input;
        return new string(input.Where(c => !char.IsControl(c) || c == '\n' || c == '\r').ToArray());
    }
}

// Apply in service layer
public async Task<ProductDto> CreateAsync(CreateProductRequest request)
{
    var product = new Product
    {
        Name = InputSanitizer.NormalizeWhitespace(request.Name),
        Description = InputSanitizer.StripHtml(request.Description ?? ""),
    };
    // ...
}
```

### HTML Sanitization (Allow Some HTML)

```bash
dotnet add package HtmlSanitizer
```

```csharp
using Ganss.Xss;

public class ContentSanitizer
{
    private readonly HtmlSanitizer _sanitizer;

    public ContentSanitizer()
    {
        _sanitizer = new HtmlSanitizer();
        // Allow safe tags only
        _sanitizer.AllowedTags.Clear();
        _sanitizer.AllowedTags.Add("b");
        _sanitizer.AllowedTags.Add("i");
        _sanitizer.AllowedTags.Add("p");
        _sanitizer.AllowedTags.Add("br");
        _sanitizer.AllowedTags.Add("ul");
        _sanitizer.AllowedTags.Add("ol");
        _sanitizer.AllowedTags.Add("li");
        _sanitizer.AllowedTags.Add("a");

        _sanitizer.AllowedAttributes.Clear();
        _sanitizer.AllowedAttributes.Add("href");
    }

    public string Sanitize(string html)
    {
        return _sanitizer.Sanitize(html);
        // <script>alert('xss')</script><b>Hello</b>
        // → <b>Hello</b>
    }
}
```

---

## File Upload Validation

```csharp
public class FileUploadValidator
{
    private static readonly string[] AllowedExtensions = [".jpg", ".jpeg", ".png", ".pdf"];
    private const long MaxFileSize = 10 * 1024 * 1024; // 10 MB

    // Known file signatures (magic bytes)
    private static readonly Dictionary<string, byte[]> FileSignatures = new()
    {
        { ".jpg", [0xFF, 0xD8, 0xFF] },
        { ".jpeg", [0xFF, 0xD8, 0xFF] },
        { ".png", [0x89, 0x50, 0x4E, 0x47] },
        { ".pdf", [0x25, 0x50, 0x44, 0x46] }
    };

    public static (bool IsValid, string? Error) Validate(IFormFile file)
    {
        // Check size
        if (file.Length > MaxFileSize)
            return (false, $"File exceeds max size of {MaxFileSize / 1024 / 1024}MB");

        // Check extension
        var ext = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!AllowedExtensions.Contains(ext))
            return (false, $"File type '{ext}' is not allowed");

        // Validate file signature (magic bytes)
        if (FileSignatures.TryGetValue(ext, out var signature))
        {
            using var reader = new BinaryReader(file.OpenReadStream());
            var headerBytes = reader.ReadBytes(signature.Length);

            if (!headerBytes.AsSpan().StartsWith(signature))
                return (false, "File content does not match its extension");
        }

        return (true, null);
    }
}
```

---

## Common Validation Rules

| What to Validate         | How                                            |
|-------------------------|------------------------------------------------|
| Required fields          | `[Required]` / `.NotEmpty()`                  |
| String length            | `[StringLength]` / `.MaximumLength()`         |
| Numeric range            | `[Range]` / `.InclusiveBetween()`             |
| Email format             | `[EmailAddress]` / `.EmailAddress()`          |
| URL format               | `[Url]`                                       |
| Pattern matching         | `[RegularExpression]` / `.Matches()`          |
| Unique values            | Custom async validator / `.MustAsync()`       |
| Foreign key exists       | Custom async validator                        |
| File type/size           | Custom validator with magic bytes             |
| No HTML/scripts          | Strip tags or use HtmlSanitizer               |

---

## Summary

| Concept                  | Description                                    |
|-------------------------|------------------------------------------------|
| Data Annotations         | Built-in validation attributes                |
| FluentValidation         | Advanced, testable validation rules           |
| `[ApiController]`        | Automatic 400 response on validation failure  |
| Sanitization             | Clean input (strip HTML, normalize whitespace)|
| File validation           | Check extension, size, and magic bytes       |
| Validate at boundary     | Validate all input at the API layer          |
| Never trust input        | Always validate, even from authenticated users|
