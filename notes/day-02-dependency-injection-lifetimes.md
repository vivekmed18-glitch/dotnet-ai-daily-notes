# Day 2 — Dependency Injection Lifetimes in ASP.NET Core

## What

ASP.NET Core's built-in dependency injection container supports three service lifetimes:

| Lifetime | Created | Typical use |
| --- | --- | --- |
| **Transient** | Every time the service is requested | Lightweight, stateless services |
| **Scoped** | Once per scope — in a web app, once per HTTP request | Services tied to one request, such as an EF Core `DbContext` |
| **Singleton** | Once for the lifetime of the application | Stateless, thread-safe services and shared configuration |

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddTransient<IEmailSender, EmailSender>();
builder.Services.AddScoped<IOrderRepository, OrderRepository>();
builder.Services.AddSingleton<IClock, SystemClock>();
```

## Why it matters

Choosing the wrong lifetime causes bugs that are hard to spot in a quick code review:

- A **singleton must be thread-safe**, because every request shares the same instance. Mutable state in a singleton is shared state across all users.
- A **scoped** service holds per-request state. Registering something request-specific as a singleton can leak one user's data into another user's request.
- A **transient** service is recreated on every resolution, so it should stay cheap to construct — no expensive setup in its constructor.

## The captive dependency trap

A longer-lived service must never capture a shorter-lived one. If a singleton depends on a scoped service, the scoped instance is effectively promoted to a singleton — it is created once and reused for every request:

```csharp
// OrderCache is a singleton, but it captures the scoped IOrderRepository.
// The repository (and its DbContext) now lives for the whole app lifetime.
public sealed class OrderCache(IOrderRepository repository)
{
    // ...
}
```

ASP.NET Core's scope validation (enabled by default in the Development environment) throws at startup/resolution time when a scoped service is resolved from the root provider, which catches many of these mistakes early. It is a safety net, not a substitute for choosing lifetimes deliberately.

## Takeaway

Match the lifetime to the state: no state and cheap to build → transient; state for one request → scoped; shared, immutable or thread-safe state → singleton. And never let a longer-lived service depend on a shorter-lived one.
