# Azure Key Vault

## What Is Azure Key Vault?

Azure Key Vault is a **secure cloud service for storing secrets** — connection strings, API keys, passwords, certificates, and encryption keys. Instead of hardcoding secrets in config files or environment variables, your app retrieves them securely from Key Vault at runtime.

```
BAD — secrets in code or config:
  appsettings.json: { "Jwt:Key": "my-super-secret-key" }
  .env: DB_PASSWORD=P@ssw0rd123
  → Committed to git, visible in Azure portal, accessible on disk

GOOD — secrets in Key Vault:
  Key Vault: JwtKey = "my-super-secret-key"
  App: builder.Configuration.AddAzureKeyVault(...)
  → Secrets never in code, access controlled, audited
```

---

## Why Key Vault?

| Feature              | Environment Variables     | Key Vault                      |
|---------------------|---------------------------|--------------------------------|
| Encryption           | At rest (OS-dependent)   | Always encrypted (HSM-backed)  |
| Access control       | Anyone with server access| RBAC — granular permissions    |
| Audit logging        | No                       | Full audit trail               |
| Rotation             | Manual                   | Automatic rotation support     |
| Versioning           | No                       | Yes — keep history             |
| Centralized          | Per server/app           | One vault, many apps           |

---

## Setup

### Create Key Vault

```bash
# Create Key Vault
az keyvault create \
  --name my-app-vault \
  --resource-group MyApp-RG \
  --location eastus

# Add secrets
az keyvault secret set \
  --vault-name my-app-vault \
  --name "Jwt--Key" \
  --value "YourSuperSecretKeyThatIsAtLeast32Characters"

az keyvault secret set \
  --vault-name my-app-vault \
  --name "ConnectionStrings--DefaultConnection" \
  --value "Server=tcp:mydb.database.windows.net;Database=MyApp;..."

az keyvault secret set \
  --vault-name my-app-vault \
  --name "SendGrid--ApiKey" \
  --value "SG.your-sendgrid-key"
```

> **Naming convention**: Use `--` (double dash) as separator. Azure Key Vault doesn't allow `:` in secret names, so `Jwt:Key` becomes `Jwt--Key`, which maps back to `Jwt:Key` in configuration.

### Install Package

```bash
dotnet add package Azure.Extensions.AspNetCore.Configuration.Secrets
dotnet add package Azure.Identity
```

---

## Integration with ASP.NET Core

### Using Managed Identity (Production)

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// Add Key Vault as configuration source
var keyVaultUrl = builder.Configuration["KeyVault:Url"];
// Or: var keyVaultUrl = "https://my-app-vault.vault.azure.net/";

if (!string.IsNullOrEmpty(keyVaultUrl))
{
    builder.Configuration.AddAzureKeyVault(
        new Uri(keyVaultUrl),
        new DefaultAzureCredential());
}

// Now secrets are available in Configuration:
var jwtKey = builder.Configuration["Jwt:Key"];           // From Key Vault
var connString = builder.Configuration.GetConnectionString("DefaultConnection"); // From Key Vault
```

### Grant Access to App Service

```bash
# Enable managed identity on App Service
az webapp identity assign \
  --name my-dotnet-api \
  --resource-group MyApp-RG

# Get the identity's object ID
az webapp identity show \
  --name my-dotnet-api \
  --resource-group MyApp-RG \
  --query principalId -o tsv

# Grant the identity access to Key Vault secrets
az keyvault set-policy \
  --name my-app-vault \
  --object-id <principal-id> \
  --secret-permissions get list
```

---

## Local Development

For local development, `DefaultAzureCredential` uses your Azure CLI login:

```bash
# Login to Azure CLI
az login

# Your local app can now access Key Vault using your Azure account
```

```csharp
// DefaultAzureCredential tries these in order:
// 1. Environment variables (AZURE_CLIENT_ID, etc.)
// 2. Managed Identity (on Azure)
// 3. Visual Studio credential
// 4. Azure CLI credential (az login)
// 5. Azure PowerShell credential
```

### Fallback for Local Development

```csharp
// Program.cs — use Key Vault in production, local secrets in development
if (builder.Environment.IsProduction())
{
    builder.Configuration.AddAzureKeyVault(
        new Uri(builder.Configuration["KeyVault:Url"]!),
        new DefaultAzureCredential());
}
else
{
    // Development uses User Secrets or appsettings.Development.json
    // dotnet user-secrets set "Jwt:Key" "dev-secret-key"
}
```

---

## Direct Access (ISecretClient)

For reading/writing secrets programmatically:

```csharp
builder.Services.AddSingleton(new SecretClient(
    new Uri(builder.Configuration["KeyVault:Url"]!),
    new DefaultAzureCredential()));
```

```csharp
public class SecretService
{
    private readonly SecretClient _client;

    public SecretService(SecretClient client) => _client = client;

    public async Task<string> GetSecretAsync(string name)
    {
        var response = await _client.GetSecretAsync(name);
        return response.Value.Value;
    }

    public async Task SetSecretAsync(string name, string value)
    {
        await _client.SetSecretAsync(name, value);
    }

    public async Task<Dictionary<string, string>> GetAllSecretsAsync()
    {
        var secrets = new Dictionary<string, string>();

        await foreach (var secretProperties in _client.GetPropertiesOfSecretsAsync())
        {
            var secret = await _client.GetSecretAsync(secretProperties.Name);
            secrets[secretProperties.Name] = secret.Value.Value;
        }

        return secrets;
    }
}
```

---

## Secret Rotation

Key Vault supports automatic rotation and versioning:

```bash
# Set secret with expiration
az keyvault secret set \
  --vault-name my-app-vault \
  --name "Jwt--Key" \
  --value "new-rotated-key" \
  --expires "2025-12-31T23:59:59Z"

# List versions
az keyvault secret list-versions \
  --vault-name my-app-vault \
  --name "Jwt--Key"
```

### Reload Secrets on Change

```csharp
builder.Configuration.AddAzureKeyVault(
    new Uri(keyVaultUrl),
    new DefaultAzureCredential(),
    new AzureKeyVaultConfigurationOptions
    {
        ReloadInterval = TimeSpan.FromMinutes(5)  // Check for new versions
    });
```

---

## Configuration Priority

```
Configuration sources (lowest to highest priority):
  1. appsettings.json
  2. appsettings.{Environment}.json
  3. User Secrets (Development only)
  4. Environment variables
  5. Azure Key Vault          ← overrides all above
  6. Command-line arguments

Key Vault secrets override appsettings.json values automatically.
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Key Vault                  | Secure cloud storage for secrets and keys        |
| `AddAzureKeyVault()`       | Add Key Vault as a configuration source          |
| `DefaultAzureCredential`   | Auto-detects auth (managed identity, CLI, etc.)  |
| Managed Identity           | Passwordless access from App Service             |
| Secret naming              | Use `--` separator (maps to `:` in config)       |
| SecretClient               | Direct SDK access for read/write secrets         |
| Versioning                 | Key Vault keeps history of secret values         |
| ReloadInterval             | Periodically check for updated secrets           |
| RBAC                       | Control who/what can access secrets              |
