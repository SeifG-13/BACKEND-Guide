# Email Sending (SMTP, SendGrid)

## Why Send Emails from Backend?

Most applications need to send transactional emails — account verification, password resets, order confirmations, notifications. Your backend sends these programmatically through SMTP or email service providers.

```
Common Transactional Emails:
  ✓ Welcome / account verification
  ✓ Password reset links
  ✓ Order confirmation / receipts
  ✓ Notification alerts
  ✓ Two-factor authentication codes
  ✓ Invoice / billing emails
```

---

## Option 1: SMTP (Simple Mail Transfer Protocol)

SMTP is the standard protocol for sending emails. You can use any SMTP server — Gmail, Outlook, or your own.

### Configuration

```json
// appsettings.json
{
  "Email": {
    "SmtpHost": "smtp.gmail.com",
    "SmtpPort": 587,
    "SenderEmail": "noreply@yourapp.com",
    "SenderName": "YourApp",
    "Username": "your-email@gmail.com",
    "Password": "your-app-password"
  }
}
```

```csharp
public class EmailSettings
{
    public string SmtpHost { get; set; } = string.Empty;
    public int SmtpPort { get; set; } = 587;
    public string SenderEmail { get; set; } = string.Empty;
    public string SenderName { get; set; } = string.Empty;
    public string Username { get; set; } = string.Empty;
    public string Password { get; set; } = string.Empty;
}
```

### Using MailKit (Recommended SMTP Library)

```bash
dotnet add package MailKit
```

```csharp
public interface IEmailService
{
    Task SendAsync(string to, string subject, string htmlBody);
    Task SendAsync(EmailMessage message);
}

public class SmtpEmailService : IEmailService
{
    private readonly EmailSettings _settings;
    private readonly ILogger<SmtpEmailService> _logger;

    public SmtpEmailService(
        IOptions<EmailSettings> settings,
        ILogger<SmtpEmailService> logger)
    {
        _settings = settings.Value;
        _logger = logger;
    }

    public async Task SendAsync(string to, string subject, string htmlBody)
    {
        await SendAsync(new EmailMessage
        {
            To = [to],
            Subject = subject,
            HtmlBody = htmlBody
        });
    }

    public async Task SendAsync(EmailMessage message)
    {
        var email = new MimeMessage();

        email.From.Add(new MailboxAddress(_settings.SenderName, _settings.SenderEmail));

        foreach (var to in message.To)
            email.To.Add(MailboxAddress.Parse(to));

        foreach (var cc in message.Cc)
            email.Cc.Add(MailboxAddress.Parse(cc));

        email.Subject = message.Subject;

        var builder = new BodyBuilder
        {
            HtmlBody = message.HtmlBody,
            TextBody = message.TextBody
        };

        // Add attachments
        foreach (var attachment in message.Attachments)
        {
            builder.Attachments.Add(
                attachment.FileName,
                attachment.Content,
                ContentType.Parse(attachment.ContentType));
        }

        email.Body = builder.ToMessageBody();

        using var smtp = new MailKit.Net.Smtp.SmtpClient();

        try
        {
            await smtp.ConnectAsync(
                _settings.SmtpHost,
                _settings.SmtpPort,
                MailKit.Security.SecureSocketOptions.StartTls);

            await smtp.AuthenticateAsync(_settings.Username, _settings.Password);
            await smtp.SendAsync(email);

            _logger.LogInformation("Email sent to {To}: {Subject}",
                string.Join(", ", message.To), message.Subject);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to send email to {To}", string.Join(", ", message.To));
            throw;
        }
        finally
        {
            await smtp.DisconnectAsync(true);
        }
    }
}
```

### Email Message Model

```csharp
public class EmailMessage
{
    public List<string> To { get; set; } = [];
    public List<string> Cc { get; set; } = [];
    public string Subject { get; set; } = string.Empty;
    public string HtmlBody { get; set; } = string.Empty;
    public string? TextBody { get; set; }
    public List<EmailAttachment> Attachments { get; set; } = [];
}

public class EmailAttachment
{
    public string FileName { get; set; } = string.Empty;
    public byte[] Content { get; set; } = [];
    public string ContentType { get; set; } = "application/octet-stream";
}
```

---

## Option 2: SendGrid

SendGrid is a cloud email service — no SMTP server to manage. Better deliverability and analytics.

### Install

```bash
dotnet add package SendGrid
```

### Configuration

