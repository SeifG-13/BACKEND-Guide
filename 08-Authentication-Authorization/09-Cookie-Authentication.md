# Cookie Authentication

## What Is Cookie Authentication?

Cookie authentication stores the user's session in an **encrypted cookie** that the browser sends automatically with every request. It's the default auth mechanism for MVC/Razor/Blazor Server apps.

```
JWT (API):       Client manually attaches token → Authorization: Bearer xxx
Cookie (Web):    Browser automatically sends cookie → Cookie: .AspNetCore.Auth=xxx
```

---

## When to Use Cookies vs JWT

| Aspect              | Cookie Auth                    | JWT Auth                        |
|--------------------|--------------------------------|---------------------------------|
| Best for            | MVC, Razor Pages, Blazor     | APIs, SPAs, Mobile              |
| Storage             | Browser cookie (automatic)   | Client stores token manually    |
| Sent by             | Browser (automatic)          | Client code (manual header)     |
| Server state        | Can be stateful (session)    | Stateless                       |
| Revocation          | Easy (delete/expire cookie)  | Hard (wait for token expiry)    |
| CSRF protection     | Needed (AntiForgery)         | Not needed                      |
| Cross-domain        | Same-site by default         | Works cross-domain              |

---

## Basic Setup

```csharp
// Program.cs
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.Cookie.Name = "YourApp.Auth";
        options.Cookie.HttpOnly = true;         // Not accessible via JavaScript
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;  // HTTPS only
        options.Cookie.SameSite = SameSiteMode.Strict;            // CSRF protection
        options.ExpireTimeSpan = TimeSpan.FromHours(8);
        options.SlidingExpiration = true;        // Refresh on activity

        // Redirect paths (for MVC apps)
        options.LoginPath = "/auth/login";
        options.LogoutPath = "/auth/logout";
        options.AccessDeniedPath = "/auth/access-denied";

        // For API responses (return 401/403 instead of redirects)
        options.Events.OnRedirectToLogin = context =>
        {
            context.Response.StatusCode = StatusCodes.Status401Unauthorized;
            return Task.CompletedTask;
        };
        options.Events.OnRedirectToAccessDenied = context =>
        {
            context.Response.StatusCode = StatusCodes.Status403Forbidden;
            return Task.CompletedTask;
        };
    });

app.UseAuthentication();
app.UseAuthorization();
```

---

## Login and Logout

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly UserManager<ApplicationUser> _userManager;

    public AuthController(UserManager<ApplicationUser> userManager)
        => _userManager = userManager;

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginRequest request)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);
        if (user is null || !await _userManager.CheckPasswordAsync(user, request.Password))
            return Unauthorized(new { Message = "Invalid credentials" });

        var roles = await _userManager.GetRolesAsync(user);

        // Create claims for the cookie
        var claims = new List<Claim>
        {
            new(ClaimTypes.NameIdentifier, user.Id),
            new(ClaimTypes.Email, user.Email!),
            new(ClaimTypes.Name, $"{user.FirstName} {user.LastName}"),
        };

        foreach (var role in roles)
            claims.Add(new Claim(ClaimTypes.Role, role));

        var identity = new ClaimsIdentity(claims,
            CookieAuthenticationDefaults.AuthenticationScheme);

        var principal = new ClaimsPrincipal(identity);

        // Sign in — this creates the encrypted cookie
        await HttpContext.SignInAsync(
            CookieAuthenticationDefaults.AuthenticationScheme,
            principal,
            new AuthenticationProperties
            {
                IsPersistent = request.RememberMe,   // Survives browser close
                ExpiresUtc = DateTimeOffset.UtcNow.AddHours(8)
            });

        return Ok(new { Message = "Logged in successfully" });
    }

    [Authorize]
    [HttpPost("logout")]
    public async Task<IActionResult> Logout()
    {
        await HttpContext.SignOutAsync(
            CookieAuthenticationDefaults.AuthenticationScheme);
        return Ok(new { Message = "Logged out" });
    }
}
```

---

## Cookie Options Explained

```csharp
options.Cookie.Name = "YourApp.Auth";           // Cookie name in browser
options.Cookie.HttpOnly = true;                  // JS can't read it (XSS protection)
options.Cookie.SecurePolicy = CookieSecurePolicy.Always;  // HTTPS only
options.Cookie.SameSite = SameSiteMode.Strict;  // Prevents CSRF
options.Cookie.Domain = ".yourdomain.com";       // Share across subdomains
options.Cookie.Path = "/";                       // Available for all paths
options.Cookie.MaxAge = TimeSpan.FromDays(30);   // Browser-side expiration
```

| Setting          | Value     | Effect                                    |
|-----------------|-----------|-------------------------------------------|
| HttpOnly         | true     | Cookie invisible to JavaScript            |
| Secure           | Always   | Only sent over HTTPS                      |
| SameSite: Strict | Strict   | Never sent cross-site (strongest CSRF)    |
| SameSite: Lax    | Lax      | Sent on top-level navigations             |
| SameSite: None   | None     | Sent cross-site (requires Secure=true)    |

---

## Sliding vs Absolute Expiration

```csharp
// Sliding expiration: resets timer on each request
options.ExpireTimeSpan = TimeSpan.FromHours(2);
options.SlidingExpiration = true;
// Active user → cookie keeps renewing
// Inactive for 2 hours → cookie expires

