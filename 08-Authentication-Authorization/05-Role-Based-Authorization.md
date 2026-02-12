# Role-Based Authorization

## What Is Role-Based Authorization?

Role-based authorization restricts access based on **which roles** a user belongs to. A role is a label (Admin, User, Manager) assigned to users that grants a set of permissions.

```
User "John" → Roles: [User]          → Can view products
User "Jane" → Roles: [Admin, User]   → Can view + create + delete products
```

---

## Setting Up Roles

### Create Roles at Startup

```csharp
// Seed roles in Program.cs or a seeder class
public static async Task SeedRolesAsync(RoleManager<ApplicationRole> roleManager)
{
    string[] roles = ["Admin", "Manager", "User"];

    foreach (var role in roles)
    {
        if (!await roleManager.RoleExistsAsync(role))
        {
            await roleManager.CreateAsync(new ApplicationRole
            {
                Name = role,
                Description = role switch
                {
                    "Admin" => "Full system access",
                    "Manager" => "Can manage products and orders",
                    "User" => "Standard user access",
                    _ => null
                }
            });
        }
    }
}
```

### Assign Roles to Users

```csharp
// During registration
await _userManager.AddToRoleAsync(user, "User");

// Promote to admin
await _userManager.AddToRoleAsync(user, "Admin");

// Remove a role
await _userManager.RemoveFromRoleAsync(user, "Manager");

// Get user roles
var roles = await _userManager.GetRolesAsync(user);
// ["Admin", "User"]

// Check if user is in a role
var isAdmin = await _userManager.IsInRoleAsync(user, "Admin");
```

### Include Roles in JWT

```csharp
public string GenerateAccessToken(ApplicationUser user, IList<string> roles)
{
    var claims = new List<Claim>
    {
        new(ClaimTypes.NameIdentifier, user.Id),
        new(ClaimTypes.Email, user.Email!),
    };

    // Add each role as a separate claim
    foreach (var role in roles)
        claims.Add(new Claim(ClaimTypes.Role, role));

    // ... generate token with claims
}
```

---

## Using [Authorize(Roles = "...")]

### Single Role

```csharp
[ApiController]
[Route("api/[controller]")]
public class AdminController : ControllerBase
{
    // Only Admin can access
    [Authorize(Roles = "Admin")]
    [HttpGet("dashboard")]
    public IActionResult GetDashboard() => Ok(new { Message = "Admin dashboard" });

    [Authorize(Roles = "Admin")]
    [HttpDelete("users/{id}")]
    public async Task<IActionResult> DeleteUser(string id)
    {
        // Delete user logic
        return Ok();
    }
}
```

### Multiple Roles (OR — any of these roles)

```csharp
// Admin OR Manager can access
[Authorize(Roles = "Admin,Manager")]
[HttpPost]
public async Task<IActionResult> CreateProduct(CreateProductRequest request)
{
    // ...
    return Ok();
}
```

### Multiple [Authorize] Attributes (AND — all required)

```csharp
// Must be BOTH Admin AND Manager (rare but possible)
[Authorize(Roles = "Admin")]
[Authorize(Roles = "Manager")]
[HttpDelete("{id}")]
public async Task<IActionResult> Delete(int id) => Ok();
```

### Controller-Level + Action-Level

```csharp
[Authorize(Roles = "Admin,Manager")]     // All actions require Admin or Manager
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]                      // Override: anyone can browse
    public async Task<IActionResult> GetAll() => Ok();

    [HttpPost]
    public async Task<IActionResult> Create() => Ok();   // Admin or Manager

    [HttpDelete("{id}")]
    [Authorize(Roles = "Admin")]          // Override: only Admin can delete
    public async Task<IActionResult> Delete(int id) => Ok();
}
```

---

## Checking Roles in Code

```csharp
[Authorize]
[HttpPut("{id}")]
public async Task<IActionResult> Update(int id, UpdateProductRequest request)
{
    // Check role programmatically
    if (!User.IsInRole("Admin") && !User.IsInRole("Manager"))
        return Forbid();

    // Role-based logic
    if (User.IsInRole("Admin"))
    {
        // Admin can update any field
    }
    else if (User.IsInRole("Manager"))
    {
        // Manager can only update price and description
    }

    return Ok();
}
```

---

## Role-Based Policies

Convert role checks into reusable policies:

