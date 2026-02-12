# Refresh Tokens

## Why Refresh Tokens?

Access tokens are **short-lived** (15-30 min) for security. Without refresh tokens, users would have to log in every time the access token expires. Refresh tokens allow **silent re-authentication**.

```
Without Refresh Tokens:
  Token expires → User logs in again → Bad UX

With Refresh Tokens:
  Access token expires → Client sends refresh token → New access token → Seamless
```

---

## Access Token vs Refresh Token

| Aspect              | Access Token                | Refresh Token                   |
|--------------------|-----------------------------|---------------------------------|
| Purpose             | Authorize API requests     | Get new access tokens           |
| Lifetime            | Short (15-30 minutes)      | Long (7-30 days)                |
| Storage (client)    | Memory / httpOnly cookie   | httpOnly cookie / secure store  |
| Storage (server)    | Not stored (stateless)     | Stored in database              |
| Contains            | User claims, roles         | Random string (opaque)          |
| Sent with           | Every API request          | Only to /refresh endpoint       |
| Revocable            | No (until it expires)     | Yes (delete from DB)            |

---

## Refresh Token Flow

```
1. Login → Server returns access token + refresh token
2. Client uses access token for API calls
3. Access token expires (401 response)
4. Client sends refresh token to /refresh endpoint
5. Server validates refresh token, issues NEW access + refresh tokens
6. Client continues with new tokens

Timeline:
  ──[Access Token 1: 30min]──X  ──[Access Token 2: 30min]──X  ...
  ──[Refresh Token 1: 7 days]──────────────────────────────X
```

---

## Implementation

### Refresh Token Entity

```csharp
public class RefreshToken
{
    public int Id { get; set; }
    public string Token { get; set; } = string.Empty;
    public string UserId { get; set; } = string.Empty;
    public DateTime ExpiresAt { get; set; }
    public DateTime CreatedAt { get; set; } = DateTime.UtcNow;
    public string CreatedByIp { get; set; } = string.Empty;
    public DateTime? RevokedAt { get; set; }
    public string? RevokedByIp { get; set; }
    public string? ReplacedByToken { get; set; }   // Token rotation tracking

    public bool IsExpired => DateTime.UtcNow >= ExpiresAt;
    public bool IsRevoked => RevokedAt is not null;
    public bool IsActive => !IsExpired && !IsRevoked;

    // Navigation
    public ApplicationUser User { get; set; } = null!;
}
```

```csharp
// DbContext
public DbSet<RefreshToken> RefreshTokens => Set<RefreshToken>();

// Configuration
protected override void OnModelCreating(ModelBuilder builder)
{
    base.OnModelCreating(builder);

    builder.Entity<RefreshToken>(entity =>
    {
        entity.HasIndex(rt => rt.Token).IsUnique();
        entity.HasOne(rt => rt.User)
              .WithMany(u => u.RefreshTokens)
              .HasForeignKey(rt => rt.UserId)
              .OnDelete(DeleteBehavior.Cascade);
    });
}
```

### Token Service with Refresh Tokens

```csharp
public interface ITokenService
{
    string GenerateAccessToken(ApplicationUser user, IList<string> roles);
    RefreshToken GenerateRefreshToken(string ipAddress);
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
            new(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()),
        };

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

    public RefreshToken GenerateRefreshToken(string ipAddress)
    {
        var randomBytes = new byte[64];
        using var rng = RandomNumberGenerator.Create();
        rng.GetBytes(randomBytes);

        return new RefreshToken
        {
            Token = Convert.ToBase64String(randomBytes),
            ExpiresAt = DateTime.UtcNow.AddDays(_jwtSettings.RefreshTokenExpirationDays),
            CreatedByIp = ipAddress
        };
    }
}
```

### Auth Service — Login, Refresh, Revoke