```json
{
  "SendGrid": {
    "ApiKey": "SG.your-api-key-here",
    "SenderEmail": "noreply@yourapp.com",
    "SenderName": "YourApp"
  }
}
```

### Implementation

```csharp
public class SendGridEmailService : IEmailService
{
    private readonly SendGridClient _client;
    private readonly string _senderEmail;
    private readonly string _senderName;
    private readonly ILogger<SendGridEmailService> _logger;

    public SendGridEmailService(
        IConfiguration config,
        ILogger<SendGridEmailService> logger)
    {
        _client = new SendGridClient(config["SendGrid:ApiKey"]!);
        _senderEmail = config["SendGrid:SenderEmail"]!;
        _senderName = config["SendGrid:SenderName"]!;
        _logger = logger;
    }

    public async Task SendAsync(string to, string subject, string htmlBody)
    {
        var from = new EmailAddress(_senderEmail, _senderName);
        var toAddress = new EmailAddress(to);

        var msg = MailHelper.CreateSingleEmail(from, toAddress, subject, null, htmlBody);

        var response = await _client.SendEmailAsync(msg);

        if (!response.IsSuccessStatusCode)
        {
            var body = await response.Body.ReadAsStringAsync();
            _logger.LogError("SendGrid failed: {Status} - {Body}",
                response.StatusCode, body);
            throw new Exception($"Email sending failed: {response.StatusCode}");
        }

        _logger.LogInformation("Email sent via SendGrid to {To}: {Subject}", to, subject);
    }

    public async Task SendAsync(EmailMessage message)
    {
        var from = new EmailAddress(_senderEmail, _senderName);
        var tos = message.To.Select(t => new EmailAddress(t)).ToList();

        var msg = MailHelper.CreateSingleEmailToMultipleRecipients(
            from, tos, message.Subject, message.TextBody, message.HtmlBody);

        // Attachments
        foreach (var attachment in message.Attachments)
        {
            msg.AddAttachment(
                attachment.FileName,
                Convert.ToBase64String(attachment.Content),
                attachment.ContentType);
        }

        await _client.SendEmailAsync(msg);
    }
}
```

---

## Email Templates

### Simple Template Engine

```csharp
public class EmailTemplateService
{
    public string RenderWelcomeEmail(string userName, string verificationLink)
    {
        return $"""
            <html>
            <body style="font-family: Arial, sans-serif; padding: 20px;">
                <h1>Welcome, {userName}!</h1>
                <p>Thanks for signing up. Please verify your email address:</p>
                <a href="{verificationLink}"
                   style="background: #007bff; color: white; padding: 12px 24px;
                          text-decoration: none; border-radius: 4px;">
                    Verify Email
                </a>
                <p style="margin-top: 20px; color: #666;">
                    If you didn't create an account, please ignore this email.
                </p>
            </body>
            </html>
            """;
    }

    public string RenderPasswordResetEmail(string resetLink, int expirationMinutes)
    {
        return $"""
            <html>
            <body style="font-family: Arial, sans-serif; padding: 20px;">
                <h1>Password Reset</h1>
                <p>You requested a password reset. Click the link below:</p>
                <a href="{resetLink}"
                   style="background: #dc3545; color: white; padding: 12px 24px;
                          text-decoration: none; border-radius: 4px;">
                    Reset Password
                </a>
                <p style="margin-top: 20px; color: #666;">
                    This link expires in {expirationMinutes} minutes.
                </p>
            </body>
            </html>
            """;
    }

    public string RenderOrderConfirmation(string customerName, string orderId, decimal total)
    {
        return $"""
            <html>
            <body style="font-family: Arial, sans-serif; padding: 20px;">
                <h1>Order Confirmation</h1>
                <p>Hi {customerName}, your order has been confirmed!</p>
                <table style="border-collapse: collapse; width: 100%;">
                    <tr>
                        <td style="padding: 8px; border: 1px solid #ddd;"><strong>Order ID</strong></td>
                        <td style="padding: 8px; border: 1px solid #ddd;">{orderId}</td>
                    </tr>
                    <tr>
                        <td style="padding: 8px; border: 1px solid #ddd;"><strong>Total</strong></td>
                        <td style="padding: 8px; border: 1px solid #ddd;">${total:F2}</td>
                    </tr>
                </table>
            </body>
            </html>
            """;
    }
}
```

---

## Sending Emails in Background

Never send emails synchronously in a request — use a background service:

