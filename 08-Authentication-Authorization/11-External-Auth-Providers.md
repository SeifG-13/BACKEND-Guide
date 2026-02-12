# External Authentication Providers (Google, Microsoft)

## What Is External Authentication?

External authentication (social login) lets users sign in with their existing accounts (Google, Microsoft, GitHub, etc.) instead of creating a new username/password. It uses **OAuth 2.0** and **OpenID Connect** under the hood.

```
Traditional Login:
  User → Create account → Remember password → Login

External Login:
  User → "Sign in with Google" → Redirected to Google → Consent → Redirected back → Logged in
```

---

## OAuth 2.0 Flow (Authorization Code)

```
1. User clicks "Sign in with Google"
2. Your app redirects to Google's login page
3. User authenticates with Google
4. Google redirects back to your app with an authorization code
5. Your app exchanges the code for an access token
6. Your app reads user info (email, name) from the token/claims
7. Your app creates or finds the local user and signs them in

┌──────────┐    ┌──────────────┐    ┌──────────┐
│  Client   │───→│  Your API     │───→│  Google   │
│ (Browser) │    │  (Backend)    │    │  (OAuth)  │
│           │←───│               │←───│           │
└──────────┘    └──────────────┘    └──────────┘
  1. Click        2. Redirect        3. Login
  7. Logged in    5. Exchange code    4. Code back
                  6. Get user info
```

---

## Setup — Google Authentication

### 1. Create Google OAuth Credentials

```
1. Go to https://console.cloud.google.com
2. Create a project (or select existing)
3. Go to APIs & Services → Credentials
4. Create OAuth 2.0 Client ID
5. Set Authorized redirect URI:
   https://localhost:5001/signin-google  (development)
   https://yourapp.com/signin-google     (production)
6. Copy Client ID and Client Secret
```

### 2. Install Package

```bash
dotnet add package Microsoft.AspNetCore.Authentication.Google
```

### 3. Configuration

```json
// appsettings.json
{
  "Authentication": {
    "Google": {
      "ClientId": "your-client-id.apps.googleusercontent.com",
      "ClientSecret": "your-client-secret"
    }
  }
}
```

### 4. Register in Program.cs

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = GoogleDefaults.AuthenticationScheme;
})
.AddCookie()
.AddGoogle(options =>
{
    options.ClientId = builder.Configuration["Authentication:Google:ClientId"]!;
    options.ClientSecret = builder.Configuration["Authentication:Google:ClientSecret"]!;

    // Request additional scopes
    options.Scope.Add("profile");
    options.Scope.Add("email");

    // Map claims from Google
    options.ClaimActions.MapJsonKey(ClaimTypes.GivenName, "given_name");
    options.ClaimActions.MapJsonKey(ClaimTypes.Surname, "family_name");
    options.ClaimActions.MapJsonKey("picture", "picture");
});
```

---

## Setup — Microsoft Authentication

### 1. Register App in Azure AD

```
1. Go to https://portal.azure.com → Azure Active Directory
2. App registrations → New registration
3. Set Redirect URI:
   https://localhost:5001/signin-microsoft