// Absolute expiration: fixed end time
await HttpContext.SignInAsync(scheme, principal, new AuthenticationProperties
{
    IsPersistent = true,
    ExpiresUtc = DateTimeOffset.UtcNow.AddHours(8),  // Expires in exactly 8 hours
    AllowRefresh = true                                // Allow sliding within absolute
});
```

---

## Cookie with JWT Hybrid (APIs Serving Web Apps)

Use cookies for browser requests and JWT for API requests:

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = "SmartScheme";
    options.DefaultChallengeScheme = "SmartScheme";
})
.AddCookie("Cookie", options =>
{
    options.Cookie.Name = "YourApp.Auth";
    options.Cookie.HttpOnly = true;
})
.AddJwtBearer("Bearer", options =>
{
    options.TokenValidationParameters = new TokenValidationParameters { /* ... */ };
})
.AddPolicyScheme("SmartScheme", "Smart", options =>
{
    options.ForwardDefaultSelector = context =>
    {
        // If request has Authorization header → use JWT
        if (context.Request.Headers.ContainsKey("Authorization"))
            return "Bearer";

        // Otherwise → use Cookie
        return "Cookie";
    };
});
```

---

## Cookie Events

```csharp
options.Events = new CookieAuthenticationEvents
{
    OnValidatePrincipal = async context =>
    {
        // Validate on every request (e.g., check if user is still active)
        var userManager = context.HttpContext.RequestServices
            .GetRequiredService<UserManager<ApplicationUser>>();

        var userId = context.Principal?.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        if (userId is null)
        {
            context.RejectPrincipal();
            await context.HttpContext.SignOutAsync();
            return;
        }

        var user = await userManager.FindByIdAsync(userId);
        if (user is null || !user.IsActive)
        {
            context.RejectPrincipal();
            await context.HttpContext.SignOutAsync();
        }
    },

    OnSignedIn = context =>
    {
        // Log successful sign-in
        var email = context.Principal?.FindFirst(ClaimTypes.Email)?.Value;
        Console.WriteLine($"User signed in: {email}");
        return Task.CompletedTask;
    },

    OnSigningOut = context =>
    {
        // Cleanup on sign-out
        return Task.CompletedTask;
    }
};
```

---

## Anti-Forgery (CSRF Protection)

Cookies are automatically sent by the browser, making CSRF attacks possible:

```csharp
// Program.cs
builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-XSRF-TOKEN";  // Custom header name
    options.Cookie.Name = "XSRF-TOKEN";
    options.Cookie.HttpOnly = false;       // JS needs to read this one
});

// Controller
[Authorize]
[ValidateAntiForgeryToken]
[HttpPost]
public async Task<IActionResult> Create(CreateProductRequest request)
{
    // Protected against CSRF
    return Ok();
}
```

---

## Summary

| Concept                  | Description                                    |
|-------------------------|------------------------------------------------|
| Cookie auth              | Session stored in encrypted browser cookie    |
| `HttpContext.SignInAsync` | Creates the auth cookie                       |
| `HttpContext.SignOutAsync`| Deletes the auth cookie                       |
| HttpOnly                 | Prevents XSS (JS can't access)               |
| Secure                   | HTTPS-only cookies                            |
| SameSite                 | CSRF protection                               |
| Sliding expiration       | Timer resets on activity                      |
| IsPersistent             | Cookie survives browser close                 |
| Anti-forgery             | CSRF tokens for form submissions              |
| Best for                 | MVC, Razor Pages, Blazor Server apps          |
