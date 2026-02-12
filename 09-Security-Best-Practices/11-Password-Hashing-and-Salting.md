# Password Hashing & Salting

## Why Hash Passwords?

Never store passwords as plain text. If your database is breached, every user's password is exposed. Hashing converts a password into a **one-way, irreversible string** — you can verify a password against the hash, but you can't reverse it.

```
Plain Text Storage (NEVER DO THIS):
  Database: { email: "john@test.com", password: "MyP@ss123" }
  Breach → Attacker reads "MyP@ss123" directly

Hashed Storage:
  Database: { email: "john@test.com", passwordHash: "$2a$12$LJ3m..." }
  Breach → Attacker sees "$2a$12$LJ3m..." → Useless without cracking
```

---

## Hashing vs Encryption

| Feature        | Hashing                            | Encryption                        |
|---------------|------------------------------------|------------------------------------|
| Direction      | **One-way** (irreversible)        | Two-way (encrypt/decrypt)         |
| Purpose        | Verify data matches               | Protect data for later retrieval  |
| Key required   | No                                | Yes (encryption key)              |
| Use for        | Passwords                         | Sensitive data (SSN, credit card) |
| Can reverse    | No                                | Yes (with key)                    |

---

## What Is a Salt?

A salt is a **random string added to the password before hashing**. It prevents attackers from using precomputed tables (rainbow tables) to crack hashes.

```
Without Salt:
  "password123" → hash("password123") → "5f4dcc3b..."
  Every user with "password123" gets the SAME hash
  Attacker precomputes: "password123" → "5f4dcc3b..." ✓ Cracked!

With Salt:
  User 1: "password123" + "x8Kj2m" → hash("password123x8Kj2m") → "a7b3f1..."
  User 2: "password123" + "p9Qw4n" → hash("password123p9Qw4n") → "e2d8c5..."
  Same password → Different hashes (because different salts)
```

---

## Hashing Algorithms

| Algorithm     | Status       | Notes                                         |
|--------------|-------------|-----------------------------------------------|
| MD5           | **Broken**  | Never use for passwords                       |
| SHA-1         | **Broken**  | Never use for passwords                       |
| SHA-256       | **Weak**    | Too fast — vulnerable to brute force          |
| PBKDF2        | **OK**      | Built into ASP.NET Core Identity              |
| BCrypt        | **Good**    | Widely used, adaptive work factor             |
| Argon2        | **Best**    | Winner of Password Hashing Competition (2015) |

> Fast algorithms (MD5, SHA) are bad for passwords because attackers can try billions of guesses per second. BCrypt/Argon2 are intentionally **slow** (configurable work factor).

---

## BCrypt (Recommended)

### Install

```bash
dotnet add package BCrypt.Net-Next
```

### Usage

```csharp
// Hash a password (salt is generated automatically)
string hash = BCrypt.Net.BCrypt.HashPassword("MyP@ss123", workFactor: 12);
// Result: "$2a$12$LJ3m5kG7hNdF8xR2qW...."
//          ↑    ↑  ↑
//          algo work  salt + hash (combined)

// Verify a password against the hash
bool isValid = BCrypt.Net.BCrypt.Verify("MyP@ss123", hash);  // true
bool isWrong = BCrypt.Net.BCrypt.Verify("wrong", hash);       // false
```

### Work Factor

The work factor controls how slow the hashing is. Higher = more secure but slower:

```csharp
// Work factor 10: ~100ms per hash
// Work factor 12: ~300ms per hash (recommended)
// Work factor 14: ~1 second per hash
// Work factor 16: ~4 seconds per hash

string hash = BCrypt.Net.BCrypt.HashPassword(password, workFactor: 12);
```

> Increase the work factor as hardware gets faster. 12 is the sweet spot in 2024.

### Password Service

```csharp
public interface IPasswordService
{
    string Hash(string password);
    bool Verify(string password, string hash);
}

public class BcryptPasswordService : IPasswordService
{
    private const int WorkFactor = 12;

    public string Hash(string password)
        => BCrypt.Net.BCrypt.HashPassword(password, WorkFactor);

    public bool Verify(string password, string hash)
        => BCrypt.Net.BCrypt.Verify(password, hash);
}

// Register
builder.Services.AddSingleton<IPasswordService, BcryptPasswordService>();
```

