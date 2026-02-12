# Claims-Based Authorization

## What Are Claims?

A **claim** is a name-value pair that describes a fact about a user. Unlike roles (which are coarse-grained), claims provide **fine-grained** information about a user's identity, permissions, or attributes.

```
Role:  "Admin"                          ← What group the user belongs to
Claim: "Permission" = "CanDeleteUsers"  ← Specific capability
Claim: "Department" = "Engineering"     ← Attribute about the user
Claim: "EmployeeId" = "12345"           ← Identity information
```

---

## Claims vs Roles

| Aspect         | Roles                           | Claims                              |
|---------------|----------------------------------|--------------------------------------|
| Granularity    | Coarse (Admin, User)           | Fine (CanEdit, Department=IT)        |
| Structure      | Just a name                    | Key-value pair                       |
| Flexibility    | Limited                        | Highly flexible                      |
| Scaling        | Role explosion problem         | Scales well with permissions         |
| Best for       | Simple access control          | Complex authorization rules          |

```
Role explosion problem:
  AdminWhoCanEditProducts
  AdminWhoCanEditAndDeleteProducts
  AdminWhoCanEditProductsAndViewReports
  → Too many roles!

Claims solution:
  Role: Admin
  Claims: CanEditProducts=true, CanDeleteProducts=true, CanViewReports=true
  → Combine freely
```

---

## Adding Claims to Users

### At Registration

```csharp
public async Task RegisterAsync(RegisterRequest request)
{
    var user = new ApplicationUser
    {
        UserName = request.Email,
        Email = request.Email,
        FirstName = request.FirstName,
        LastName = request.LastName
    };

    await _userManager.CreateAsync(user, request.Password);
    await _userManager.AddToRoleAsync(user, "User");

    // Add claims
    var claims = new List<Claim>
    {
        new("Department", request.Department),
        new("EmployeeId", request.EmployeeId),
        new("JoinDate", DateTime.UtcNow.ToString("O"))
    };

    await _userManager.AddClaimsAsync(user, claims);
}
```

### Managing Claims

```csharp
// Add a single claim
await _userManager.AddClaimAsync(user, new Claim("Permission", "CanExportReports"));

// Add multiple claims
await _userManager.AddClaimsAsync(user, new[]
{
    new Claim("Permission", "CanEditProducts"),
    new Claim("Permission", "CanViewOrders"),
});

// Remove a claim
await _userManager.RemoveClaimAsync(user,
    new Claim("Permission", "CanEditProducts"));

// Replace a claim
await _userManager.ReplaceClaimAsync(user,
    new Claim("Department", "Sales"),       // old
    new Claim("Department", "Engineering")); // new

// Get all claims
var claims = await _userManager.GetClaimsAsync(user);
```

---

## Including Claims in JWT

```csharp
public string GenerateAccessToken(ApplicationUser user, IList<string> roles)
{
    var claims = new List<Claim>
    {
        new(ClaimTypes.NameIdentifier, user.Id),
        new(ClaimTypes.Email, user.Email!),
        new(ClaimTypes.Name, $"{user.FirstName} {user.LastName}"),
    };

    // Add roles
    foreach (var role in roles)
        claims.Add(new Claim(ClaimTypes.Role, role));

    // Add user claims from database
    var userClaims = await _userManager.GetClaimsAsync(user);
    claims.AddRange(userClaims);

    // JWT payload will contain:
    // { "Permission": "CanEditProducts", "Department": "Engineering", ... }

    // ... generate token with claims
}
```

---

## Authorization with RequireClaim

### Simple Claim Requirement

```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
{
    // Require that the claim exists (any value)
    options.AddPolicy("HasDepartment", policy =>
        policy.RequireClaim("Department"));

    // Require a specific claim value
    options.AddPolicy("EngineeringOnly", policy =>
        policy.RequireClaim("Department", "Engineering"));

    // Require one of multiple values
    options.AddPolicy("TechTeam", policy =>
        policy.RequireClaim("Department", "Engineering", "QA", "DevOps"));
});
```

```csharp
[Authorize(Policy = "EngineeringOnly")]
[HttpGet("engineering/dashboard")]
public IActionResult GetEngineeringDashboard() => Ok();
```

### Permission-Based Claims