4. Copy Application (client) ID and Directory (tenant) ID
5. Certificates & secrets → New client secret → Copy value
```

### 2. Install Package

```bash
dotnet add package Microsoft.AspNetCore.Authentication.MicrosoftAccount
```

### 3. Configuration

```json
{
  "Authentication": {
    "Microsoft": {
      "ClientId": "your-application-id",
      "ClientSecret": "your-client-secret"
    }
  }
}
```

### 4. Register

```csharp
builder.Services.AddAuthentication()
.AddMicrosoftAccount(options =>
{
    options.ClientId = builder.Configuration["Authentication:Microsoft:ClientId"]!;
    options.ClientSecret = builder.Configuration["Authentication:Microsoft:ClientSecret"]!;
});
```

---

## Setup — GitHub Authentication

```bash
dotnet add package AspNet.Security.OAuth.GitHub
```

```csharp
builder.Services.AddAuthentication()
.AddGitHub(options =>
{
    options.ClientId = builder.Configuration["Authentication:GitHub:ClientId"]!;
    options.ClientSecret = builder.Configuration["Authentication:GitHub:ClientSecret"]!;
    options.Scope.Add("user:email");
});
```

---

## Multiple Providers Together

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultSignInScheme = CookieAuthenticationDefaults.AuthenticationScheme;
})
.AddCookie()
.AddGoogle(options =>
{
    options.ClientId = builder.Configuration["Authentication:Google:ClientId"]!;
    options.ClientSecret = builder.Configuration["Authentication:Google:ClientSecret"]!;
})
.AddMicrosoftAccount(options =>
{
    options.ClientId = builder.Configuration["Authentication:Microsoft:ClientId"]!;
    options.ClientSecret = builder.Configuration["Authentication:Microsoft:ClientSecret"]!;
})
.AddGitHub(options =>
{
    options.ClientId = builder.Configuration["Authentication:GitHub:ClientId"]!;
    options.ClientSecret = builder.Configuration["Authentication:GitHub:ClientSecret"]!;
});
```

---

## External Login Controller (API-Style with JWT)

For APIs, the flow is different — you redirect to the provider, then on callback issue your own JWT:

```csharp
[ApiController]
[Route("api/[controller]")]
public class ExternalAuthController : ControllerBase
{
    private readonly IExternalAuthService _externalAuthService;

    public ExternalAuthController(IExternalAuthService externalAuthService)
        => _externalAuthService = externalAuthService;

    // Step 1: Redirect user to external provider
    [HttpGet("login/{provider}")]
    public IActionResult ExternalLogin(string provider)
    {
        var redirectUrl = Url.Action(nameof(ExternalLoginCallback), new { provider });

        var properties = new AuthenticationProperties
        {
            RedirectUri = redirectUrl,
            Items = { { "LoginProvider", provider } }
        };

        return Challenge(properties, provider);
    }

    // Step 2: Handle callback from provider
    [HttpGet("callback/{provider}")]
    public async Task<IActionResult> ExternalLoginCallback(string provider)
    {
        var result = await HttpContext.AuthenticateAsync(
            CookieAuthenticationDefaults.AuthenticationScheme);

        if (!result.Succeeded)
            return Unauthorized(new { Message = "External authentication failed" });

        var claims = result.Principal!.Claims.ToList();

        var email = claims.FirstOrDefault(c => c.Type == ClaimTypes.Email)?.Value;
        var name = claims.FirstOrDefault(c => c.Type == ClaimTypes.Name)?.Value;
        var externalId = claims.FirstOrDefault(c => c.Type == ClaimTypes.NameIdentifier)?.Value;

        // Find or create local user
        var authResponse = await _externalAuthService.HandleExternalLoginAsync(
            provider, externalId!, email!, name!);

        // Redirect to frontend with JWT token
        return Redirect($"https://yourapp.com/auth/callback?token={authResponse.AccessToken}");
    }
}
```

---

## External Auth Service

```csharp
public class ExternalAuthService : IExternalAuthService
{
    private readonly AppDbContext _context;
    private readonly ITokenService _tokenService;

    public ExternalAuthService(AppDbContext context, ITokenService tokenService)
    {
        _context = context;
        _tokenService = tokenService;
    }

    public async Task<AuthResponse> HandleExternalLoginAsync(
        string provider, string externalId, string email, string name)
    {
        // Check if this external login is already linked
        var externalLogin = await _context.ExternalLogins
            .Include(e => e.User)
            .FirstOrDefaultAsync(e =>
                e.Provider == provider && e.ExternalId == externalId);

        User user;

        if (externalLogin is not null)
        {
            // Existing user — just sign in
            user = externalLogin.User;
            user.LastLoginAt = DateTime.UtcNow;
        }
        else
        {
            // Check if user exists with this email
            user = await _context.Users
                .FirstOrDefaultAsync(u => u.Email == email)
                ?? new User
                {
                    Email = email,
                    FirstName = name.Split(' ').First(),
                    LastName = name.Split(' ').Last(),
                    IsActive = true
                };

            if (user.Id == Guid.Empty)
                _context.Users.Add(user);

            // Link external login
            _context.ExternalLogins.Add(new ExternalLogin
            {
                Provider = provider,
                ExternalId = externalId,
                User = user
            });
        }

        await _context.SaveChangesAsync();

        var accessToken = _tokenService.GenerateAccessToken(user);
        var refreshToken = _tokenService.GenerateRefreshToken();

        user.RefreshToken = refreshToken;
        user.RefreshTokenExpiresAt = DateTime.UtcNow.AddDays(7);
        await _context.SaveChangesAsync();

        return new AuthResponse(accessToken, refreshToken, DateTime.UtcNow.AddMinutes(30));
    }
}
```

