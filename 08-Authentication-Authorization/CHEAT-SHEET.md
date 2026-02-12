# Authentication & Authorization — Quick Revision Cheat Sheet

## Authentication vs Authorization
```
Authentication (AuthN) → WHO are you?     (login, JWT, cookies)
Authorization  (AuthZ) → WHAT can you do? (roles, policies, claims)
```

## JWT Authentication
```csharp
// Generate token
var claims = new[] {
    new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
    new Claim(ClaimTypes.Email, user.Email),
    new Claim(ClaimTypes.Role, "Admin")
};
var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secretKey));
var token = new JwtSecurityToken(
    issuer: "myapp", audience: "myapp",
    claims: claims, expires: DateTime.UtcNow.AddHours(1),
    signingCredentials: new SigningCredentials(key, SecurityAlgorithms.HmacSha256));
return new JwtSecurityTokenHandler().WriteToken(token);

// Validate (Program.cs)
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => {
        options.TokenValidationParameters = new TokenValidationParameters {
            ValidateIssuer = true, ValidIssuer = "myapp",
            ValidateAudience = true, ValidAudience = "myapp",
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(key))
        };
    });
```

## Refresh Tokens
```
Access Token:  Short-lived (15-60 min), sent with every request
Refresh Token: Long-lived (7-30 days), stored in DB, used to get new access token

Flow: Login → Access + Refresh → Access expires → POST /refresh → New tokens
```

## ASP.NET Core Identity
```csharp
builder.Services.AddIdentity<ApplicationUser, IdentityRole>()
    .AddEntityFrameworkStores<AppDbContext>()
    .AddDefaultTokenProviders();
// Provides: user management, password hashing, roles, email confirmation, 2FA
```

## Role-Based Authorization
```csharp
[Authorize(Roles = "Admin")]                       // Only Admin role
[Authorize(Roles = "Admin,Manager")]               // Admin OR Manager
```

## Claims-Based Authorization
```csharp
[Authorize(Policy = "CanEditProducts")]
// Registration:
options.AddPolicy("CanEditProducts", p => p.RequireClaim("Permission", "EditProducts"));
```

## Policy-Based Authorization
```csharp
options.AddPolicy("MinAge18", p => p.AddRequirements(new MinAgeRequirement(18)));

public class MinAgeHandler : AuthorizationHandler<MinAgeRequirement> {
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext ctx, MinAgeRequirement req) {
        var dob = ctx.User.FindFirstValue("DateOfBirth");
        // Check age, call ctx.Succeed(req) or do nothing
    }
}
```

## OAuth 2.0 / OpenID Connect
```
OAuth 2.0:  Authorization (access to resources)
OpenID Connect: Authentication (who is the user) — built on OAuth 2.0

Authorization Code Flow (most secure):
  1. App → redirect to Auth Server (/authorize)
  2. User logs in → Auth Server redirects back with code
  3. App → exchanges code for tokens (server-to-server)
  4. App receives access_token + id_token
```

## External Auth (Google, GitHub)
```csharp
builder.Services.AddAuthentication()
    .AddGoogle(o => { o.ClientId = "..."; o.ClientSecret = "..."; })
    .AddGitHub(o => { o.ClientId = "..."; o.ClientSecret = "..."; });
```

## Cookie Authentication
```csharp
await HttpContext.SignInAsync(new ClaimsPrincipal(identity),
    new AuthenticationProperties { IsPersistent = true });
// Cookies: HttpOnly, Secure, SameSite=Strict
```

## Quick Reference
```
[Authorize]                    → Must be authenticated
[Authorize(Roles = "Admin")]   → Must have Admin role
[Authorize(Policy = "X")]      → Must satisfy policy X
[AllowAnonymous]               → Skip auth (on specific action)
```
