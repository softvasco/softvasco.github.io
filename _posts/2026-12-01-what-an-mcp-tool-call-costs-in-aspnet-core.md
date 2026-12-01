---
title: "What an MCP tool call costs in ASP.NET Core, next to a plain HTTP call"
kicker: "AI and .NET APIs / performance"
description: "A load test that calls the same endpoint as a plain GET and as an MCP tool, from 1 to 64 concurrent clients: about 0.35 ms more per call with one client, 64 to 80% of the plain throughput under load, and why the warm-up count changed the answer."
repo: mcp-kit
image: /assets/cards/what-an-mcp-tool-call-costs-in-aspnet-core.png
---

[mcp-kit](https://github.com/softvasco/mcp-kit) turns minimal API endpoints into MCP tools. When an agent calls a tool, the endpoint runs inside the same process: McpKit builds a `DefaultHttpContext` in memory, fills in the route values, query or JSON body from the tool arguments, and calls the endpoint's own `RequestDelegate`. There's no second HTTP request.

The obvious question is what that costs on top of calling the endpoint directly. I had a guess but no number, so I wrote a load test.

## What the test compares

Both paths hit the same endpoint, `GET /accounts/{id}`, against the same in-memory read model in the ledger sample. The plain path is an `HttpClient` doing the GET. The tool path is the official MCP C# SDK client calling `get_account` over streamable HTTP, which means a JSON-RPC POST, the response written as an SSE event, binding the arguments, and wrapping the endpoint's JSON as tool output.

Each simulated client gets its own MCP session, the way separate agents would connect, and makes its calls one after another:

```csharp
// one MCP session per client, the way separate agents would connect
var sessions = new List<IAsyncDisposable>();
var mcp = await Run(clients, options, async () =>
{
    var client = await McpTestClient.ConnectAsync(new HttpClient { BaseAddress = options.Url });
    lock (sessions)
    {
        sessions.Add(client);
    }

    return async () => await client.CallToolForJsonAsync("get_account", arguments);
});
```

`Run` connects every client first, does the warm-up calls, then starts the clock and times each call with `Stopwatch.GetTimestamp`:

```csharp
var total = Stopwatch.StartNew();
var latencies = await Task.WhenAll(calls.Select(async call =>
{
    var own = new double[options.Calls];
    for (var i = 0; i < options.Calls; i++)
    {
        var start = Stopwatch.GetTimestamp();
        await call();
        own[i] = Stopwatch.GetElapsedTime(start).TotalMilliseconds;
    }

    return own;
}));
total.Stop();
```

All the latencies go into one sorted array for the percentiles, and calls per second is the total count over the wall-clock time. I didn't use BenchmarkDotNet here: it's built for measuring a method, and what I wanted was many clients hitting a running server at once.

## The numbers

.NET 10, Release build, stateless MCP server (McpKit's default), on an AMD Ryzen 7 7840HS with 16 logical cores. Client and server ran on the same machine over loopback. 2000 calls per client after 200 warm-up calls each.

| Clients | Path | Calls/s | p50 ms | p95 ms | p99 ms |
|---:|---|---:|---:|---:|---:|
| 1 | HTTP GET | 7233 | 0.13 | 0.18 | 0.21 |
| 1 | MCP get_account | 2025 | 0.48 | 0.57 | 0.64 |
| 8 | HTTP GET | 16985 | 0.43 | 0.94 | 1.23 |
| 8 | MCP get_account | 13669 | 0.57 | 0.72 | 1.61 |
| 32 | HTTP GET | 16232 | 1.82 | 3.54 | 4.62 |
| 32 | MCP get_account | 10452 | 2.86 | 4.84 | 6.40 |
| 64 | HTTP GET | 14666 | 4.11 | 6.77 | 8.69 |
| 64 | MCP get_account | 11024 | 5.73 | 8.27 | 9.74 |

With one client a tool call takes about 0.35 ms more than the plain GET at the median. In relative terms that looks bad: the tool path does 28% of the plain calls per second. But the plain call here is almost free, because the endpoint reads a dictionary. Any real endpoint that touches a database will spend more than 0.35 ms on the query alone.

And for an agent the comparison that matters is with the model. A model takes hundreds of milliseconds, often seconds, to decide on its next tool call. A third of a millisecond doesn't show up next to that.

From 8 clients on, the tool path does between 64 and 80% of the plain throughput. Past 8 clients neither path gets faster. That isn't a limit of the host: the load generator runs on the same 16 cores as the server, so those rows show where this one laptop runs out.

## Where the time goes

I didn't profile it call by call, so this is from reading the code, not from a trace. The extra work on the tool path is:

- a POST with a JSON-RPC envelope instead of a GET with nothing in the body
- the SDK parsing the request and finding the tool
- McpKit building the request from the arguments (route values here, a JSON body for a POST)
- the authorization check McpKit runs itself, since an in-process call skips the middleware of a real request
- the endpoint writing into a `MemoryStream`, which then gets copied into the tool result
- the response going back as a server-sent event

None of these is expensive on its own. Together, on an endpoint that does nothing, they make the call almost four times slower at the median.

## Warm-up changed the answer

My first runs used 50 warm-up calls. The single-client MCP median came out at about 1 ms, twice what's in the table. With 200 warm-up calls it was 0.48 ms.

The tool path has more code to JIT compile than a plain GET (the SDK's JSON-RPC handling, the argument binding, the SSE writer), and 50 calls weren't enough to get through tiered compilation. If you measure something like this, run enough warm-up that the number stops moving, and check by running it twice with different warm-up counts. Even with that, the runs moved by 10 to 20% from one to the next, so I wouldn't read anything into a difference smaller than that.

## What I haven't measured

- A real database behind the endpoint. With the read model in memory, the table shows McpKit's overhead at its largest share of a call. With SQL Server or PostgreSQL behind it, the gap in calls per second should shrink a lot, but I haven't run it yet.
- Stateful sessions. Resource subscriptions need `Stateless = false`, and that keeps per-session state on the server.
- Client and server on separate machines, which is the only way to find where the server itself tops out.

The load test, the table and the chart are in [docs/performance.md](https://github.com/softvasco/mcp-kit/blob/main/docs/performance.md), and the runner is in [benchmarks/McpKit.LoadTest](https://github.com/softvasco/mcp-kit/tree/main/benchmarks/McpKit.LoadTest). If you run an MCP server in production, I'd like to know what share of a tool call is the transport for you once a real database sits behind it.
