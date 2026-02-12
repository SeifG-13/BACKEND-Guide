# Secrets Management

## The Problem

```csharp
// ❌ NEVER DO THIS — secrets in source code
var connectionString = "Server=db.prod.com;Password=P@ssw0rd123!";
var jwtKey = "MySuperSecretJWTKey12345";
var apiKey = "sk-live-abc123def456";

// ❌ NEVER commit secrets to git
// appsettings.json with real passwords → pushed to GitHub → compromised
```

---

## Where to Store Secrets

| Environment     | Method                                      | Security Level |
|----------------|---------------------------------------------|----------------|
| Development     | User Secrets (dotnet user-secrets)          | Good           |
| Development     | .env files (with .gitignore)                | Acceptable     |
| Staging/Prod    | Environment variables                       | Good           |
| Production      | Azure Key Vault / AWS Secrets Manager       | Best           |
| CI/CD           | Pipeline secrets (GitHub Actions, Azure)    | Good           |

---

## User Secrets (Development)

Secrets stored **outside the project directory** — never committed to git:

```bash
# Initialize user secrets for the project
dotnet user-secrets init

# Set secrets
dotnet user-secrets set "Jwt:Key" "YourSuperSecretKeyThatIsAtLeast32CharactersLong"
dotnet user-secrets set "ConnectionStrings:Default" "Server=localhost;Database=MyDb;User=sa;Password=Dev123!"
dotnet user-secrets set "SendGrid:ApiKey" "SG.abc123..."
dotnet user-secrets set "Google:ClientSecret" "GOCSPX-abc123..."

# List all secrets
dotnet user-secrets list

# Remove a secret
dotnet user-secrets remove "Jwt:Key"

# Clear all secrets
dotnet user-secrets clear
```

Secrets are stored at:
```
Windows: %APPDATA%\Microsoft\UserSecrets\<user-secrets-id>\secrets.json
Linux:   ~/.microsoft/usersecrets/<user-secrets-id>/secrets.json
macOS:   ~/.microsoft/usersecrets/<user-secrets-id>/secrets.json
```

```json
// secrets.json (auto-generated, never committed)
{
  "Jwt:Key": "YourSuperSecretKeyThatIsAtLeast32CharactersLong",
  "ConnectionStrings:Default": "Server=localhost;Database=MyDb;...",
  "SendGrid:ApiKey": "SG.abc123..."
}
```

User Secrets are automatically loaded in Development:

```csharp
// Program.cs — already included by default in WebApplication.CreateBuilder
var builder = WebApplication.CreateBuilder(args);
// builder.Configuration automatically includes user secrets when
// ASPNETCORE_ENVIRONMENT = Development
```

---

## Environment Variables (Staging/Production)

```bash
# Linux/macOS
export ConnectionStrings__Default="Server=prod-db;Password=ProdP@ss!"
export Jwt__Key="ProductionSecretKey123456789012345"
export SendGrid__ApiKey="SG.production-key..."

# Windows (Command Prompt)
set ConnectionStrings__Default=Server=prod-db;Password=ProdP@ss!

# Windows (PowerShell)
$env:ConnectionStrings__Default = "Server=prod-db;Password=ProdP@ss!"

# Docker
docker run -e "ConnectionStrings__Default=Server=db;..." myapp
```

**Note:** Use double underscore `__` as separator (replaces `:` in config keys).

### Docker Compose

```yaml
# docker-compose.yml
services:
  api:
    image: myapp
    environment:
      - ConnectionStrings__Default=Server=db;Database=MyDb;User=sa;Password=${DB_PASSWORD}
      - Jwt__Key=${JWT_KEY}
    env_file:
      - .env  # Load from .env file (add to .gitignore!)
```

```bash
# .env (add to .gitignore!)
DB_PASSWORD=SuperSecretPassword123!
JWT_KEY=YourProductionJWTSecretKey
```

---

## Azure Key Vault (Production Best Practice)

```bash
dotnet add package Azure.Extensions.AspNetCore.Configuration.Secrets
dotnet add package Azure.Identity
```

