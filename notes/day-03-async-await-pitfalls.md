# Day 3 — Async/Await in C#: Don't Block, Don't Fire-and-Forget

## What

`async`/`await` in C# is about freeing the calling thread while waiting on I/O — a database query, an HTTP call, a file read — not about making code run in parallel. When an `await`ed operation isn't finished yet, the method returns an incomplete `Task` to its caller and the thread goes back to the pool to do other work. When the operation completes, the rest of the method resumes, usually on a thread-pool thread in ASP.NET Core (which has no synchronization context to return to).

```csharp
public async Task<Order?> GetOrderAsync(int id, CancellationToken ct)
{
    return await _db.Orders.AsNoTracking().FirstOrDefaultAsync(o => o.Id == id, ct);
}
```

## Why it matters

**1. Blocking on async code.** `.Result`, `.Wait()`, and `.GetAwaiter().GetResult()` park a thread-pool thread until the task finishes. Under load that starves the thread pool.

```csharp
var order = GetOrderAsync(id, ct).Result; // Bad
var order2 = await GetOrderAsync(id, ct); // Good
```

**2. Fire-and-forget with `async void`.** Can't be awaited, exceptions can crash process. Outside event handlers, return `Task`. Background work belongs in hosted service/queue.

## A few senior-level details

- Pass `CancellationToken` through to EF Core, `HttpClient`, etc.
- `ConfigureAwait(false)` matters in library code under synchronization context; in ASP.NET Core changes little.
- Don't wrap synchronous work in `Task.Run` in a web app.
- Return Task directly when nothing to await, keep async/await for try/catch/using/logging.

## Takeaway

Async is a thread-economy tool: await I/O instead of blocking, keep async all the way up, return Task not async void, thread cancellation through.
