# Authentication vs Authorization

## Core Difference

| Concept            | Authentication (AuthN)                    | Authorization (AuthZ)                      |
|-------------------|-------------------------------------------|--------------------------------------------|
| Question           | **Who are you?**                         | **What can you do?**                       |
| Purpose            | Verify identity                          | Verify permissions                         |
| Happens            | First                                    | After authentication                       |
| Example            | Login with email/password                | Check if user can delete a product         |
| HTTP Status        | 401 Unauthorized (not authenticated)     | 403 Forbidden (not authorized)             |

```
Request Flow:
  Client → [Authentication] → Is this user valid?
                                  ↓ Yes
                              [Authorization] → Can this user access this resource?
                                  ↓ Yes
                              [Controller Action]
```

---

## Authentication in ASP.NET Core

Authentication determines **who the user is** by validating credentials.

### How It Works

```csharp
// Program.cs — Configure authentication
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidateAudience = true,
            ValidAudience = builder.Configuration["Jwt:Audience"],
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!)),
            ValidateLifetime = true,
            ClockSkew = TimeSpan.Zero
        };
    });

var app = builder.Build();

// Middleware order matters!
app.UseAuthentication();    // 1st: Who are you?
app.UseAuthorization();     // 2nd: What can you do?

app.MapControllers();
```

### Authentication Schemes

| Scheme         | Description                                    | Use Case                    |
|---------------|------------------------------------------------|-----------------------------|
| JWT Bearer     | Token-based, stateless                         | APIs, SPAs, mobile apps    |
| Cookie         | Server-side session                            | MVC web apps, Blazor       |
| API Key        | Simple key in header                           | Service-to-service         |
| OAuth 2.0      | Delegated auth (Google, GitHub, etc.)          | Social login               |
| Basic          | Base64 username:password in header             | Simple/internal APIs       |

---

## Authorization in ASP.NET Core

Authorization determines **what the user can access** after being authenticated.

### Authorization Types

```csharp
// 1. Simple: Just require authentication
[Authorize]
[HttpGet("profile")]
public IActionResult GetProfile() => Ok(/* user profile */);

// 2. Role-based: Require specific role
[Authorize(Roles = "Admin")]
[HttpDelete("{id}")]
public IActionResult Delete(int id) => Ok();

// 3. Policy-based: Custom rules
[Authorize(Policy = "MinAge18")]
[HttpPost("purchase")]
public IActionResult Purchase() => Ok();

// 4. Resource-based: Check ownership in code
[HttpPut("{id}")]
public async Task<IActionResult> Update(int id, UpdatePostRequest request)
{
    var post = await _context.Posts.FindAsync(id);
    if (post?.UserId != User.GetUserId())
        return Forbid();

    // ... update
    return Ok();
}
```

### Configure Authorization Policies

```csharp
builder.Services.AddAuthorization(options =>
{
    // Role-based policy
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    // Claim-based policy
    options.AddPolicy("MinAge18", policy =>
        policy.RequireClaim("DateOfBirth")
              .RequireAssertion(context =>
              {
                  var dob = DateTime.Parse(
                      context.User.FindFirst("DateOfBirth")!.Value);
                  return DateTime.Today.Year - dob.Year >= 18;
              }));

    // Multiple requirements
    options.AddPolicy("SeniorAdmin", policy =>
        policy.RequireRole("Admin")
              .RequireClaim("Department", "IT")
              .RequireAssertion(ctx =>
                  ctx.User.HasClaim("Level", "Senior")));
});
```

---

## 401 vs 403

```csharp
// 401 Unauthorized — not authenticated (no token, invalid token, expired token)
[Authorize]
[HttpGet("profile")]
public IActionResult GetProfile()
{
    // If no valid token → 401 automatically
    return Ok();
}

// 403 Forbidden — authenticated but lacks permission
[Authorize(Roles = "Admin")]
[HttpDelete("{id}")]
public IActionResult Delete(int id)
{
    // If user is authenticated but not Admin → 403 automatically
    return Ok();
}
```

| Status | Meaning                          | User Action                      |
|--------|----------------------------------|----------------------------------|
| 401    | Not authenticated                | Login / provide valid token      |
| 403    | Authenticated but not permitted  | Request access / contact admin   |

---

## The ClaimsPrincipal (Current User)

After authentication, user info is available via `HttpContext.User`:

```csharp
[Authorize]
[HttpGet("me")]
public IActionResult GetMe()
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    var email = User.FindFirst(ClaimTypes.Email)?.Value;
    var roles = User.FindAll(ClaimTypes.Role).Select(c => c.Value).ToList();
    var name = User.Identity?.Name;

    return Ok(new { userId, email, name, roles });
}
```

### Extension Method for Clean Access

```csharp
public static class ClaimsPrincipalExtensions
{
    public static int GetUserId(this ClaimsPrincipal user)
        => int.Parse(user.FindFirst(ClaimTypes.NameIdentifier)?.Value
            ?? throw new UnauthorizedAccessException("User ID not found"));

    public static string GetEmail(this ClaimsPrincipal user)
        => user.FindFirst(ClaimTypes.Email)?.Value
            ?? throw new UnauthorizedAccessException("Email not found");

    public static bool IsAdmin(this ClaimsPrincipal user)
        => user.IsInRole("Admin");
}

// Usage
[Authorize]
[HttpGet("orders")]
public async Task<IActionResult> GetMyOrders()
{
    var userId = User.GetUserId();
    var orders = await _orderService.GetByUserAsync(userId);
    return Ok(orders);
}
```

---

## [AllowAnonymous]

Override `[Authorize]` to allow unauthenticated access:

```csharp
[Authorize]                          // All actions require auth by default
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]                 // Anyone can browse products
    public async Task<IActionResult> GetAll() => Ok(/* ... */);

    [HttpPost]
    public async Task<IActionResult> Create()  // Requires auth (from class)
        => Ok(/* ... */);

    [HttpDelete("{id}")]
    [Authorize(Roles = "Admin")]     // Requires Admin role
    public async Task<IActionResult> Delete(int id) => Ok(/* ... */);
}
```

---

## Summary

```
Authentication = WHO (identity verification)
  → Login, JWT, Cookie, OAuth
  → 401 if failed

Authorization = WHAT (permission verification)
  → Roles, Claims, Policies
  → 403 if denied

Order: Authenticate FIRST → Authorize SECOND
Middleware: app.UseAuthentication() before app.UseAuthorization()
```