```csharp
// Queue-based approach using Channels
public class EmailBackgroundService : BackgroundService
{
    private readonly Channel<EmailMessage> _channel;
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<EmailBackgroundService> _logger;

    public EmailBackgroundService(
        Channel<EmailMessage> channel,
        IServiceScopeFactory scopeFactory,
        ILogger<EmailBackgroundService> logger)
    {
        _channel = channel;
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var message in _channel.Reader.ReadAllAsync(stoppingToken))
        {
            try
            {
                using var scope = _scopeFactory.CreateScope();
                var emailService = scope.ServiceProvider
                    .GetRequiredService<IEmailService>();

                await emailService.SendAsync(message);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex,
                    "Failed to send email to {To}", string.Join(", ", message.To));
            }
        }
    }
}

// Email queue service (inject this in controllers/services)
public class EmailQueue
{
    private readonly Channel<EmailMessage> _channel;

    public EmailQueue(Channel<EmailMessage> channel) => _channel = channel;

    public async Task EnqueueAsync(EmailMessage message)
        => await _channel.Writer.WriteAsync(message);
}
```

### Registration

```csharp
// Program.cs
builder.Services.AddSingleton(Channel.CreateUnbounded<EmailMessage>());
builder.Services.AddSingleton<EmailQueue>();
builder.Services.AddHostedService<EmailBackgroundService>();
builder.Services.Configure<EmailSettings>(
    builder.Configuration.GetSection("Email"));
builder.Services.AddScoped<IEmailService, SmtpEmailService>();
```

### Usage in Controller

```csharp
[HttpPost("register")]
public async Task<IActionResult> Register(
    RegisterRequest request,
    [FromServices] EmailQueue emailQueue,
    [FromServices] EmailTemplateService templates)
{
    // Create user...

    // Queue email for background sending
    var verificationLink = $"https://yourapp.com/verify?token={token}";
    var html = templates.RenderWelcomeEmail(request.Name, verificationLink);

    await emailQueue.EnqueueAsync(new EmailMessage
    {
        To = [request.Email],
        Subject = "Welcome! Please verify your email",
        HtmlBody = html
    });

    return Ok(new { Message = "Registration successful. Check your email." });
}
```

---

## Provider Comparison

| Feature           | SMTP (MailKit)          | SendGrid                | AWS SES                |
|------------------|-------------------------|-------------------------|------------------------|
| Setup             | Need SMTP server       | API key                 | AWS account            |
| Deliverability    | Depends on server      | High                    | High                   |
| Rate limits       | Server-dependent       | 100/day (free)          | 200/day (sandbox)      |
| Analytics         | None                   | Opens, clicks, bounces  | Basic                  |
| Templates         | Build yourself         | Built-in editor         | Built-in               |
| Cost              | Free (own server)      | Free tier + paid        | $0.10/1000 emails      |
| Best for          | Development, small apps| Production apps         | AWS infrastructure     |

---

## Development — Fake Email Service

Don't send real emails during development:

```csharp
public class FakeEmailService : IEmailService
{
    private readonly ILogger<FakeEmailService> _logger;

    public FakeEmailService(ILogger<FakeEmailService> logger)
        => _logger = logger;

    public Task SendAsync(string to, string subject, string htmlBody)
    {
        _logger.LogInformation(
            "FAKE EMAIL → To: {To} | Subject: {Subject} | Body length: {Length}",
            to, subject, htmlBody.Length);
        return Task.CompletedTask;
    }

    public Task SendAsync(EmailMessage message)
    {
        _logger.LogInformation(
            "FAKE EMAIL → To: {To} | Subject: {Subject}",
            string.Join(", ", message.To), message.Subject);
        return Task.CompletedTask;
    }
}

// Register based on environment
if (builder.Environment.IsDevelopment())
    builder.Services.AddScoped<IEmailService, FakeEmailService>();
else
    builder.Services.AddScoped<IEmailService, SmtpEmailService>();
```

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| SMTP                       | Standard email protocol (MailKit library)         |
| SendGrid                   | Cloud email API — better deliverability          |
| MailKit                     | Recommended .NET SMTP library                    |
| IEmailService               | Abstraction for sending emails                   |
| Email templates             | HTML templates with string interpolation         |
| Background sending          | Queue emails, send via BackgroundService         |
| Channel<EmailMessage>       | Thread-safe queue for email processing           |
| Fake email service          | Log-only service for development                 |
| Attachments                 | Supported via BodyBuilder (MailKit)              |
| Always use HTTPS links      | Email links should always be secure              |
