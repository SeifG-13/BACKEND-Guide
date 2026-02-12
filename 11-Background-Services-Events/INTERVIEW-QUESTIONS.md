# Background Services & Events — Interview Questions

## Background Services

**Q: What is the difference between IHostedService and BackgroundService?**
> `IHostedService` has `StartAsync` and `StopAsync` — for short startup/shutdown tasks. `BackgroundService` extends it with `ExecuteAsync` for long-running loops. Use `BackgroundService` for continuous work (queue processing, polling). Both are registered as Singletons.

**Q: How do you use Scoped services (like DbContext) in a BackgroundService?**
> Background services are Singleton, so you can't inject Scoped services directly. Inject `IServiceScopeFactory`, create a scope per iteration: `using var scope = _scopeFactory.CreateScope(); var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();`. Dispose the scope after each cycle.

**Q: What happens if ExecuteAsync throws an exception?**
> In .NET 6+, an unhandled exception in `ExecuteAsync` stops the entire host by default. Wrap the loop body in try-catch, log errors, and continue. Configure `HostOptions.BackgroundServiceExceptionBehavior` to control this behavior.

## Producer-Consumer

**Q: What is the Channel<T> class and when would you use it?**
> `Channel<T>` is a thread-safe producer-consumer queue. Producers write messages (`Writer.WriteAsync`), consumers read them (`Reader.ReadAllAsync`). Use for: decoupling API responses from heavy processing (email sending, file processing). Bounded channels provide backpressure.

**Q: What is backpressure?**
> When the consumer can't keep up with the producer. A bounded channel (`CreateBounded<T>(capacity)`) blocks producers when full, preventing memory overflow. The producer slows down to match the consumer's processing speed.

## Events

**Q: What is the difference between events and delegates in C#?**
> A delegate is a type-safe function pointer — it can be invoked by anyone who holds a reference. An event is a delegate wrapper that restricts access: only the declaring class can invoke (raise) it, external code can only subscribe/unsubscribe. Events prevent external code from clearing all subscribers or invoking directly.

**Q: What are Domain Events and how do they differ from Integration Events?**
> Domain events are in-process notifications within a single service (MediatR `INotification`). Integration events cross service boundaries via a message broker (RabbitMQ, Azure Service Bus). Domain events are synchronous within a transaction. Integration events are asynchronous and eventually consistent.

**Q: How do you prevent memory leaks with events?**
> Always unsubscribe from events when the subscriber is disposed: `publisher.Event -= handler`. Use weak event patterns for long-lived publishers. In ASP.NET Core, prefer MediatR notifications (DI manages lifetimes) over manual event subscriptions.

## Scheduling

**Q: What are the options for scheduling tasks in ASP.NET Core?**
> **Timer-based**: `BackgroundService` with `Task.Delay` (simple, built-in). **Hangfire**: persistent job queue with dashboard, retries, CRON expressions (needs database). **Quartz.NET**: enterprise scheduler with complex scheduling. For simple periodic tasks, `BackgroundService` is sufficient.

**Q: What is the difference between Hangfire and a BackgroundService with a timer?**
> `BackgroundService` with timer: simple, in-memory, lost on restart, no retry, no dashboard. Hangfire: persisted to database, survives restarts, automatic retries, web dashboard, CRON scheduling, fire-and-forget jobs. Use Hangfire when jobs must not be lost.

## Webhooks

**Q: How do you verify a webhook is authentic?**
> The sender signs the payload with a shared secret using HMAC-SHA256. Your server recomputes the signature from the received payload and secret, then compares it to the signature header. Use `CryptographicOperations.FixedTimeEquals` for timing-safe comparison to prevent timing attacks.

**Q: Why should webhook endpoints return 200 immediately?**
> Webhook senders have timeouts (5-30 seconds). If you process before responding, you risk timeout → the sender retries → duplicate processing. Best practice: acknowledge receipt (200), queue the work, process asynchronously in a background service.

## Email

**Q: How should you handle email sending in a web API?**
> Never send emails synchronously in a request. Queue emails via `Channel<T>` or a message broker, process in a background service. This keeps API responses fast, handles failures with retries, and prevents email service downtime from affecting your API.
