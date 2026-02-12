# OAuth 2.0 and OpenID Connect

## What Are They?

| Protocol          | Purpose                                          |
|------------------|--------------------------------------------------|
| OAuth 2.0         | **Authorization** — lets apps access resources on behalf of a user |
| OpenID Connect    | **Authentication** — identity layer built on top of OAuth 2.0     |

```
OAuth 2.0:   "Allow this app to access my Google Drive"     → Authorization
OIDC:        "Log in with Google" (verify who the user is)  → Authentication
```

---

## OAuth 2.0 Flows

### Authorization Code Flow (Most Common for Web Apps)

```
1. User clicks "Login with Google"
2. App redirects to Google's authorization server
3. User logs in and grants permissions
4. Google redirects back with an authorization code
5. App exchanges code for access token (server-side)
6. App uses access token to call Google APIs

    User            Your App           Google Auth          Google API
     │                 │                    │                    │
     │──Click Login───→│                    │                    │
     │                 │───Redirect────────→│                    │
     │                 │                    │←──User Logs In─────│
     │←───────────Redirect + Code──────────│                    │
     │                 │───Exchange Code───→│                    │
     │                 │←──Access Token─────│                    │
     │                 │───Use Token────────────────────────────→│
     │                 │←──User Data────────────────────────────│
```

---

## Setup: Google Authentication

```bash
dotnet add package Microsoft.AspNetCore.Authentication.Google
```

```csharp
// Program.cs
builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options => { /* JWT config */ })
.AddGoogle(options =>
{
    options.ClientId = builder.Configuration["Google:ClientId"]!;
    options.ClientSecret = builder.Configuration["Google:ClientSecret"]!;
    options.CallbackPath = "/signin-google";  // Default callback path

    // Request additional scopes
    options.Scope.Add("profile");
    options.Scope.Add("email");

    // Map Google claims to standard claims
    options.ClaimActions.MapJsonKey(ClaimTypes.GivenName, "given_name");
    options.ClaimActions.MapJsonKey(ClaimTypes.Surname, "family_name");
    options.ClaimActions.MapJsonKey("picture", "picture");
});
```

```json
// appsettings.json
{
  "Google": {
    "ClientId": "your-client-id.apps.googleusercontent.com",
    "ClientSecret": "your-client-secret"
  }
}
```

---

## Setup: GitHub Authentication

```bash
dotnet add package AspNet.Security.OAuth.GitHub
```

```csharp
builder.Services.AddAuthentication()
    .AddGitHub(options =>
    {
        options.ClientId = builder.Configuration["GitHub:ClientId"]!;
        options.ClientSecret = builder.Configuration["GitHub:ClientSecret"]!;
        options.Scope.Add("user:email");
    });
```

---

## External Login Controller (API Pattern)

For SPAs and mobile apps, handle the OAuth flow server-side and return a JWT:

```csharp
[ApiController]
[Route("api/[controller]")]
public class ExternalAuthController : ControllerBase
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly SignInManager<ApplicationUser> _signInManager;
    private readonly ITokenService _tokenService;

    public ExternalAuthController(
        UserManager<ApplicationUser> userManager,
        SignInManager<ApplicationUser> signInManager,
        ITokenService tokenService)
    {
        _userManager = userManager;
        _signInManager = signInManager;
        _tokenService = tokenService;
    }

    // Step 1: Redirect to external provider
    [HttpGet("login/{provider}")]
    public IActionResult ExternalLogin(string provider, string returnUrl = "/")
    {
        var properties = _signInManager.ConfigureExternalAuthenticationProperties(
            provider, Url.Action(nameof(ExternalLoginCallback), new { returnUrl }));

        return Challenge(properties, provider);
    }

    // Step 2: Handle callback from provider
    [HttpGet("callback")]
    public async Task<IActionResult> ExternalLoginCallback(string returnUrl = "/")
    {
        var info = await _signInManager.GetExternalLoginInfoAsync();
        if (info is null)
            return BadRequest(new { Message = "External login failed" });

        // Try to find existing user with this external login
        var user = await _userManager.FindByLoginAsync(info.LoginProvider, info.ProviderKey);

        if (user is null)
        {
            // Check if user exists by email
            var email = info.Principal.FindFirst(ClaimTypes.Email)?.Value;
            if (email is not null)
                user = await _userManager.FindByEmailAsync(email);

            if (user is null)
            {
                // Create new user
                user = new ApplicationUser
                {
                    UserName = email,
                    Email = email,
                    FirstName = info.Principal.FindFirst(ClaimTypes.GivenName)?.Value ?? "",
                    LastName = info.Principal.FindFirst(ClaimTypes.Surname)?.Value ?? "",
                    EmailConfirmed = true  // Email verified by provider
                };

                var createResult = await _userManager.CreateAsync(user);
                if (!createResult.Succeeded)
                    return BadRequest(createResult.Errors);

                await _userManager.AddToRoleAsync(user, "User");
            }

            // Link external login to user
            await _userManager.AddLoginAsync(user, info);
        }

        // Generate JWT
        var roles = await _userManager.GetRolesAsync(user);
        var accessToken = _tokenService.GenerateAccessToken(user, roles);

        // Redirect to frontend with token
        return Redirect($"{returnUrl}?token={accessToken}");
    }
}
```

