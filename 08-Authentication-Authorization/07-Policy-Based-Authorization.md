# Policy-Based Authorization

## What Are Policies?

Policies are **named authorization rules** that combine requirements into a single, reusable check. They are the most powerful and flexible authorization approach in ASP.NET Core.

```
Simple:     [Authorize(Roles = "Admin")]              ← Roles only
Policy:     [Authorize(Policy = "CanManageProducts")]  ← Any complex logic
```

---

## Defining Policies

### Basic Policies

```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
{
    // Role-based policy
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    // Claim-based policy
    options.AddPolicy("Engineering", policy =>
        policy.RequireClaim("Department", "Engineering"));

    // Combined requirements (AND logic)
    options.AddPolicy("SeniorEngineer", policy =>
        policy.RequireRole("Employee")
              .RequireClaim("Department", "Engineering")
              .RequireClaim("Level", "Senior", "Lead", "Principal"));

    // Authenticated users only
    options.AddPolicy("Authenticated", policy =>
        policy.RequireAuthenticatedUser());

    // Custom assertion
    options.AddPolicy("BusinessHoursOnly", policy =>
        policy.RequireAssertion(context =>
        {
            var hour = DateTime.UtcNow.Hour;
            return hour >= 9 && hour < 17;  // 9 AM to 5 PM UTC
        }));

    // Minimum age
    options.AddPolicy("MinAge18", policy =>
        policy.RequireAssertion(context =>
        {
            var dobClaim = context.User.FindFirst("DateOfBirth");
            if (dobClaim is null) return false;

            var dob = DateTime.Parse(dobClaim.Value);
            var age = DateTime.Today.Year - dob.Year;
            return age >= 18;
        }));
});
```

### Using Policies

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]
    public async Task<IActionResult> GetAll() => Ok();

    [HttpPost]
    [Authorize(Policy = "CanManageProducts")]
    public async Task<IActionResult> Create() => Ok();

    [HttpDelete("{id}")]
    [Authorize(Policy = "AdminOnly")]
    public async Task<IActionResult> Delete(int id) => Ok();
}
```

---

## Custom Requirements and Handlers

For complex logic that can't be expressed with `RequireAssertion`, create custom requirement/handler pairs:

### Step 1: Define a Requirement

```csharp
// What needs to be satisfied
public class MinimumAgeRequirement : IAuthorizationRequirement
{
    public int MinimumAge { get; }
    public MinimumAgeRequirement(int minimumAge) => MinimumAge = minimumAge;
}
```

### Step 2: Create a Handler

```csharp
// How to check if the requirement is satisfied
public class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        var dobClaim = context.User.FindFirst("DateOfBirth");

        if (dobClaim is null)
            return Task.CompletedTask;  // Not calling Succeed = requirement not met

        var dob = DateTime.Parse(dobClaim.Value);
        var age = DateTime.Today.Year - dob.Year;
        if (dob > DateTime.Today.AddYears(-age)) age--;

        if (age >= requirement.MinimumAge)
            context.Succeed(requirement);  // Requirement met!

        return Task.CompletedTask;
    }
}
```

### Step 3: Register and Use

```csharp
// Program.cs
builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AtLeast18", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));

    options.AddPolicy("AtLeast21", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(21)));
});
```

---

## Resource-Based Authorization

Authorize based on the **specific resource** being accessed (e.g., "Can this user edit THIS post?"):

### Requirement and Handler

```csharp
public class ResourceOwnerRequirement : IAuthorizationRequirement { }

public class PostOwnerHandler : AuthorizationHandler<ResourceOwnerRequirement, Post>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        ResourceOwnerRequirement requirement,
        Post resource)
    {
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;

        // User owns the post OR is admin
        if (resource.AuthorId == userId || context.User.IsInRole("Admin"))
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}
```

### Using IAuthorizationService

```csharp
[ApiController]
[Route("api/posts")]
public class PostsController : ControllerBase
{
    private readonly IAuthorizationService _authService;
    private readonly AppDbContext _context;

    public PostsController(
        IAuthorizationService authService,
        AppDbContext context)
    {
        _authService = authService;
        _context = context;
    }

