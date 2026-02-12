# JWT (JSON Web Tokens) Authentication

## What Is JWT?

A JWT is a **self-contained, stateless token** that carries user identity and claims. The server generates it on login; the client sends it with every request in the `Authorization` header.

```
JWT Structure (3 parts separated by dots):
  eyJhbGciOi...   .   eyJzdWIiOi...   .   SflKxwRJSM...
  ──────────       ──────────────       ──────────────
    Header             Payload             Signature
```

| Part       | Contains                                    | Encoded    |
|-----------|---------------------------------------------|------------|
| Header     | Algorithm (HS256) and token type (JWT)      | Base64     |
| Payload    | Claims (user ID, email, roles, expiry)      | Base64     |
| Signature  | HMAC-SHA256(header + payload, secret key)   | Encrypted  |

---

## JWT Flow

```
1. Client sends login credentials
   POST /api/auth/login { email, password }

2. Server validates credentials, generates JWT
   → Token: eyJhbGciOi...

3. Client stores token and sends it with every request
   Authorization: Bearer eyJhbGciOi...

4. Server validates the token signature and extracts claims
   → User is authenticated
```

---

## Setup

### Configuration

```json
// appsettings.json
{
  "Jwt": {
    "Key": "YourSuperSecretKeyThatIsAtLeast32CharactersLong!@#$",
    "Issuer": "YourApp",
    "Audience": "YourAppUsers",
    "AccessTokenExpirationMinutes": 30,
    "RefreshTokenExpirationDays": 7
  }
}
```

```csharp
// Bind to a strongly-typed options class
public class JwtSettings
{
    public const string SectionName = "Jwt";

    public string Key { get; init; } = string.Empty;
    public string Issuer { get; init; } = string.Empty;
    public string Audience { get; init; } = string.Empty;
    public int AccessTokenExpirationMinutes { get; init; } = 30;
    public int RefreshTokenExpirationDays { get; init; } = 7;
}
```

### Register JWT Authentication

```csharp
// Program.cs
var jwtSettings = builder.Configuration.GetSection(JwtSettings.SectionName)
    .Get<JwtSettings>()!;

builder.Services.Configure<JwtSettings>(
    builder.Configuration.GetSection(JwtSettings.SectionName));

builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters
    {
        // Validate the issuer (who created the token)
        ValidateIssuer = true,
        ValidIssuer = jwtSettings.Issuer,

        // Validate the audience (who the token is for)
        ValidateAudience = true,
        ValidAudience = jwtSettings.Audience,

        // Validate the signing key
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(jwtSettings.Key)),

        // Validate token hasn't expired
        ValidateLifetime = true,
        ClockSkew = TimeSpan.Zero    // No tolerance for expiration
    };

    // Optional: handle events
    options.Events = new JwtBearerEvents
    {
        OnAuthenticationFailed = context =>
        {
            if (context.Exception is SecurityTokenExpiredException)
                context.Response.Headers.Append("Token-Expired", "true");
            return Task.CompletedTask;
        },
        OnTokenValidated = context =>
        {
            // Additional validation after token is validated
            return Task.CompletedTask;
        }
    };
});

// Middleware
app.UseAuthentication();
app.UseAuthorization();
```

---

## Token Service — Generate JWTs

```csharp
public interface ITokenService
{
    string GenerateAccessToken(ApplicationUser user, IList<string> roles);
    string GenerateRefreshToken();
}

public class TokenService : ITokenService
{
    private readonly JwtSettings _jwtSettings;

    public TokenService(IOptions<JwtSettings> jwtSettings)
        => _jwtSettings = jwtSettings.Value;

    public string GenerateAccessToken(ApplicationUser user, IList<string> roles)
    {
        var claims = new List<Claim>
        {
            new(ClaimTypes.NameIdentifier, user.Id),
            new(ClaimTypes.Email, user.Email!),
            new(ClaimTypes.Name, $"{user.FirstName} {user.LastName}"),
            new(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()),  // Unique token ID
        };

        // Add role claims
        foreach (var role in roles)
            claims.Add(new Claim(ClaimTypes.Role, role));

        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(_jwtSettings.Key));

        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _jwtSettings.Issuer,
            audience: _jwtSettings.Audience,
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(_jwtSettings.AccessTokenExpirationMinutes),
            signingCredentials: credentials);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }

    public string GenerateRefreshToken()
    {
        var randomBytes = new byte[64];
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(randomBytes);
        return Convert.ToBase64String(randomBytes);
    }
}

// Register
builder.Services.AddScoped<ITokenService, TokenService>();
```

