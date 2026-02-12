# Azure Blob Storage

## What Is Azure Blob Storage?

Azure Blob Storage is a **cloud object storage service** for storing unstructured data — files, images, videos, documents, backups. It's massively scalable, cheap, and accessible via HTTP.

```
Traditional file storage:
  App → Save to local disk (wwwroot/uploads/)
  Problem: Disk space limits, doesn't work with multiple servers, lost on redeploy

Azure Blob Storage:
  App → Upload to Blob Storage (cloud)
  ✓ Unlimited storage
  ✓ All servers access the same files
  ✓ CDN integration for fast delivery
  ✓ Survives deployments
```

---

## Key Concepts

```
Storage Account
  └── Container (like a folder)
       ├── Blob: images/product-1.jpg
       ├── Blob: images/product-2.jpg
       ├── Blob: documents/invoice-001.pdf
       └── Blob: avatars/user-123.png

URL format:
  https://{account}.blob.core.windows.net/{container}/{blob}
  https://myappstorage.blob.core.windows.net/images/product-1.jpg
```

| Concept           | Description                                    |
|------------------|------------------------------------------------|
| Storage Account   | Top-level namespace for all storage services  |
| Container         | Groups blobs together (like a folder)         |
| Blob              | The actual file (binary large object)         |
| Block blob        | For files up to 190 TB (most common)          |
| Access tier       | Hot (frequent), Cool (infrequent), Archive    |

---

## Setup

### Create Resources

```bash
# Create storage account
az storage account create \
  --name myappstorage \
  --resource-group MyApp-RG \
  --location eastus \
  --sku Standard_LRS

# Create container
az storage container create \
  --name uploads \
  --account-name myappstorage \
  --public-access off    # Private by default
```

### Install Package

```bash
dotnet add package Azure.Storage.Blobs
```

### Configuration

```json
{
  "AzureStorage": {
    "ConnectionString": "DefaultEndpointsProtocol=https;AccountName=myappstorage;AccountKey=...",
    "ContainerName": "uploads"
  }
}
```

---

## Blob Service Implementation

```csharp
public interface IBlobService
{
    Task<string> UploadAsync(Stream stream, string fileName, string contentType);
    Task<Stream?> DownloadAsync(string blobName);
    Task DeleteAsync(string blobName);
    Task<bool> ExistsAsync(string blobName);
    string GetBlobUrl(string blobName);
}

public class AzureBlobService : IBlobService
{
    private readonly BlobContainerClient _container;

    public AzureBlobService(IConfiguration config)
    {
        var connectionString = config["AzureStorage:ConnectionString"]!;
        var containerName = config["AzureStorage:ContainerName"]!;

        var blobServiceClient = new BlobServiceClient(connectionString);
        _container = blobServiceClient.GetBlobContainerClient(containerName);
        _container.CreateIfNotExists();
    }

    public async Task<string> UploadAsync(
        Stream stream, string fileName, string contentType)
    {
        // Generate unique blob name
        var blobName = $"{Guid.NewGuid()}{Path.GetExtension(fileName)}";

        var blobClient = _container.GetBlobClient(blobName);

        await blobClient.UploadAsync(stream, new BlobHttpHeaders
        {
            ContentType = contentType
        });

        return blobName;
    }

    public async Task<Stream?> DownloadAsync(string blobName)
    {
        var blobClient = _container.GetBlobClient(blobName);

        if (!await blobClient.ExistsAsync())
            return null;

        var response = await blobClient.DownloadStreamingAsync();
        return response.Value.Content;
    }

    public async Task DeleteAsync(string blobName)
    {
        var blobClient = _container.GetBlobClient(blobName);
        await blobClient.DeleteIfExistsAsync();
    }

    public async Task<bool> ExistsAsync(string blobName)
    {
        var blobClient = _container.GetBlobClient(blobName);
        return await blobClient.ExistsAsync();
    }

    public string GetBlobUrl(string blobName)
    {
        var blobClient = _container.GetBlobClient(blobName);
        return blobClient.Uri.ToString();
    }
}
```

### Registration

```csharp
builder.Services.AddSingleton<IBlobService, AzureBlobService>();
```

---

## File Upload Controller

