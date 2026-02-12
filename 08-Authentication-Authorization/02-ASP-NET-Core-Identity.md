# ASP.NET Core Identity

## What Is Identity?

ASP.NET Core Identity is a **membership system** that handles user registration, login, password hashing, roles, claims, email confirmation, two-factor authentication, and more — out of the box.

```
Identity provides:
  ✓ User management (register, login, password reset)
  ✓ Password hashing (bcrypt/PBKDF2)
  ✓ Role management
  ✓ Claims management
  ✓ Token generation (email confirm, password reset)
  ✓ Lockout (brute force protection)
  ✓ Two-factor authentication
```

---

## Setup

```bash
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
```

### Define User and Role Entities

```csharp
// Extend IdentityUser with custom properties
public class ApplicationUser : IdentityUser
{
    public string FirstName { get; set; } = string.Empty;
    public string LastName { get; set; } = string.Empty;
    public DateTime DateOfBirth { get; set; }
    public string? ProfileImageUrl { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public bool IsActive { get; set; } = true;

    // Navigation properties
    public List<Order> Orders { get; set; } = [];
    public List<RefreshToken> RefreshTokens { get; set; } = [];
}

// Optional: custom role
public class ApplicationRole : IdentityRole
{
    public string? Description { get; set; }
}
```

### Configure DbContext

```csharp
public class AppDbContext : IdentityDbContext<ApplicationUser, ApplicationRole, string>
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<Product> Products => Set<Product>();
    public DbSet<Order> Orders => Set<Order>();

    protected override void OnModelCreating(ModelBuilder builder)
    {
        base.OnModelCreating(builder);  // IMPORTANT: must call base for Identity tables

        // Optional: rename Identity tables
        builder.Entity<ApplicationUser>().ToTable("Users");
        builder.Entity<ApplicationRole>().ToTable("Roles");
        builder.Entity<IdentityUserRole<string>>().ToTable("UserRoles");
        builder.Entity<IdentityUserClaim<string>>().ToTable("UserClaims");
        builder.Entity<IdentityUserLogin<string>>().ToTable("UserLogins");
        builder.Entity<IdentityRoleClaim<string>>().ToTable("RoleClaims");
        builder.Entity<IdentityUserToken<string>>().ToTable("UserTokens");
    }
}
```

### Register Identity in Program.cs

```csharp
builder.Services.AddIdentity<ApplicationUser, ApplicationRole>(options =>
{
    // Password rules
    options.Password.RequireDigit = true;
    options.Password.RequireLowercase = true;
    options.Password.RequireUppercase = true;
    options.Password.RequireNonAlphanumeric = true;
    options.Password.RequiredLength = 8;
    options.Password.RequiredUniqueChars = 4;

    // Lockout settings
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.AllowedForNewUsers = true;

    // User settings
    options.User.RequireUniqueEmail = true;
    options.User.AllowedUserNameCharacters =
        "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-._@+";

    // Sign-in settings
    options.SignIn.RequireConfirmedEmail = false;  // Set true for production
    options.SignIn.RequireConfirmedAccount = false;
})
.AddEntityFrameworkStores<AppDbContext>()
.AddDefaultTokenProviders();
```

---

## Identity Tables Created

After running migrations, Identity creates these tables:

| Table           | Purpose                                  |
|----------------|------------------------------------------|
| Users           | User accounts (email, password hash)    |
| Roles           | Role definitions (Admin, User, etc.)    |
| UserRoles       | Many-to-many: User ↔ Role              |
| UserClaims      | User-specific claims                    |
| RoleClaims      | Role-specific claims                    |
| UserLogins      | External login providers (Google, etc.) |
| UserTokens      | Tokens (email confirmation, 2FA)        |

---

## Key Identity Services

### UserManager<T> — Manage Users

```csharp
public class AuthService
{
    private readonly UserManager<ApplicationUser> _userManager;

    public AuthService(UserManager<ApplicationUser> userManager)
        => _userManager = userManager;

    // Register
    public async Task<IdentityResult> RegisterAsync(RegisterRequest request)
    {
        var user = new ApplicationUser
        {
            UserName = request.Email,
            Email = request.Email,
            FirstName = request.FirstName,
            LastName = request.LastName
        };

        var result = await _userManager.CreateAsync(user, request.Password);

        if (result.Succeeded)
        {
            await _userManager.AddToRoleAsync(user, "User");
        }

        return result;
    }

    // Find user
    public async Task<ApplicationUser?> FindByEmailAsync(string email)
        => await _userManager.FindByEmailAsync(email);

    // Verify password
    public async Task<bool> CheckPasswordAsync(ApplicationUser user, string password)
        => await _userManager.CheckPasswordAsync(user, password);

    // Get roles
    public async Task<IList<string>> GetRolesAsync(ApplicationUser user)
        => await _userManager.GetRolesAsync(user);

    // Get claims
    public async Task<IList<Claim>> GetClaimsAsync(ApplicationUser user)
        => await _userManager.GetClaimsAsync(user);

    // Change password
    public async Task<IdentityResult> ChangePasswordAsync(
        ApplicationUser user, string currentPassword, string newPassword)
        => await _userManager.ChangePasswordAsync(user, currentPassword, newPassword);
}
```

### RoleManager<T> — Manage Roles

```csharp
public class RoleService
{
    private readonly RoleManager<ApplicationRole> _roleManager;

    public RoleService(RoleManager<ApplicationRole> roleManager)
        => _roleManager = roleManager;

    public async Task CreateRoleAsync(string roleName, string? description = null)
    {
        if (!await _roleManager.RoleExistsAsync(roleName))
        {
            await _roleManager.CreateAsync(new ApplicationRole
            {
                Name = roleName,
                Description = description
            });
        }
    }

    public async Task<List<ApplicationRole>> GetAllRolesAsync()
        => await _roleManager.Roles.ToListAsync();
}
```