---

## Auth Controller — Login and Get Token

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

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginRequest request)
    {
        // Find user
        var user = await _userManager.FindByEmailAsync(request.Email);
        if (user is null || !user.IsActive)
            return Unauthorized(new { Message = "Invalid credentials" });

        // Verify password
        if (!await _userManager.CheckPasswordAsync(user, request.Password))
            return Unauthorized(new { Message = "Invalid credentials" });

        // Generate tokens
        var roles = await _userManager.GetRolesAsync(user);
        var accessToken = _tokenService.GenerateAccessToken(user, roles);
        var refreshToken = _tokenService.GenerateRefreshToken();

        // TODO: Store refresh token in database

        return Ok(new AuthResponse(
            AccessToken: accessToken,
            RefreshToken: refreshToken,
            ExpiresAt: DateTime.UtcNow.AddMinutes(30),
            User: new UserDto(user.Id, $"{user.FirstName} {user.LastName}",
                              user.Email!, roles.ToList())));
    }

    [Authorize]
    [HttpGet("me")]
    public async Task<IActionResult> GetCurrentUser()
    {
        var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var user = await _userManager.FindByIdAsync(userId!);
        var roles = await _userManager.GetRolesAsync(user!);

        return Ok(new UserDto(user!.Id, $"{user.FirstName} {user.LastName}",
                              user.Email!, roles.ToList()));
    }
}
```

---

## Using JWT in Swagger

```csharp
builder.Services.AddSwaggerGen(options =>
{
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Name = "Authorization",
        Type = SecuritySchemeType.Http,
        Scheme = "Bearer",
        BearerFormat = "JWT",
        In = ParameterLocation.Header,
        Description = "Enter your JWT token"
    });

    options.AddSecurityRequirement(new OpenApiSecurityRequirement
    {
        {
            new OpenApiSecurityScheme
            {
                Reference = new OpenApiReference
                {
                    Type = ReferenceType.SecurityScheme,
                    Id = "Bearer"
                }
            },
            Array.Empty<string>()
        }
    });
});
```

---

## JWT Claims Explained

```csharp
// Standard (registered) claims
new Claim(JwtRegisteredClaimNames.Sub, user.Id),          // Subject (user ID)
new Claim(JwtRegisteredClaimNames.Email, user.Email),     // Email
new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid()...) // Token ID (unique)
new Claim(JwtRegisteredClaimNames.Iat, ...)               // Issued at

// ASP.NET Core claims
new Claim(ClaimTypes.NameIdentifier, user.Id),    // Maps to User.FindFirst(...)
new Claim(ClaimTypes.Email, user.Email),
new Claim(ClaimTypes.Role, "Admin"),               // Maps to User.IsInRole("Admin")

// Custom claims
new Claim("Department", "Engineering"),
new Claim("Permission", "CanDeleteProducts"),
```

---

## Decoding a JWT (For Debugging)

A JWT payload looks like this when decoded:

```json
{
  "sub": "user-123",
  "email": "john@example.com",
  "name": "John Doe",
  "role": ["Admin", "User"],
  "jti": "a1b2c3d4-e5f6-7890",
  "exp": 1700000000,
  "iss": "YourApp",
  "aud": "YourAppUsers"
}
```

> Use [jwt.io](https://jwt.io) to decode and inspect tokens during development.

---

## Summary

| Concept                    | Description                                    |
|---------------------------|------------------------------------------------|
| JWT                        | Self-contained token with claims              |
| Header                     | Algorithm + token type                        |
| Payload                    | Claims (user data, roles, expiry)             |
| Signature                  | Proves token wasn't tampered with             |
| `Authorization: Bearer`    | How client sends the token                    |
| `ClaimTypes.NameIdentifier`| Standard claim for user ID                    |
| `ClaimTypes.Role`          | Standard claim for roles                      |
| `JwtSecurityTokenHandler`  | Creates and validates JWT tokens              |
| Access token               | Short-lived (15-30 min)                       |
| Refresh token              | Long-lived (7-30 days), stored in DB          |
