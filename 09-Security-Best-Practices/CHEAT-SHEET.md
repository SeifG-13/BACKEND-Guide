# Security Best Practices — Quick Revision Cheat Sheet

## CORS
```csharp
builder.Services.AddCors(o => o.AddPolicy("frontend", p =>
    p.WithOrigins("https://myapp.com").AllowAnyHeader().AllowAnyMethod()));
app.UseCors("frontend");
// Never use AllowAnyOrigin() with AllowCredentials()
```

## Rate Limiting (.NET 7+)
```csharp
builder.Services.AddRateLimiter(o => {
    o.AddFixedWindowLimiter("fixed", opt => { opt.PermitLimit = 100; opt.Window = TimeSpan.FromMinutes(1); });
    o.AddSlidingWindowLimiter("sliding", opt => { opt.PermitLimit = 100; opt.Window = TimeSpan.FromMinutes(1); opt.SegmentsPerWindow = 4; });
    o.AddTokenBucketLimiter("token", opt => { opt.TokenLimit = 100; opt.ReplenishmentPeriod = TimeSpan.FromSeconds(10); opt.TokensPerPeriod = 10; });
});
[EnableRateLimiting("fixed")]
```

## Password Hashing
```csharp
// BCrypt (recommended)
var hash = BCrypt.Net.BCrypt.HashPassword(password, workFactor: 12);
var valid = BCrypt.Net.BCrypt.Verify(password, hash);

// ASP.NET Identity PasswordHasher (PBKDF2)
var hash = new PasswordHasher<User>().HashPassword(user, password);
var result = hasher.VerifyHashedPassword(user, hash, password);
// NEVER: MD5, SHA256 without salt, plain text
```

## Input Validation
```csharp
// FluentValidation
RuleFor(x => x.Email).NotEmpty().EmailAddress();
RuleFor(x => x.Name).NotEmpty().MaximumLength(100).Matches(@"^[a-zA-Z\s]+$");

// Always validate: length, format, range, type
// Sanitize: HTML encode output, parameterize SQL
```

## SQL Injection Prevention
```csharp
// ✅ SAFE: Parameterized (EF Core does this automatically)
var users = await _db.Users.Where(u => u.Email == email).ToListAsync();
await _db.Database.ExecuteSqlRawAsync("SELECT * FROM Users WHERE Id = {0}", id);

// ❌ DANGEROUS: String concatenation
var sql = $"SELECT * FROM Users WHERE Email = '{email}'";  // NEVER DO THIS
```

## XSS Prevention
```csharp
// Razor auto-encodes by default: @Model.Name → HTML encoded
// Manual: var safe = HtmlEncoder.Default.Encode(input);
// CSP Header: Content-Security-Policy: default-src 'self'
// NEVER: @Html.Raw(userInput)
```

## CSRF Protection
```csharp
// Razor: @Html.AntiForgeryToken() → [ValidateAntiForgeryToken]
// APIs: Use JWT (stateless, no CSRF risk) or SameSite cookies
builder.Services.AddAntiforgery(o => o.HeaderName = "X-CSRF-TOKEN");
```

## HTTPS & Security Headers
```csharp
app.UseHttpsRedirection();
app.UseHsts();
// Headers (via middleware or Nginx):
// Strict-Transport-Security: max-age=31536000; includeSubDomains
// X-Content-Type-Options: nosniff
// X-Frame-Options: DENY
// Content-Security-Policy: default-src 'self'
```

## Secrets Management
```bash
# Development: User Secrets
dotnet user-secrets set "Jwt:Key" "my-secret-key"

# Production: Environment variables or Azure Key Vault
builder.Configuration.AddAzureKeyVault(new Uri("https://myvault.vault.azure.net/"),
    new DefaultAzureCredential());
# NEVER commit secrets to source control
```

## Data Protection
```csharp
var protector = _dataProtectionProvider.CreateProtector("purpose");
var encrypted = protector.Protect("sensitive-data");
var decrypted = protector.Unprotect(encrypted);
```

## Secure Endpoints
```csharp
[Authorize]                                       // Authenticated users
[Authorize(Roles = "Admin")]                      // Admin only
[Authorize(Policy = "CanEdit")]                   // Policy-based
[AllowAnonymous]                                  // Public override

// Fallback: require auth everywhere
builder.Services.AddAuthorization(o =>
    o.FallbackPolicy = new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser().Build());
```

## User Context Service
```csharp
public class UserContext(IHttpContextAccessor accessor) : IUserContext {
    public int UserId => int.Parse(accessor.HttpContext!.User.FindFirstValue(ClaimTypes.NameIdentifier)!);
    public string Role => accessor.HttpContext!.User.FindFirstValue(ClaimTypes.Role)!;
    public bool IsAdmin => Role == "Admin";
}
```
