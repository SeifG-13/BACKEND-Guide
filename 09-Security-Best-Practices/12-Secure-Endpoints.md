# Secure Endpoints ([Authorize])

## Why Secure Endpoints?

By default, all API endpoints are **publicly accessible**. Anyone can call them without authentication. You must explicitly protect endpoints that require a logged-in user or specific permissions.

```
Unsecured API:
  GET /api/users → Anyone can see all users
  DELETE /api/users/5 → Anyone can delete a user

Secured API:
  GET /api/users → 401 Unauthorized (no token)
  GET /api/users + Bearer token → 200 OK (authenticated)
  DELETE /api/users/5 + Bearer token (Admin) → 200 OK
  DELETE /api/users/5 + Bearer token (User) → 403 Forbidden
```

---

## [Authorize] Attribute

The `[Authorize]` attribute requires the request to be authenticated:

### On a Controller (All Actions)

```csharp
[Authorize]                    // All actions require authentication
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]                  // Requires auth
    public IActionResult GetAll() => Ok();

    [HttpPost]                 // Requires auth
    public IActionResult Create() => Ok();

    [AllowAnonymous]           // Override — no auth required
    [HttpGet("featured")]
    public IActionResult GetFeatured() => Ok();
}
```

### On Specific Actions

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]                          // Public — no auth
    public IActionResult GetAll() => Ok();

    [Authorize]                        // Requires auth
    [HttpPost]
    public IActionResult Create() => Ok();

    [Authorize(Roles = "Admin")]       // Requires Admin role
    [HttpDelete("{id}")]
    public IActionResult Delete(int id) => Ok();
}
```

---

## Role-Based Endpoint Security

```csharp
[Authorize(Roles = "Admin")]
[HttpDelete("{id}")]
public IActionResult Delete(int id) => Ok();

[Authorize(Roles = "Admin,Manager")]          // Admin OR Manager
[HttpPut("{id}")]
public IActionResult Update(int id) => Ok();

[Authorize(Roles = "Admin")]
[Authorize(Roles = "Manager")]                // Admin AND Manager (stacked)
[HttpPost("critical")]
public IActionResult CriticalAction() => Ok();
```

---

## Policy-Based Endpoint Security

```csharp
// Define policies in Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    options.AddPolicy("CanManageProducts", policy =>
        policy.RequireClaim("Permission", "ManageProducts"));

    options.AddPolicy("MinimumAge", policy =>
        policy.RequireAssertion(context =>
        {
            var birthDate = context.User.FindFirst("BirthDate")?.Value;
            if (DateTime.TryParse(birthDate, out var date))
                return DateTime.Today.Year - date.Year >= 18;
            return false;
        }));
});

// Apply policies
[Authorize(Policy = "AdminOnly")]
[HttpDelete("{id}")]
public IActionResult Delete(int id) => Ok();

[Authorize(Policy = "CanManageProducts")]
[HttpPost]
public IActionResult Create(ProductDto dto) => Ok();
```

---

## Global Authorization (Secure by Default)

Instead of adding `[Authorize]` everywhere, make **all endpoints require authentication by default**, then opt out with `[AllowAnonymous]`:

### MVC/Controllers

```csharp
// Program.cs — require auth globally
builder.Services.AddAuthorization(options =>
{
    options.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
});
```

### Minimal APIs

```csharp
// Require auth on all endpoints
app.MapGet("/api/products", GetProducts)
    .RequireAuthorization();

// Or globally
app.MapGroup("/api")
    .RequireAuthorization()
    .MapGet("/products", GetProducts)
    .MapPost("/products", CreateProduct);

// Opt out for public endpoints
app.MapPost("/api/auth/login", Login)
    .AllowAnonymous();
```

### With Controllers — Fallback Policy

```csharp
builder.Services.AddAuthorization(options =>
{
    // Every endpoint requires authentication unless [AllowAnonymous]
    options.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
});
```

```csharp
// Now this controller requires auth automatically — no [Authorize] needed
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]                          // Requires auth (from fallback policy)
    public IActionResult GetAll() => Ok();

    [HttpPost]                         // Requires auth
    public IActionResult Create() => Ok();
}

