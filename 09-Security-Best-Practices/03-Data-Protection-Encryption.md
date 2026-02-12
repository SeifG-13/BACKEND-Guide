# Data Protection and Encryption

## ASP.NET Core Data Protection API

The Data Protection API provides a simple way to **encrypt and decrypt data** in ASP.NET Core. It handles key management, rotation, and secure storage automatically.

```
Common uses:
  ✓ Encrypting cookies (authentication, anti-forgery)
  ✓ Protecting sensitive data in URLs (email confirm tokens)
  ✓ Encrypting data at rest
  ✓ Generating time-limited tokens
```

---

## Basic Usage

### Protect and Unprotect Data

```csharp
using Microsoft.AspNetCore.DataProtection;

public class SecureDataService
{
    private readonly IDataProtector _protector;

    public SecureDataService(IDataProtectionProvider provider)
    {
        // Create a protector with a purpose string (acts as an isolation key)
        _protector = provider.CreateProtector("SecureDataService.v1");
    }

    public string Encrypt(string plainText)
    {
        return _protector.Protect(plainText);
        // "Hello" → "CfDJ8N3pM2...long_encrypted_string..."
    }

    public string Decrypt(string encryptedText)
    {
        return _protector.Unprotect(encryptedText);
        // "CfDJ8N3pM2..." → "Hello"
    }
}
```

### Time-Limited Protection

```csharp
public class TokenService
{
    private readonly ITimeLimitedDataProtector _protector;

    public TokenService(IDataProtectionProvider provider)
    {
        _protector = provider
            .CreateProtector("TokenService.EmailConfirmation")
            .ToTimeLimitedDataProtector();
    }

    public string GenerateToken(string userId)
    {
        // Token expires in 24 hours
        return _protector.Protect(userId, lifetime: TimeSpan.FromHours(24));
    }

    public string? ValidateToken(string token)
    {
        try
        {
            return _protector.Unprotect(token);  // Returns userId
        }
        catch (CryptographicException)
        {
            return null;  // Token expired or tampered
        }
    }
}
```

---

## Configuring Data Protection

```csharp
// Program.cs
builder.Services.AddDataProtection()
    .SetApplicationName("MyApp")                    // Shared between app instances
    .PersistKeysToFileSystem(                       // Where to store keys
        new DirectoryInfo(@"/var/keys"))
    .SetDefaultKeyLifetime(TimeSpan.FromDays(90))   // Key rotation period
    .ProtectKeysWithDpapi();                        // Encrypt keys at rest (Windows)
```

### For Distributed/Cloud Apps

```csharp
// Store keys in Azure Blob + protect with Azure Key Vault
builder.Services.AddDataProtection()
    .PersistKeysToAzureBlobStorage(new Uri("https://mystore.blob.core.windows.net/keys/keys.xml"))
    .ProtectKeysWithAzureKeyVault(new Uri("https://myvault.vault.azure.net/keys/dataprotection"),
        new DefaultAzureCredential());

// Store keys in Redis (for load-balanced scenarios)
builder.Services.AddDataProtection()
    .PersistKeysToStackExchangeRedis(
        ConnectionMultiplexer.Connect("localhost"), "DataProtection-Keys");
```

---

## Hashing Passwords

Never store passwords in plain text. Use **one-way hashing** with salt:

### Using ASP.NET Core Identity (Recommended)

```csharp
// Identity handles hashing automatically
var result = await _userManager.CreateAsync(user, "PlainTextPassword");
// Stored as: AQAAAAIAAYag... (PBKDF2 hash)

// Verify
var isValid = await _userManager.CheckPasswordAsync(user, "PlainTextPassword");
```

### Manual Hashing with BCrypt

```bash
dotnet add package BCrypt.Net-Next
```

```csharp
public class PasswordHasher
{
    public string Hash(string password)
    {
        return BCrypt.Net.BCrypt.HashPassword(password, workFactor: 12);
        // "$2a$12$LJ3m4ys..." (includes salt + hash)
    }

    public bool Verify(string password, string hash)
    {
        return BCrypt.Net.BCrypt.Verify(password, hash);
    }
}
```

---

## Encrypting Sensitive Data in Database