```csharp
public class AuthService : IAuthService
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly AppDbContext _context;
    private readonly ITokenService _tokenService;

    public AuthService(
        UserManager<ApplicationUser> userManager,
        AppDbContext context,
        ITokenService tokenService)
    {
        _userManager = userManager;
        _context = context;
        _tokenService = tokenService;
    }

    public async Task<AuthResponse> LoginAsync(LoginRequest request, string ipAddress)
    {
        var user = await _userManager.FindByEmailAsync(request.Email);
        if (user is null || !await _userManager.CheckPasswordAsync(user, request.Password))
            throw new UnauthorizedException("Invalid credentials");

        var roles = await _userManager.GetRolesAsync(user);
        var accessToken = _tokenService.GenerateAccessToken(user, roles);
        var refreshToken = _tokenService.GenerateRefreshToken(ipAddress);

        // Save refresh token to database
        refreshToken.UserId = user.Id;
        _context.RefreshTokens.Add(refreshToken);
        await _context.SaveChangesAsync();

        return new AuthResponse(
            AccessToken: accessToken,
            RefreshToken: refreshToken.Token,
            ExpiresAt: DateTime.UtcNow.AddMinutes(30),
            User: new UserDto(user.Id, $"{user.FirstName} {user.LastName}",
                              user.Email!, roles.ToList()));
    }

    public async Task<AuthResponse> RefreshTokenAsync(string token, string ipAddress)
    {
        // Find the refresh token in the database
        var refreshToken = await _context.RefreshTokens
            .Include(rt => rt.User)
            .FirstOrDefaultAsync(rt => rt.Token == token);

        if (refreshToken is null)
            throw new UnauthorizedException("Invalid refresh token");

        if (!refreshToken.IsActive)
            throw new UnauthorizedException("Token is expired or revoked");

        // Rotate: revoke old token, generate new one
        refreshToken.RevokedAt = DateTime.UtcNow;
        refreshToken.RevokedByIp = ipAddress;

        var newRefreshToken = _tokenService.GenerateRefreshToken(ipAddress);
        newRefreshToken.UserId = refreshToken.UserId;
        refreshToken.ReplacedByToken = newRefreshToken.Token;

        _context.RefreshTokens.Add(newRefreshToken);

        // Generate new access token
        var user = refreshToken.User;
        var roles = await _userManager.GetRolesAsync(user);
        var accessToken = _tokenService.GenerateAccessToken(user, roles);

        await _context.SaveChangesAsync();

        return new AuthResponse(
            AccessToken: accessToken,
            RefreshToken: newRefreshToken.Token,
            ExpiresAt: DateTime.UtcNow.AddMinutes(30),
            User: new UserDto(user.Id, $"{user.FirstName} {user.LastName}",
                              user.Email!, roles.ToList()));
    }

    public async Task RevokeTokenAsync(string token, string ipAddress)
    {
        var refreshToken = await _context.RefreshTokens
            .FirstOrDefaultAsync(rt => rt.Token == token);

        if (refreshToken is null || !refreshToken.IsActive)
            throw new UnauthorizedException("Invalid token");

        refreshToken.RevokedAt = DateTime.UtcNow;
        refreshToken.RevokedByIp = ipAddress;
        await _context.SaveChangesAsync();
    }

    // Revoke all tokens for a user (e.g., password change, security breach)
    public async Task RevokeAllUserTokensAsync(string userId, string ipAddress)
    {
        var activeTokens = await _context.RefreshTokens
            .Where(rt => rt.UserId == userId && rt.RevokedAt == null && rt.ExpiresAt > DateTime.UtcNow)
            .ToListAsync();

        foreach (var token in activeTokens)
        {
            token.RevokedAt = DateTime.UtcNow;
            token.RevokedByIp = ipAddress;
        }

        await _context.SaveChangesAsync();
    }
}
```

### Auth Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly IAuthService _authService;

    public AuthController(IAuthService authService)
        => _authService = authService;

    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginRequest request)
    {
        var response = await _authService.LoginAsync(request, GetIpAddress());
        return Ok(response);
    }

    [HttpPost("refresh")]
    public async Task<IActionResult> RefreshToken(RefreshTokenRequest request)
    {
        var response = await _authService.RefreshTokenAsync(
            request.RefreshToken, GetIpAddress());
        return Ok(response);
    }

    [Authorize]
    [HttpPost("revoke")]
    public async Task<IActionResult> RevokeToken(RevokeTokenRequest request)
    {
        await _authService.RevokeTokenAsync(request.RefreshToken, GetIpAddress());
        return Ok(new { Message = "Token revoked" });
    }

    [Authorize]
    [HttpPost("logout")]
    public async Task<IActionResult> Logout(RevokeTokenRequest request)
    {
        await _authService.RevokeTokenAsync(request.RefreshToken, GetIpAddress());
        return Ok(new { Message = "Logged out successfully" });
    }

    private string GetIpAddress()
    {
        return HttpContext.Connection.RemoteIpAddress?.MapToIPv4().ToString()
            ?? "unknown";
    }
}
```

---

## Token Rotation (Security Best Practice)

Every time a refresh token is used, it's **revoked** and a **new one** is issued:

```
Login     → Refresh Token A
Refresh A → Revoke A, Issue Refresh Token B
Refresh B → Revoke B, Issue Refresh Token C
...

If stolen token A is used after rotation:
  → A is already revoked → Reject → Flag potential security breach
```

---

## Cleanup Expired Tokens

```csharp
// Background service to clean up expired tokens
public class RefreshTokenCleanupService : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;

    public RefreshTokenCleanupService(IServiceScopeFactory scopeFactory)
        => _scopeFactory = scopeFactory;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            using var scope = _scopeFactory.CreateScope();
            var context = scope.ServiceProvider.GetRequiredService<AppDbContext>();

            var cutoff = DateTime.UtcNow.AddDays(-30);
            await context.RefreshTokens
                .Where(rt => rt.ExpiresAt < cutoff || rt.RevokedAt < cutoff)
                .ExecuteDeleteAsync(stoppingToken);

            await Task.Delay(TimeSpan.FromHours(24), stoppingToken);
        }
    }
}

// Register
builder.Services.AddHostedService<RefreshTokenCleanupService>();
```

---

## Summary

| Concept               | Description                                       |
|----------------------|---------------------------------------------------|
| Refresh token         | Long-lived opaque token stored in database        |
| Token rotation        | Issue new refresh token on each use, revoke old   |
| Revocation            | Mark token as revoked in database                 |
| Logout                | Revoke the user's refresh token                   |
| Cleanup               | Background service to delete old tokens           |
| Security              | Store in httpOnly cookie, rotate on use           |
| Flow                  | Login → Use access → Expires → Refresh → Repeat  |
