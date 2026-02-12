# Interface Segregation

## What Is Interface Segregation?

The Interface Segregation Principle (ISP) states: **no client should be forced to depend on methods it does not use**. Instead of one large interface, create several small, focused ones.

```csharp
// ❌ Fat interface — every implementer must implement everything
public interface IUserService
{
    Task<User> GetByIdAsync(int id);
    Task<List<User>> GetAllAsync();
    Task<User> CreateAsync(CreateUserRequest request);
    Task UpdateAsync(int id, UpdateUserRequest request);
    Task DeleteAsync(int id);
    Task<string> GeneratePasswordResetToken(int userId);
    Task ResetPassword(string token, string newPassword);
    Task SendWelcomeEmail(int userId);
    Task<UserStats> GetStatsAsync();
    Task ExportToCsv();
    Task ImportFromCsv(Stream csv);
}

// A controller that only reads users must depend on ALL of this ↑
```

```csharp
// ✅ Segregated interfaces — each client depends only on what it needs

public interface IUserReader
{
    Task<User?> GetByIdAsync(int id);
    Task<List<User>> GetAllAsync();
    Task<UserStats> GetStatsAsync();
}

public interface IUserWriter
{
    Task<User> CreateAsync(CreateUserRequest request);
    Task UpdateAsync(int id, UpdateUserRequest request);
    Task DeleteAsync(int id);
}

public interface IUserPasswordService
{
    Task<string> GenerateResetTokenAsync(int userId);
    Task ResetPasswordAsync(string token, string newPassword);
}

public interface IUserExportService
{
    Task ExportToCsvAsync(Stream output);
    Task ImportFromCsvAsync(Stream csv);
}
```

---

## Why Segregate?

| Problem with Fat Interfaces          | Solution with Segregation             |
|--------------------------------------|---------------------------------------|
| Hard to implement (too many methods) | Small, focused interfaces             |
| Hard to mock in tests                | Mock only what you need               |
| Changes affect all consumers         | Changes affect only relevant consumers|
| Unclear responsibilities             | Each interface has one purpose         |
| Classes depend on unused methods     | Classes depend only on what they use  |

---

## Implementation Pattern

One class can implement multiple interfaces:

```csharp
// One implementation covers multiple interfaces
public class UserService : IUserReader, IUserWriter
{
    private readonly AppDbContext _context;

    public UserService(AppDbContext context) => _context = context;

    // IUserReader
    public async Task<User?> GetByIdAsync(int id)
        => await _context.Users.FindAsync(id);

    public async Task<List<User>> GetAllAsync()
        => await _context.Users.ToListAsync();

    public async Task<UserStats> GetStatsAsync()
        => new UserStats(await _context.Users.CountAsync());

    // IUserWriter
    public async Task<User> CreateAsync(CreateUserRequest request)
    {
        var user = new User { Name = request.Name, Email = request.Email };
        _context.Users.Add(user);
        await _context.SaveChangesAsync();
        return user;
    }

    public async Task UpdateAsync(int id, UpdateUserRequest request)
    {
        var user = await _context.Users.FindAsync(id)
            ?? throw new NotFoundException("User not found");
        user.Name = request.Name;
        await _context.SaveChangesAsync();
    }

    public async Task DeleteAsync(int id)
    {
        var user = await _context.Users.FindAsync(id)
            ?? throw new NotFoundException("User not found");
        _context.Users.Remove(user);
        await _context.SaveChangesAsync();
    }
}

// Register: one implementation, multiple interfaces
builder.Services.AddScoped<UserService>();
builder.Services.AddScoped<IUserReader>(sp => sp.GetRequiredService<UserService>());
builder.Services.AddScoped<IUserWriter>(sp => sp.GetRequiredService<UserService>());
```

---

## Consumer Benefits

Each consumer only depends on what it actually uses:

```csharp
// Controller that only reads — depends only on IUserReader
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    private readonly IUserReader _reader;

    public UsersController(IUserReader reader) => _reader = reader;

    [HttpGet("{id}")]
    public async Task<IActionResult> GetById(int id)
    {
        var user = await _reader.GetByIdAsync(id);
        return user is not null ? Ok(user) : NotFound();
    }
}

// Admin controller — depends on IUserWriter
[Route("api/admin/users")]
public class AdminUsersController : ControllerBase
{
    private readonly IUserWriter _writer;

    public AdminUsersController(IUserWriter writer) => _writer = writer;

    [HttpDelete("{id}")]
    public async Task<IActionResult> Delete(int id)
    {
        await _writer.DeleteAsync(id);
        return NoContent();
    }
}

// Report service — depends only on IUserReader
public class ReportService
{
    private readonly IUserReader _userReader;  // Only needs read access

    public ReportService(IUserReader userReader) => _userReader = userReader;

    public async Task<DashboardReport> GenerateAsync()
    {
        var stats = await _userReader.GetStatsAsync();
        return new DashboardReport(stats);
    }
}
```

---

## Common Segregation Patterns

### Read/Write Separation (CQRS-like)

```csharp
public interface IProductReader
{
    Task<ProductDto?> GetByIdAsync(int id);
    Task<PagedResult<ProductDto>> GetAllAsync(ProductFilter filter);
    Task<List<ProductDto>> GetByCategoryAsync(int categoryId);
}

public interface IProductWriter
{
    Task<int> CreateAsync(CreateProductRequest request);
    Task UpdateAsync(int id, UpdateProductRequest request);
    Task DeleteAsync(int id);
}
```

### By Feature Area

```csharp
public interface IAuthService
{
    Task<TokenResponse> LoginAsync(LoginRequest request);
    Task<TokenResponse> RefreshTokenAsync(string refreshToken);
    Task LogoutAsync(string refreshToken);
}

public interface IPasswordService
{
    Task<string> GenerateResetTokenAsync(string email);
    Task ResetAsync(string token, string newPassword);
    Task ChangeAsync(int userId, string currentPassword, string newPassword);
}

public interface IUserProfileService
{
    Task<ProfileDto> GetProfileAsync(int userId);
    Task UpdateProfileAsync(int userId, UpdateProfileRequest request);
    Task UploadAvatarAsync(int userId, Stream imageStream);
}
```

---

## Summary

| Concept                     | Description                                      |
|----------------------------|--------------------------------------------------|
| Interface Segregation       | Many small interfaces > one big interface        |
| Fat interface               | Too many methods, consumers depend on unused ones|
| Focused interface           | 3-5 related methods with single purpose          |
| One class, many interfaces  | `class UserService : IUserReader, IUserWriter`   |
| Consumer benefit            | Depends only on what it actually needs           |
| Testing benefit             | Mock only the small interface needed             |