```csharp
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("CanEditProducts", policy =>
        policy.RequireClaim("Permission", "CanEditProducts"));

    options.AddPolicy("CanDeleteProducts", policy =>
        policy.RequireClaim("Permission", "CanDeleteProducts"));

    options.AddPolicy("CanManageUsers", policy =>
        policy.RequireClaim("Permission", "CanManageUsers"));

    options.AddPolicy("CanExportReports", policy =>
        policy.RequireClaim("Permission", "CanExportReports"));
});
```

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]
    public async Task<IActionResult> GetAll() => Ok();

    [HttpPost]
    [Authorize(Policy = "CanEditProducts")]
    public async Task<IActionResult> Create() => Ok();

    [HttpPut("{id}")]
    [Authorize(Policy = "CanEditProducts")]
    public async Task<IActionResult> Update(int id) => Ok();

    [HttpDelete("{id}")]
    [Authorize(Policy = "CanDeleteProducts")]
    public async Task<IActionResult> Delete(int id) => Ok();
}
```

---

## Checking Claims in Code

```csharp
[Authorize]
[HttpGet("profile")]
public IActionResult GetProfile()
{
    // Check if claim exists
    var hasDepartment = User.HasClaim(c => c.Type == "Department");

    // Get claim value
    var department = User.FindFirst("Department")?.Value;

    // Check specific claim value
    var canEdit = User.HasClaim("Permission", "CanEditProducts");

    // Get all claims of a type
    var permissions = User.FindAll("Permission")
        .Select(c => c.Value)
        .ToList();

    return Ok(new { department, permissions, canEdit });
}
```

### Extension Methods for Clean Access

```csharp
public static class ClaimsPrincipalExtensions
{
    public static string? GetDepartment(this ClaimsPrincipal user)
        => user.FindFirst("Department")?.Value;

    public static bool HasPermission(this ClaimsPrincipal user, string permission)
        => user.HasClaim("Permission", permission);

    public static List<string> GetPermissions(this ClaimsPrincipal user)
        => user.FindAll("Permission").Select(c => c.Value).ToList();
}

// Usage
[Authorize]
[HttpPost("export")]
public IActionResult Export()
{
    if (!User.HasPermission("CanExportReports"))
        return Forbid();

    // ... export logic
    return Ok();
}
```

---

## Combining Roles and Claims

```csharp
builder.Services.AddAuthorization(options =>
{
    // Must be Admin AND have specific permission
    options.AddPolicy("AdminWithUserManagement", policy =>
        policy.RequireRole("Admin")
              .RequireClaim("Permission", "CanManageUsers"));

    // Must be in Engineering AND have export permission
    options.AddPolicy("EngineeringExporter", policy =>
        policy.RequireClaim("Department", "Engineering")
              .RequireClaim("Permission", "CanExportReports"));
});
```

---

## Role Claims (Claims Attached to Roles)

Instead of adding claims to each user, add claims to a role — all users with that role get those claims:

```csharp
// Add claims to the Admin role
var adminRole = await _roleManager.FindByNameAsync("Admin");
await _roleManager.AddClaimAsync(adminRole!, new Claim("Permission", "CanManageUsers"));
await _roleManager.AddClaimAsync(adminRole!, new Claim("Permission", "CanDeleteProducts"));
await _roleManager.AddClaimAsync(adminRole!, new Claim("Permission", "CanExportReports"));

// Add claims to the Manager role
var managerRole = await _roleManager.FindByNameAsync("Manager");
await _roleManager.AddClaimAsync(managerRole!, new Claim("Permission", "CanEditProducts"));
await _roleManager.AddClaimAsync(managerRole!, new Claim("Permission", "CanViewOrders"));
```

```
Now:
  User with role "Admin" automatically gets:
    Permission=CanManageUsers, Permission=CanDeleteProducts, Permission=CanExportReports

  User with role "Manager" automatically gets:
    Permission=CanEditProducts, Permission=CanViewOrders
```

---

## Claims Transformation

Add or modify claims after authentication using `IClaimsTransformation`:

```csharp
public class CustomClaimsTransformation : IClaimsTransformation
{
    private readonly AppDbContext _context;

    public CustomClaimsTransformation(AppDbContext context)
        => _context = context;

    public async Task<ClaimsPrincipal> TransformAsync(ClaimsPrincipal principal)
    {
        var identity = (ClaimsIdentity)principal.Identity!;
        var userId = principal.FindFirst(ClaimTypes.NameIdentifier)?.Value;

        if (userId is null) return principal;

        // Add claims dynamically (e.g., from database)
        var userProfile = await _context.UserProfiles
            .FirstOrDefaultAsync(up => up.UserId == userId);

        if (userProfile is not null)
        {
            identity.AddClaim(new Claim("Tier", userProfile.SubscriptionTier));
            identity.AddClaim(new Claim("AccountAge",
                (DateTime.UtcNow - userProfile.CreatedAt).Days.ToString()));
        }

        return principal;
    }
}

// Register
builder.Services.AddScoped<IClaimsTransformation, CustomClaimsTransformation>();
```

---

## Summary

| Concept                      | Description                                    |
|-----------------------------|------------------------------------------------|
| Claim                        | Key-value pair describing a user attribute    |
| `RequireClaim("Key")`        | Require claim exists (any value)              |
| `RequireClaim("Key", "Val")` | Require claim with specific value             |
| `User.HasClaim()`            | Check claim in code                           |
| `User.FindFirst("Key")`      | Get first claim with type                    |
| `AddClaimAsync()`            | Add claim to a user                           |
| Role Claims                  | Claims attached to a role (inherited by users)|
| IClaimsTransformation        | Dynamically add claims after authentication  |