// Public endpoints opt out
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    [AllowAnonymous]                   // Public
    [HttpPost("login")]
    public IActionResult Login() => Ok();

    [AllowAnonymous]                   // Public
    [HttpPost("register")]
    public IActionResult Register() => Ok();

    [HttpGet("me")]                    // Requires auth (from fallback)
    public IActionResult Me() => Ok();
}
```

---

## Response Codes

| Code | Meaning                                                  |
|------|----------------------------------------------------------|
| 200  | Success — authenticated and authorized                   |
| 401  | **Unauthorized** — no token or invalid/expired token     |
| 403  | **Forbidden** — authenticated but lacks permission/role  |

```
No token          → 401 Unauthorized
Expired token     → 401 Unauthorized
Valid token       → Check authorization...
  Has permission  → 200 OK
  No permission   → 403 Forbidden
```

---

## Securing Minimal API Endpoints

```csharp
// Single endpoint
app.MapGet("/api/secret", () => "Secret data")
    .RequireAuthorization();

// With policy
app.MapDelete("/api/products/{id}", (int id) => Results.Ok())
    .RequireAuthorization("AdminOnly");

// Group with shared authorization
var adminApi = app.MapGroup("/api/admin")
    .RequireAuthorization("AdminOnly");

adminApi.MapGet("/users", GetAllUsers);
adminApi.MapDelete("/users/{id}", DeleteUser);

// Public group
var publicApi = app.MapGroup("/api/public")
    .AllowAnonymous();

publicApi.MapGet("/products", GetProducts);
publicApi.MapGet("/health", () => "OK");
```

---

## Custom Authorization Check in Code

Sometimes you need authorization logic inside the action body:

```csharp
[Authorize]
[HttpPut("{id}")]
public async Task<IActionResult> UpdateProduct(
    int id,
    ProductDto dto,
    [FromServices] IAuthorizationService authService)
{
    var product = await _context.Products.FindAsync(id);
    if (product is null)
        return NotFound();

    // Check if user owns this resource
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    if (product.CreatedByUserId != userId && !User.IsInRole("Admin"))
        return Forbid();

    // Update product...
    return Ok();
}
```

### Using IAuthorizationService

```csharp
[Authorize]
[HttpDelete("{id}")]
public async Task<IActionResult> Delete(
    int id,
    [FromServices] IAuthorizationService authService)
{
    var product = await _context.Products.FindAsync(id);
    if (product is null) return NotFound();

    var result = await authService.AuthorizeAsync(
        User, product, "CanDeleteProduct");

    if (!result.Succeeded)
        return Forbid();

    _context.Products.Remove(product);
    await _context.SaveChangesAsync();
    return NoContent();
}
```

---

## Common Patterns

```csharp
// Public endpoints (no auth)
[AllowAnonymous]  →  Login, Register, Health check, Public data

// Authenticated user (any role)
[Authorize]  →  Profile, Dashboard, Personal data

// Specific role
[Authorize(Roles = "Admin")]  →  User management, System config

// Specific policy
[Authorize(Policy = "CanEdit")]  →  Fine-grained permissions

// Resource-based
authService.AuthorizeAsync(User, resource, "OwnerOnly")  →  Own data only
```

---

## Summary

| Concept                    | Description                                          |
|---------------------------|------------------------------------------------------|
| `[Authorize]`              | Requires authenticated user                         |
| `[AllowAnonymous]`         | Overrides [Authorize], makes endpoint public        |
| `[Authorize(Roles)]`       | Requires specific role(s)                           |
| `[Authorize(Policy)]`      | Requires policy to be satisfied                     |
| `FallbackPolicy`           | Secure all endpoints by default                     |
| `RequireAuthorization()`   | Minimal API equivalent of [Authorize]               |
| 401 Unauthorized           | Not authenticated (no/invalid token)                |
| 403 Forbidden              | Authenticated but not authorized (wrong role)       |
| `IAuthorizationService`    | Programmatic authorization checks                   |
| Secure by default          | Use FallbackPolicy + [AllowAnonymous] for public   |