---

## External Login Entity

```csharp
public class ExternalLogin
{
    public Guid Id { get; set; } = Guid.NewGuid();
    public string Provider { get; set; } = string.Empty;   // "Google", "Microsoft"
    public string ExternalId { get; set; } = string.Empty;  // Provider's user ID
    public Guid UserId { get; set; }
    public User User { get; set; } = null!;
    public DateTime LinkedAt { get; set; } = DateTime.UtcNow;
}

// DbContext
public DbSet<ExternalLogin> ExternalLogins => Set<ExternalLogin>();

// Fluent config
modelBuilder.Entity<ExternalLogin>(entity =>
{
    entity.HasIndex(e => new { e.Provider, e.ExternalId }).IsUnique();
    entity.HasOne(e => e.User)
        .WithMany()
        .HasForeignKey(e => e.UserId)
        .OnDelete(DeleteBehavior.Cascade);
});
```

---

## Handling Claims from Providers

Each provider returns different claims. Here's what you typically get:

| Claim              | Google                      | Microsoft                  | GitHub              |
|-------------------|-----------------------------|----------------------------|---------------------|
| Email              | `ClaimTypes.Email`          | `ClaimTypes.Email`         | Scope `user:email`  |
| Name               | `ClaimTypes.Name`           | `ClaimTypes.Name`          | `ClaimTypes.Name`   |
| External ID        | `ClaimTypes.NameIdentifier` | `ClaimTypes.NameIdentifier`| `ClaimTypes.NameIdentifier` |
| Profile picture    | Custom claim `picture`      | N/A                        | `urn:github:avatar`  |

### Accessing Claims in the Callback

```csharp
var externalUser = result.Principal!;

var email = externalUser.FindFirstValue(ClaimTypes.Email);
var name = externalUser.FindFirstValue(ClaimTypes.Name);
var externalId = externalUser.FindFirstValue(ClaimTypes.NameIdentifier);
var picture = externalUser.FindFirstValue("picture");  // Google
```

---

## Security Considerations

```
✓ Always validate the state parameter (ASP.NET does this automatically)
✓ Use HTTPS for redirect URIs
✓ Store client secrets securely (User Secrets, Azure Key Vault)
✓ Validate email is verified before trusting it
✓ Handle the case where provider doesn't return an email
✗ Never store access tokens from providers long-term (they expire)
✗ Never trust provider data blindly — validate and sanitize
```

---

## Summary

| Concept                    | Description                                        |
|---------------------------|----------------------------------------------------|
| External authentication    | Sign in with Google, Microsoft, GitHub, etc.      |
| OAuth 2.0                  | Authorization framework used by all providers     |
| Authorization Code flow    | Redirect → Login → Code → Token → User info      |
| `AddGoogle()`              | Built-in Google authentication middleware         |
| `AddMicrosoftAccount()`    | Built-in Microsoft authentication middleware      |
| ExternalLogin entity       | Links provider ID to local user                   |
| Challenge                  | Starts the OAuth redirect flow                    |
| Callback                   | Handles the provider's response                   |
| Find or create user        | Link external identity to local user account      |
| Multiple providers         | Users can link multiple external accounts         |