---

## ASP.NET Core Identity PasswordHasher (Built-In)

If you're using Identity or want no external dependencies:

```csharp
using Microsoft.AspNetCore.Identity;

public class IdentityPasswordService : IPasswordService
{
    private readonly PasswordHasher<object> _hasher = new();

    public string Hash(string password)
        => _hasher.HashPassword(null!, password);

    public bool Verify(string password, string hash)
    {
        var result = _hasher.VerifyHashedPassword(null!, hash, password);
        return result != PasswordVerificationResult.Failed;
    }
}
```

The built-in hasher uses **PBKDF2** with:
- HMAC-SHA256 (or SHA512 in newer versions)
- 128-bit salt
- 100,000+ iterations (configurable)

### Configure Iterations

```csharp
builder.Services.Configure<PasswordHasherOptions>(options =>
{
    options.IterationCount = 210_000;  // OWASP 2023 recommendation
});
```

---

## Argon2 (Most Secure)

```bash
dotnet add package Konscious.Security.Cryptography.Argon2
```

```csharp
public class Argon2PasswordService : IPasswordService
{
    public string Hash(string password)
    {
        var salt = RandomNumberGenerator.GetBytes(16);

        using var argon2 = new Argon2id(Encoding.UTF8.GetBytes(password))
        {
            Salt = salt,
            DegreeOfParallelism = 4,  // Threads
            MemorySize = 65536,        // 64 MB
            Iterations = 3
        };

        var hash = argon2.GetBytes(32);

        // Store salt + hash together
        var combined = new byte[salt.Length + hash.Length];
        Buffer.BlockCopy(salt, 0, combined, 0, salt.Length);
        Buffer.BlockCopy(hash, 0, combined, salt.Length, hash.Length);

        return Convert.ToBase64String(combined);
    }

    public bool Verify(string password, string storedHash)
    {
        var combined = Convert.FromBase64String(storedHash);
        var salt = combined[..16];
        var hash = combined[16..];

        using var argon2 = new Argon2id(Encoding.UTF8.GetBytes(password))
        {
            Salt = salt,
            DegreeOfParallelism = 4,
            MemorySize = 65536,
            Iterations = 3
        };

        var computedHash = argon2.GetBytes(32);
        return CryptographicOperations.FixedTimeEquals(hash, computedHash);
    }
}
```

---

## Timing-Safe Comparison

Always use constant-time comparison to prevent **timing attacks**:

```csharp
// BAD — timing attack possible (short-circuits on first mismatch)
bool isEqual = hash1 == hash2;

// GOOD — constant-time comparison
bool isEqual = CryptographicOperations.FixedTimeEquals(
    Convert.FromBase64String(hash1),
    Convert.FromBase64String(hash2));
```

> BCrypt.Verify and PasswordHasher.VerifyHashedPassword already use timing-safe comparison internally.

---

## Common Mistakes

```
✗ Storing passwords in plain text
✗ Using MD5 or SHA for password hashing
✗ Using the same salt for all users
✗ Using encryption instead of hashing for passwords
✗ Low iteration count / work factor
✗ Not using timing-safe comparison

✓ Use BCrypt (workFactor: 12+) or Argon2
✓ Salt is auto-generated per password (BCrypt does this)
✓ Increase work factor as hardware improves
✓ Use constant-time comparison
✓ Validate password strength before hashing
```

---

## Summary

| Concept                    | Description                                      |
|---------------------------|--------------------------------------------------|
| Hashing                    | One-way transformation of password              |
| Salting                    | Random data added before hashing                |
| BCrypt                     | Recommended — adaptive work factor, auto-salts  |
| Argon2                     | Most secure — memory-hard, parallelism-resistant|
| PBKDF2                     | Built-in to ASP.NET Core Identity               |
| Work factor                | Controls how slow hashing is (higher = safer)   |
| Rainbow table              | Precomputed hash lookup — defeated by salting   |
| Timing attack              | Use `FixedTimeEquals` to prevent                |
| PasswordHasher<T>          | Built-in hasher using PBKDF2                    |
