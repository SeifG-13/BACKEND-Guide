# Compression (Gzip, Brotli)

## Why Compress Responses?

Compression reduces the **size of HTTP responses**, making them faster to transfer over the network. A typical JSON API response can be reduced by 60-90%.

```
Without Compression:
  Response: 250 KB JSON → Transfer: 250 KB → ~50ms on fast connection

With Gzip:
  Response: 250 KB JSON → Compressed: 35 KB → Transfer: 35 KB → ~7ms
  ~85% size reduction

With Brotli:
  Response: 250 KB JSON → Compressed: 28 KB → Transfer: 28 KB → ~5ms
  ~89% size reduction
```

---

## Compression Algorithms

| Algorithm   | Compression Ratio | Speed          | Browser Support | Best For              |
|------------|-------------------|----------------|------------------|-----------------------|
| Gzip        | Good (~85%)      | Fast           | Universal        | General use           |
| Brotli      | Better (~89%)    | Slower compress | Modern browsers  | Static assets, APIs   |
| Deflate     | OK (~80%)        | Fastest        | Universal        | Legacy compatibility  |

> Brotli compresses better but takes more CPU. Gzip is the safe default.

---

## Setup — Response Compression Middleware

```csharp
// Program.cs
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;   // Also compress HTTPS responses

    // Preferred order: Brotli first, then Gzip
    options.Providers.Add<BrotliCompressionProvider>();
    options.Providers.Add<GzipCompressionProvider>();

    // Additional MIME types to compress (JSON and text are included by default)
    options.MimeTypes = ResponseCompressionDefaults.MimeTypes.Concat([
        "application/json",
        "application/xml",
        "text/plain",
        "text/csv",
        "image/svg+xml"
    ]);
});

// Configure compression levels
builder.Services.Configure<BrotliCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Fastest;   // Good balance
});

builder.Services.Configure<GzipCompressionProviderOptions>(options =>
{
    options.Level = CompressionLevel.Optimal;    // Better compression
});

var app = builder.Build();

// Add middleware BEFORE other response-modifying middleware
app.UseResponseCompression();
app.UseStaticFiles();
app.UseRouting();
```

---

## How It Works

```
1. Client sends request with Accept-Encoding header:
   GET /api/products
   Accept-Encoding: br, gzip, deflate

2. Server checks if compression is available:
   - Client supports Brotli (br)? → Use Brotli
   - Client supports Gzip? → Use Gzip
   - Neither? → Send uncompressed

3. Server responds with compressed body:
   HTTP 200 OK
   Content-Encoding: br
   Content-Type: application/json
   [compressed bytes]

4. Client decompresses automatically (transparent to JavaScript)
```

---

## Compression Levels

```csharp
// CompressionLevel options:
CompressionLevel.Fastest     // Least compression, fastest CPU
CompressionLevel.Optimal     // Good compression, moderate CPU
CompressionLevel.SmallestSize // Best compression, most CPU
CompressionLevel.NoCompression // Disabled
```

| Level          | Gzip Ratio | Brotli Ratio | CPU Impact | Use When                  |
|---------------|------------|--------------|------------|---------------------------|
| Fastest        | ~75%      | ~80%         | Low        | High-traffic APIs         |
| Optimal        | ~85%      | ~87%         | Medium     | Default / balanced        |
| SmallestSize   | ~88%      | ~92%         | High       | Static assets, infrequent |

---

## Selective Compression

### Skip Compression for Small Responses

```csharp
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<BrotliCompressionProvider>();
    options.Providers.Add<GzipCompressionProvider>();

    // Only compress these content types
    options.MimeTypes = [
        "application/json",
        "text/html",
        "text/plain",
        "text/css",
        "application/javascript",
        "image/svg+xml"
    ];

    // Don't compress these (already compressed or binary)
    // Images (PNG, JPEG), videos, ZIP files are already compressed
});
```

### Disable for Specific Endpoints

```csharp
[HttpGet("stream")]
public IActionResult StreamData()
{
    // Disable compression for streaming responses
    var feature = HttpContext.Features.Get<IHttpResponseBodyFeature>();
    feature?.DisableBuffering();

    Response.Headers.ContentEncoding = "";  // Clear any compression
    return File(stream, "application/octet-stream");
}
```

---

## Request Decompression (.NET 7+)

Handle compressed request bodies (clients sending compressed data):

```csharp
builder.Services.AddRequestDecompression();

var app = builder.Build();

app.UseRequestDecompression();  // Before UseRouting

// Now clients can send:
// POST /api/data
// Content-Encoding: gzip
// [gzip compressed body]
```

---

## Static File Compression

For static files, pre-compress at build time for best performance:

```csharp
app.UseStaticFiles(new StaticFileOptions
{
    OnPrepareResponse = ctx =>
    {
        // Cache static files for 1 year
        ctx.Context.Response.Headers.Append(
            "Cache-Control", "public, max-age=31536000");
    }
});

// The middleware automatically serves pre-compressed files:
// wwwroot/app.js      → uncompressed (fallback)
// wwwroot/app.js.gz   → served when client accepts gzip
// wwwroot/app.js.br   → served when client accepts brotli
```

---

## Don't Compress These

```
Already compressed formats (compression won't help, wastes CPU):
  ✗ JPEG, PNG, WebP (images)
  ✗ MP4, WebM (video)
  ✗ MP3, AAC (audio)
  ✗ ZIP, RAR, 7z (archives)
  ✗ PDF (usually compressed)
  ✗ WOFF2 (fonts — already Brotli compressed)

Good candidates for compression:
  ✓ JSON (API responses)
  ✓ HTML, CSS, JavaScript
  ✓ XML, CSV, plain text
  ✓ SVG (text-based images)
```

---

## Testing Compression

```bash
# Check if compression is working
curl -H "Accept-Encoding: gzip" -I https://localhost:5001/api/products

# Expected response headers:
# Content-Encoding: gzip
# Vary: Accept-Encoding

# Compare sizes
curl -s https://localhost:5001/api/products | wc -c        # Uncompressed
curl -s -H "Accept-Encoding: gzip" --compressed https://localhost:5001/api/products | wc -c  # Original size after decompression
```

---

## Security Note — HTTPS Compression

```
Compressing HTTPS responses can expose you to BREACH attacks:
  - Attacker guesses parts of the response body
  - Compressed size changes reveal if the guess was correct

Mitigation:
  ✓ EnableForHttps = true is generally safe for APIs (no user secrets in body)
  ✓ Don't include CSRF tokens in compressed responses
  ✓ Use SameSite cookies
  ✓ Rate limit requests

Most API scenarios are fine with HTTPS compression enabled.
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| Gzip                       | Universal compression, good ratio                |
| Brotli                     | Better ratio, modern browsers                    |
| `AddResponseCompression()` | Enable server-side response compression          |
| `Content-Encoding`         | Header telling client how response is compressed |
| `Accept-Encoding`          | Header from client saying what it supports       |
| `CompressionLevel.Fastest` | Low CPU, less compression                        |
| `CompressionLevel.Optimal` | Balanced (recommended default)                   |
| Skip binary formats        | Don't compress JPEG, PNG, ZIP, etc.              |
| BREACH risk                | Minor risk with HTTPS, generally safe for APIs   |
| 60-90% reduction           | Typical savings for JSON/HTML/text               |