### SignInManager<T> — Handle Sign-In

```csharp
public class LoginService
{
    private readonly SignInManager<ApplicationUser> _signInManager;
    private readonly UserManager<ApplicationUser> _userManager;

    public LoginService(
        SignInManager<ApplicationUser> signInManager,
        UserManager<ApplicationUser> userManager)
    {
        _signInManager = signInManager;
        _userManager = userManager;
    }

    public async Task<SignInResult> LoginAsync(string email, string password)
    {
        var user = await _userManager.FindByEmailAsync(email);
        if (user is null)
            return SignInResult.Failed;

        return await _signInManager.CheckPasswordSignInAsync(
            user, password, lockoutOnFailure: true);
    }
}
```

---

## Registration and Login Flow

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly ITokenService _tokenService;

    public AuthController(
        UserManager<ApplicationUser> userManager,
        ITokenService tokenService)
    {
        _userManager = userManager;
        _tokenService = tokenService;
    }

    [HttpPost("register")]
    public async Task<IActionResult> Register(RegisterRequest request)
    {
        var user = new ApplicationUser
        {
            UserName = request.Email,
            Email = request.Email,
            FirstName = request.FirstName,
            LastName = request.LastName
        };

        var result = await _userManager.CreateAsync(user, request.Password);

        if (!result.Succeeded)
        {
            return BadRequest(new
            {
                Errors = result.Errors.Select(e => e.Description)
            });
        }

        await _userManager.AddToRoleAsync(user, "User");
        return Ok(new { Message = "Registration successful" });
    }

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginRequest request)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);
        if (user is null || !user.IsActive)
            return Unauthorized(new { Message = "Invalid credentials" });

        // Check lockout
        if (await _userManager.IsLockedOutAsync(user))
            return Unauthorized(new { Message = "Account is locked. Try again later." });

        // Verify password
        var validPassword = await _userManager.CheckPasswordAsync(user, request.Password);
        if (!validPassword)
        {
            await _userManager.AccessFailedAsync(user);  // Increment failed count
            return Unauthorized(new { Message = "Invalid credentials" });
        }

        // Reset failed count on success
        await _userManager.ResetAccessFailedCountAsync(user);

        // Generate tokens
        var roles = await _userManager.GetRolesAsync(user);
        var token = _tokenService.GenerateAccessToken(user, roles);
        var refreshToken = _tokenService.GenerateRefreshToken();

        return Ok(new AuthResponse(
            AccessToken: token,
            RefreshToken: refreshToken,
            ExpiresAt: DateTime.UtcNow.AddMinutes(30),
            User: new UserDto(user.Id, $"{user.FirstName} {user.LastName}",
                              user.Email!, roles.ToList())));
    }
}
```

---

## Seed Roles and Admin User

```csharp
// Extensions/IdentitySeeder.cs
public static class IdentitySeeder
{
    public static async Task SeedRolesAndAdminAsync(this IServiceProvider serviceProvider)
    {
        using var scope = serviceProvider.CreateScope();
        var roleManager = scope.ServiceProvider
            .GetRequiredService<RoleManager<ApplicationRole>>();
        var userManager = scope.ServiceProvider
            .GetRequiredService<UserManager<ApplicationUser>>();

        // Create roles
        string[] roles = ["Admin", "User", "Manager"];
        foreach (var role in roles)
        {
            if (!await roleManager.RoleExistsAsync(role))
                await roleManager.CreateAsync(new ApplicationRole { Name = role });
        }

        // Create admin user
        var adminEmail = "admin@example.com";
        if (await userManager.FindByEmailAsync(adminEmail) is null)
        {
            var admin = new ApplicationUser
            {
                UserName = adminEmail,
                Email = adminEmail,
                FirstName = "System",
                LastName = "Admin",
                EmailConfirmed = true
            };

            await userManager.CreateAsync(admin, "Admin@123!");
            await userManager.AddToRoleAsync(admin, "Admin");
        }
    }
}

// Program.cs — run seeder after building the app
var app = builder.Build();
await app.Services.SeedRolesAndAdminAsync();
```

---

## Identity without UI (API-Only)

For APIs, you typically don't want Identity's default cookie/UI behavior:

```csharp
// Use AddIdentityCore instead of AddIdentity (no cookie auth, no sign-in manager)
builder.Services.AddIdentityCore<ApplicationUser>(options =>
{
    options.Password.RequiredLength = 8;
    options.User.RequireUniqueEmail = true;
})
.AddRoles<ApplicationRole>()
.AddEntityFrameworkStores<AppDbContext>()
.AddDefaultTokenProviders();

// Then add JWT authentication separately
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => { /* JWT config */ });
```

---

## Summary

| Component             | Purpose                                         |
|----------------------|-------------------------------------------------|
| `UserManager<T>`      | Create, find, update, delete users              |
| `RoleManager<T>`      | Create and manage roles                         |
| `SignInManager<T>`     | Handle sign-in/out (cookie-based)              |
| `AddIdentity`         | Full Identity (cookies + UI support)            |
| `AddIdentityCore`     | API-only Identity (no cookies)                  |
| Password hashing      | Automatic (PBKDF2 by default)                  |
| Lockout               | Auto-locks after N failed attempts              |
| Token providers       | Email confirmation, password reset tokens       |