    [Authorize]
    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, UpdatePostRequest request)
    {
        var post = await _context.Posts.FindAsync(id);
        if (post is null) return NotFound();

        // Check if user can edit THIS specific post
        var authResult = await _authService.AuthorizeAsync(
            User, post, new ResourceOwnerRequirement());

        if (!authResult.Succeeded)
            return Forbid();

        // ... update post
        return Ok();
    }

    [Authorize]
    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        var post = await _context.Posts.FindAsync(id);
        if (post is null) return NotFound();

        var authResult = await _authService.AuthorizeAsync(
            User, post, new ResourceOwnerRequirement());

        if (!authResult.Succeeded)
            return Forbid();

        _context.Posts.Remove(post);
        await _context.SaveChangesAsync();
        return NoContent();
    }
}
```

---

## Permission-Based Policy Pattern

Create a reusable permission system:

```csharp
// Permission constants
public static class Permissions
{
    public const string CreateProduct = "Permissions.Products.Create";
    public const string EditProduct = "Permissions.Products.Edit";
    public const string DeleteProduct = "Permissions.Products.Delete";
    public const string ViewReports = "Permissions.Reports.View";
    public const string ExportReports = "Permissions.Reports.Export";
    public const string ManageUsers = "Permissions.Users.Manage";
}

// Generic permission requirement
public class PermissionRequirement : IAuthorizationRequirement
{
    public string Permission { get; }
    public PermissionRequirement(string permission) => Permission = permission;
}

// Generic permission handler
public class PermissionHandler : AuthorizationHandler<PermissionRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        PermissionRequirement requirement)
    {
        if (context.User.HasClaim("Permission", requirement.Permission))
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}
```

```csharp
// Register all permission policies dynamically
builder.Services.AddSingleton<IAuthorizationHandler, PermissionHandler>();

builder.Services.AddAuthorization(options =>
{
    // Create a policy for each permission
    var permissionFields = typeof(Permissions)
        .GetFields(BindingFlags.Public | BindingFlags.Static | BindingFlags.FlattenHierarchy)
        .Where(f => f.IsLiteral && f.FieldType == typeof(string));

    foreach (var field in permissionFields)
    {
        var permission = (string)field.GetValue(null)!;
        options.AddPolicy(permission, policy =>
            policy.Requirements.Add(new PermissionRequirement(permission)));
    }
});
```

```csharp
// Usage
[Authorize(Policy = Permissions.CreateProduct)]
[HttpPost]
public async Task<IActionResult> Create() => Ok();

[Authorize(Policy = Permissions.DeleteProduct)]
[HttpDelete("{id}")]
public async Task<IActionResult> Delete(int id) => Ok();
```

---

## Multiple Handlers for One Requirement

ASP.NET Core evaluates all handlers — if **any** handler succeeds, the requirement is met (OR logic):

```csharp
public class DocumentAccessRequirement : IAuthorizationRequirement { }

// Handler 1: Owner can access
public class DocumentOwnerHandler : AuthorizationHandler<DocumentAccessRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        DocumentAccessRequirement requirement,
        Document resource)
    {
        if (resource.OwnerId == context.User.GetUserId())
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}

// Handler 2: Admin can access anything
public class DocumentAdminHandler : AuthorizationHandler<DocumentAccessRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        DocumentAccessRequirement requirement,
        Document resource)
    {
        if (context.User.IsInRole("Admin"))
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}

// Handler 3: Shared users can access
public class DocumentSharedHandler : AuthorizationHandler<DocumentAccessRequirement, Document>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        DocumentAccessRequirement requirement,
        Document resource)
    {
        var userId = context.User.GetUserId();
        if (resource.SharedWithUserIds.Contains(userId))
            context.Succeed(requirement);

        return Task.CompletedTask;
    }
}

// Result: User can access if they are the owner OR admin OR the doc is shared with them
```

---

## Default Policy and Fallback Policy

```csharp
builder.Services.AddAuthorization(options =>
{
    // Default policy: applied when [Authorize] has no policy/role specified
    options.DefaultPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();

    // Fallback policy: applied to endpoints WITHOUT any [Authorize] attribute
    options.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build();
    // Now ALL endpoints require authentication by default
    // Use [AllowAnonymous] to opt out
});
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Policy                     | Named authorization rule combining requirements  |
| `IAuthorizationRequirement`| Defines what needs to be checked                 |
| `AuthorizationHandler<T>`  | Logic to check if requirement is met             |
| `RequireRole()`            | Built-in role requirement                        |
| `RequireClaim()`           | Built-in claim requirement                       |
| `RequireAssertion()`       | Inline custom logic                              |
| Resource-based             | Authorize against a specific resource/entity     |
| `IAuthorizationService`    | Imperative authorization in code                 |
| Multiple handlers          | Any handler succeeding satisfies the requirement |
| Fallback policy            | Default policy for unannotated endpoints         |