---

## Multiple Providers

```csharp
builder.Services.AddAuthentication()
    .AddGoogle(options =>
    {
        options.ClientId = builder.Configuration["Google:ClientId"]!;
        options.ClientSecret = builder.Configuration["Google:ClientSecret"]!;
    })
    .AddGitHub(options =>
    {
        options.ClientId = builder.Configuration["GitHub:ClientId"]!;
        options.ClientSecret = builder.Configuration["GitHub:ClientSecret"]!;
    })
    .AddMicrosoftAccount(options =>
    {
        options.ClientId = builder.Configuration["Microsoft:ClientId"]!;
        options.ClientSecret = builder.Configuration["Microsoft:ClientSecret"]!;
    });
```

```csharp
// Frontend buttons:
// "Login with Google"    → GET /api/external-auth/login/Google
// "Login with GitHub"    → GET /api/external-auth/login/GitHub
// "Login with Microsoft" → GET /api/external-auth/login/Microsoft
```

---

## OpenID Connect (Generic OIDC Provider)

For identity providers that support OIDC (Keycloak, Auth0, Azure AD):

```bash
dotnet add package Microsoft.AspNetCore.Authentication.OpenIdConnect
```

```csharp
builder.Services.AddAuthentication()
    .AddOpenIdConnect("oidc", options =>
    {
        options.Authority = "https://your-identity-server.com";
        options.ClientId = "your-client-id";
        options.ClientSecret = "your-client-secret";
        options.ResponseType = "code";           // Authorization code flow
        options.SaveTokens = true;

        options.Scope.Add("openid");
        options.Scope.Add("profile");
        options.Scope.Add("email");

        options.TokenValidationParameters = new TokenValidationParameters
        {
            NameClaimType = "name",
            RoleClaimType = "role"
        };
    });
```

---

## OAuth2 Key Concepts

| Term                  | Description                                          |
|----------------------|------------------------------------------------------|
| Resource Owner        | The user who owns the data                          |
| Client                | Your application requesting access                  |
| Authorization Server  | Issues tokens (Google, GitHub, Auth0)               |
| Resource Server       | API that accepts tokens (your API)                  |
| Authorization Code    | Temporary code exchanged for tokens                 |
| Access Token          | Token to access protected resources                 |
| Refresh Token         | Token to get new access tokens                      |
| Scope                 | Permissions requested (email, profile, etc.)        |
| Client ID             | Public identifier for your app                      |
| Client Secret         | Private key for your app (keep secret!)             |
| Redirect URI          | Where the provider sends the user after auth        |

---

## Security Best Practices

```
✓ Always use HTTPS
✓ Use Authorization Code flow (not Implicit)
✓ Validate state parameter to prevent CSRF
✓ Store Client Secret in environment variables / secrets manager
✓ Validate the ID token signature
✓ Use PKCE (Proof Key for Code Exchange) for public clients
✓ Request minimum required scopes
✗ Never expose Client Secret in frontend code
✗ Never use Implicit flow for new applications
```

---

## Summary

| Concept                | Description                                     |
|-----------------------|-------------------------------------------------|
| OAuth 2.0              | Authorization protocol (access delegation)     |
| OpenID Connect         | Authentication layer on top of OAuth 2.0       |
| Authorization Code     | Most secure flow for web apps                  |
| `AddGoogle()`          | Built-in Google OAuth integration              |
| `AddOpenIdConnect()`   | Generic OIDC provider integration              |
| External login         | Link provider accounts to local users          |
| Scopes                 | Define what data/access you're requesting      |
| PKCE                   | Security extension for public clients          |