```csharp
// Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    options.AddPolicy("Management", policy =>
        policy.RequireRole("Admin", "Manager"));   // Admin OR Manager

    options.AddPolicy("Elevated", policy =>
        policy.RequireRole("Admin")
              .RequireRole("Manager"));             // Admin AND Manager
});
```

```csharp
// Usage
[Authorize(Policy = "AdminOnly")]
[HttpDelete("{id}")]
public async Task<IActionResult> Delete(int id) => Ok();

[Authorize(Policy = "Management")]
[HttpPut("{id}")]
public async Task<IActionResult> Update(int id) => Ok();
```

---

## Admin API for Managing User Roles

```csharp
[Authorize(Roles = "Admin")]
[ApiController]
[Route("api/admin/users")]
public class UserManagementController : ControllerBase
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly RoleManager<ApplicationRole> _roleManager;

    public UserManagementController(
        UserManager<ApplicationUser> userManager,
        RoleManager<ApplicationRole> roleManager)
    {
        _userManager = userManager;
        _roleManager = roleManager;
    }

    [HttpGet]
    public async Task<IActionResult> GetAllUsers()
    {
        var users = await _userManager.Users.ToListAsync();
        var userDtos = new List<UserWithRolesDto>();

        foreach (var user in users)
        {
            var roles = await _userManager.GetRolesAsync(user);
            userDtos.Add(new UserWithRolesDto(
                user.Id, user.Email!, $"{user.FirstName} {user.LastName}",
                roles.ToList(), user.IsActive));
        }

        return Ok(userDtos);
    }

    [HttpPost("{userId}/roles")]
    public async Task<IActionResult> AssignRole(string userId, AssignRoleRequest request)
    {
        var user = await _userManager.FindByIdAsync(userId);
        if (user is null) return NotFound();

        if (!await _roleManager.RoleExistsAsync(request.RoleName))
            return BadRequest(new { Message = $"Role '{request.RoleName}' does not exist" });

        if (await _userManager.IsInRoleAsync(user, request.RoleName))
            return BadRequest(new { Message = "User already has this role" });

        var result = await _userManager.AddToRoleAsync(user, request.RoleName);
        return result.Succeeded ? Ok() : BadRequest(result.Errors);
    }

    [HttpDelete("{userId}/roles/{roleName}")]
    public async Task<IActionResult> RemoveRole(string userId, string roleName)
    {
        var user = await _userManager.FindByIdAsync(userId);
        if (user is null) return NotFound();

        var result = await _userManager.RemoveFromRoleAsync(user, roleName);
        return result.Succeeded ? Ok() : BadRequest(result.Errors);
    }
}
```

---

## Role Hierarchy Example

```
Admin       → Full access (CRUD all resources, manage users)
Manager     → Manage products and orders (CRUD products, view orders)
User        → View products, manage own orders
Guest       → View products only (AllowAnonymous)
```

```csharp
[ApiController]
[Route("api/products")]
public class ProductsController : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]                              // Guest, User, Manager, Admin
    public async Task<IActionResult> GetAll() => Ok();

    [HttpGet("{id}")]
    [AllowAnonymous]                              // Guest, User, Manager, Admin
    public async Task<IActionResult> GetById(int id) => Ok();

    [HttpPost]
    [Authorize(Roles = "Manager,Admin")]          // Manager, Admin
    public async Task<IActionResult> Create() => Ok();

    [HttpPut("{id}")]
    [Authorize(Roles = "Manager,Admin")]          // Manager, Admin
    public async Task<IActionResult> Update(int id) => Ok();

    [HttpDelete("{id}")]
    [Authorize(Roles = "Admin")]                  // Admin only
    public async Task<IActionResult> Delete(int id) => Ok();
}
```

---

## Summary

| Concept                        | Description                                |
|-------------------------------|--------------------------------------------|
| `[Authorize(Roles = "X")]`    | Require role X to access                   |
| `Roles = "A,B"`               | Require role A **OR** B                    |
| Multiple `[Authorize]`         | Require role A **AND** B                  |
| `User.IsInRole("Admin")`      | Check role in code                         |
| `AddToRoleAsync()`            | Assign role to user                        |
| `RemoveFromRoleAsync()`       | Remove role from user                      |
| Role in JWT                   | `ClaimTypes.Role` claim per role           |
| `[AllowAnonymous]`            | Override: skip auth check                  |