```csharp
// Value converter for automatic encryption/decryption
public class EncryptedConverter : ValueConverter<string, string>
{
    public EncryptedConverter(IDataProtector protector)
        : base(
            v => protector.Protect(v),        // Encrypt on save
            v => protector.Unprotect(v))      // Decrypt on read
    { }
}

// Apply in DbContext
protected override void OnModelCreating(ModelBuilder builder)
{
    var protector = _provider.CreateProtector("Database.Encryption");

    builder.Entity<User>(entity =>
    {
        entity.Property(u => u.SocialSecurityNumber)
              .HasConversion(new EncryptedConverter(protector));

        entity.Property(u => u.CreditCardLast4)
              .HasConversion(new EncryptedConverter(protector));
    });
}
```

---

## Symmetric Encryption (AES)

For custom encryption needs:

```csharp
public class AesEncryptionService
{
    private readonly byte[] _key;

    public AesEncryptionService(IConfiguration config)
    {
        _key = Convert.FromBase64String(config["Encryption:Key"]!);
    }

    public string Encrypt(string plainText)
    {
        using var aes = Aes.Create();
        aes.Key = _key;
        aes.GenerateIV();

        using var encryptor = aes.CreateEncryptor();
        var plainBytes = Encoding.UTF8.GetBytes(plainText);
        var cipherBytes = encryptor.TransformFinalBlock(plainBytes, 0, plainBytes.Length);

        // Prepend IV to cipher text
        var result = new byte[aes.IV.Length + cipherBytes.Length];
        aes.IV.CopyTo(result, 0);
        cipherBytes.CopyTo(result, aes.IV.Length);

        return Convert.ToBase64String(result);
    }

    public string Decrypt(string cipherText)
    {
        var fullCipher = Convert.FromBase64String(cipherText);

        using var aes = Aes.Create();
        aes.Key = _key;

        // Extract IV from beginning
        var iv = new byte[aes.BlockSize / 8];
        var cipher = new byte[fullCipher.Length - iv.Length];
        Buffer.BlockCopy(fullCipher, 0, iv, 0, iv.Length);
        Buffer.BlockCopy(fullCipher, iv.Length, cipher, 0, cipher.Length);

        aes.IV = iv;

        using var decryptor = aes.CreateDecryptor();
        var plainBytes = decryptor.TransformFinalBlock(cipher, 0, cipher.Length);
        return Encoding.UTF8.GetString(plainBytes);
    }
}
```

---

## Hashing (Non-Reversible)

For data you never need to decrypt (passwords, API keys, tokens):

```csharp
public static class HashHelper
{
    // SHA-256 hash (for non-password data)
    public static string ComputeSha256(string input)
    {
        var bytes = SHA256.HashData(Encoding.UTF8.GetBytes(input));
        return Convert.ToHexString(bytes).ToLower();
    }

    // HMAC-SHA256 (keyed hash for signatures)
    public static string ComputeHmacSha256(string input, string key)
    {
        var keyBytes = Encoding.UTF8.GetBytes(key);
        var inputBytes = Encoding.UTF8.GetBytes(input);
        var hash = HMACSHA256.HashData(keyBytes, inputBytes);
        return Convert.ToHexString(hash).ToLower();
    }
}
```

---

## Secrets Management

Never store secrets in code or appsettings.json:

```csharp
// Development: User Secrets
// dotnet user-secrets init
// dotnet user-secrets set "Jwt:Key" "super-secret-key"

// Production: Environment variables
// JWT__Key=super-secret-key

// Azure: Key Vault
builder.Configuration.AddAzureKeyVault(
    new Uri("https://myvault.vault.azure.net/"),
    new DefaultAzureCredential());
```

---

## Summary

| Concept                   | Description                                     |
|--------------------------|-------------------------------------------------|
| Data Protection API       | Built-in encrypt/decrypt with key management   |
| `IDataProtector`          | Protect/Unprotect strings                      |
| Time-limited protection   | Tokens that expire automatically               |
| Purpose strings           | Isolate encryption between components          |
| BCrypt                    | Password hashing (one-way, salted)             |
| AES                       | Symmetric encryption (two-way)                 |
| SHA-256                   | Hash function (one-way, no salt)               |
| HMAC                      | Keyed hash for message authentication          |
| Key rotation              | Automatic key management and rotation          |
| Never store secrets       | Use User Secrets, env vars, or Key Vault       |