```csharp
[ApiController]
[Route("api/[controller]")]
public class FilesController : ControllerBase
{
    private readonly IBlobService _blobService;
    private static readonly string[] AllowedExtensions = [".jpg", ".jpeg", ".png", ".gif", ".pdf"];
    private const long MaxFileSize = 10 * 1024 * 1024;  // 10 MB

    public FilesController(IBlobService blobService)
        => _blobService = blobService;

    [HttpPost("upload")]
    [RequestSizeLimit(10 * 1024 * 1024)]
    public async Task<IActionResult> Upload(IFormFile file)
    {
        // Validate
        if (file.Length == 0)
            return BadRequest("File is empty");

        if (file.Length > MaxFileSize)
            return BadRequest("File exceeds 10 MB limit");

        var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!AllowedExtensions.Contains(extension))
            return BadRequest($"File type {extension} is not allowed");

        // Upload
        await using var stream = file.OpenReadStream();
        var blobName = await _blobService.UploadAsync(
            stream, file.FileName, file.ContentType);

        var url = _blobService.GetBlobUrl(blobName);

        return Ok(new { BlobName = blobName, Url = url });
    }

    [HttpGet("{blobName}")]
    public async Task<IActionResult> Download(string blobName)
    {
        var stream = await _blobService.DownloadAsync(blobName);
        if (stream is null)
            return NotFound();

        var contentType = GetContentType(blobName);
        return File(stream, contentType, blobName);
    }

    [HttpDelete("{blobName}")]
    public async Task<IActionResult> Delete(string blobName)
    {
        await _blobService.DeleteAsync(blobName);
        return NoContent();
    }

    private static string GetContentType(string fileName) =>
        Path.GetExtension(fileName).ToLower() switch
        {
            ".jpg" or ".jpeg" => "image/jpeg",
            ".png" => "image/png",
            ".gif" => "image/gif",
            ".pdf" => "application/pdf",
            _ => "application/octet-stream"
        };
}
```

---

## Organizing Blobs with Virtual Directories

```csharp
public async Task<string> UploadAsync(
    Stream stream, string fileName, string contentType, string folder)
{
    // Virtual directory structure
    var blobName = $"{folder}/{Guid.NewGuid()}{Path.GetExtension(fileName)}";
    // Result: "products/a1b2c3d4.jpg" or "avatars/e5f6g7h8.png"

    var blobClient = _container.GetBlobClient(blobName);
    await blobClient.UploadAsync(stream, new BlobHttpHeaders
    {
        ContentType = contentType
    });

    return blobName;
}

// Usage
var blobName = await _blobService.UploadAsync(stream, file.FileName, file.ContentType, "products");
// URL: https://myappstorage.blob.core.windows.net/uploads/products/a1b2c3d4.jpg
```

---

## SAS Tokens (Temporary Access)

Generate time-limited URLs for private blobs:

```csharp
public string GenerateSasUrl(string blobName, TimeSpan expiry)
{
    var blobClient = _container.GetBlobClient(blobName);

    var sasBuilder = new BlobSasBuilder
    {
        BlobContainerName = _container.Name,
        BlobName = blobName,
        Resource = "b",                            // b = blob
        ExpiresOn = DateTimeOffset.UtcNow.Add(expiry)
    };

    sasBuilder.SetPermissions(BlobSasPermissions.Read);

    var sasUrl = blobClient.GenerateSasUri(sasBuilder);
    return sasUrl.ToString();
}

// Usage: temporary download link (1 hour)
var tempUrl = _blobService.GenerateSasUrl("documents/invoice.pdf", TimeSpan.FromHours(1));
// https://myappstorage.blob.core.windows.net/uploads/documents/invoice.pdf?sv=2023-01-03&se=...&sig=...
```

---

## Local Development (Azurite)

Use the Azure Storage Emulator for local development:

```bash
# Install and run Azurite
npm install -g azurite
azurite --silent

# Or with Docker
docker run -p 10000:10000 -p 10001:10001 mcr.microsoft.com/azure-storage/azurite
```

```json
{
  "AzureStorage": {
    "ConnectionString": "UseDevelopmentStorage=true",
    "ContainerName": "uploads"
  }
}
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Blob Storage               | Cloud storage for files, images, documents       |
| Storage Account            | Top-level namespace for storage                  |
| Container                  | Groups blobs (like a folder)                     |
| BlobContainerClient        | SDK client for container operations              |
| Upload / Download / Delete | Core blob operations via SDK                     |
| SAS token                  | Time-limited access URL for private blobs        |
| Virtual directories        | Organize blobs with path prefixes                |
| Access tiers               | Hot (frequent), Cool (infrequent), Archive       |
| Azurite                    | Local emulator for development                   |