```csharp
// Program.cs
builder.Configuration.AddAzureKeyVault(
    new Uri("https://myvault.vault.azure.net/"),
    new DefaultAzureCredential());

// Secrets in Key Vault are accessed like normal configuration:
var jwtKey = builder.Configuration["Jwt:Key"];
// Key Vault secret name: "Jwt--Key" (-- maps to : in config)
```

### Managed Identity (No Credentials Needed)

```csharp
// In Azure App Service / Azure Container Apps:
// 1. Enable managed identity on your app
// 2. Grant Key Vault access to the managed identity
// 3. DefaultAzureCredential automatically uses managed identity

builder.Configuration.AddAzureKeyVault(
    new Uri(builder.Configuration["KeyVault:Url"]!),
    new DefaultAzureCredential());
// No client ID or secret needed — Azure handles it
```

---

## AWS Secrets Manager

```bash
dotnet add package AWSSDK.SecretsManager
```

```csharp
public class AwsSecretsLoader
{
    public static async Task<Dictionary<string, string>> LoadSecretsAsync(string secretName)
    {
        var client = new AmazonSecretsManagerClient();
        var response = await client.GetSecretValueAsync(
            new GetSecretValueRequest { SecretId = secretName });

        return JsonSerializer.Deserialize<Dictionary<string, string>>(
            response.SecretString)!;
    }
}
```

---

## Configuration Priority

ASP.NET Core loads configuration in this order (last wins):

```
1. appsettings.json                    ← Base config (no secrets!)
2. appsettings.{Environment}.json      ← Environment overrides
3. User Secrets (Development only)     ← Dev secrets
4. Environment variables               ← Deployment config
5. Command-line arguments              ← Runtime overrides
6. Azure Key Vault (if configured)     ← Production secrets
```

---

## .gitignore for Secrets

```gitignore
# Never commit secrets
.env
.env.*
*.env
appsettings.*.local.json
secrets.json

# User secrets are outside the project, but just in case
**/UserSecrets/

# Certificates
*.pfx
*.pem
*.key
```

---

## appsettings.json — What Goes Where

```json
// appsettings.json — SAFE to commit (no secrets)
{
  "Logging": { "LogLevel": { "Default": "Information" } },
  "AllowedHosts": "*",
  "Jwt": {
    "Issuer": "MyApp",
    "Audience": "MyAppUsers",
    "AccessTokenExpirationMinutes": 30
  },
  "ConnectionStrings": {
    "Default": ""   // Empty — filled by secrets/env vars
  }
}

// appsettings.Development.json — SAFE (dev settings, no secrets)
{
  "Logging": { "LogLevel": { "Default": "Debug" } }
}
```

```bash
# Secrets go in User Secrets or env vars — NEVER in appsettings.json
dotnet user-secrets set "Jwt:Key" "DevSecretKey123..."
dotnet user-secrets set "ConnectionStrings:Default" "Server=localhost;..."
```

---

## Validating Required Configuration

```csharp
// Fail fast if secrets are missing
public class JwtSettings
{
    public string Key { get; init; } = string.Empty;
    public string Issuer { get; init; } = string.Empty;
    public string Audience { get; init; } = string.Empty;
}

builder.Services.AddOptions<JwtSettings>()
    .BindConfiguration("Jwt")
    .Validate(s => !string.IsNullOrEmpty(s.Key), "JWT Key is required")
    .Validate(s => s.Key.Length >= 32, "JWT Key must be at least 32 characters")
    .ValidateOnStart();  // Fail at startup, not at first use
```

---

## Summary

| Method                  | Environment    | How It Works                          |
|------------------------|----------------|---------------------------------------|
| User Secrets            | Development   | Stored outside project directory      |
| .env files              | Development   | Loaded via docker-compose or library  |
| Environment variables   | All           | `__` separator, loaded automatically  |
| Azure Key Vault         | Production    | Managed identity, auto-refreshing     |
| AWS Secrets Manager     | Production    | IAM roles, SDK integration            |
| appsettings.json        | None (base)   | Never store secrets here              |

| Rule                                                           |
|---------------------------------------------------------------|
| Never commit secrets to git                                    |
| Use User Secrets for development                               |
| Use environment variables or Key Vault for production          |
| Validate required config at startup with `ValidateOnStart()`  |
| Rotate secrets regularly                                       |
| Use managed identity when possible (no credentials to manage) |
