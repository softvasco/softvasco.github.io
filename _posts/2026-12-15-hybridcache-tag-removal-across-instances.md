---
title: "HybridCache tag removal doesn't reach the other instances"
kicker: "AI and .NET APIs / Caching"
description: "With two API instances on one Redis, RemoveByTagAsync on one left the other serving the old value, even after its memory copy expired. Why that happens inside HybridCache, the two tests that pin it, and the tag generation mcp-kit puts in the cache key instead."
repo: mcp-kit
image: /assets/cards/hybridcache-tag-removal-across-instances.png
---

I added an opt-in cache for read tools to [mcp-kit](https://github.com/softvasco/mcp-kit) last week. Agents repeat reads: a model checks a balance, then a statement, then the balance again before it answers, and the API runs the same query twice in a few seconds. So a GET endpoint exposed as a tool can now say it is fine to cache for a while, and a write tool can say which cached reads it makes stale:

```csharp
app.MapGet("/accounts/{id}/balance", GetBalance)
    .AsMcpTool()
    .WithMcpCache(TimeSpan.FromSeconds(30), "account:{id}");

app.MapPost("/accounts/{id}/deposits", Deposit)
    .AsMcpWriteTool()
    .InvalidatesMcpCache("account:{id}");
```

The cache is `HybridCache` from Microsoft.Extensions.Caching.Hybrid. It keeps a memory copy, plus a copy in whatever `IDistributedCache` the host registers, and since .NET 9 it has tags: store an entry with `tags: ["account:42"]`, call `RemoveByTagAsync("account:42")`, and the entry is gone. That looked like exactly what the write tool needed. With one instance it was.

## Two instances, one Redis

I wrote the test I cared about before trusting it: two API instances behind one Redis, the way the API runs once it is scaled out. Instance B reads the balance and caches it. Instance A takes a deposit and removes the tag. Instance B reads the balance again.

B still answered with the old balance.

Part of that is documented. The memory copy lives in each process, and the docs say removing a tag doesn't touch the memory cache on other servers. So I set a short `LocalCacheExpiration`, waited for B's memory copy to go, and read again. Still the old balance. B now went to Redis, found the entry, and accepted it, even though A had removed that tag after the entry was written.

The strange part came next. A third instance, started after the removal, read the same key from the same Redis and got the new value. Same key, same Redis, two answers, depending on when the process started.

## What HybridCache does with a removed tag

Tag removal in HybridCache doesn't delete entries. It records a time: "anything tagged `account:42` written before this moment is invalid". Each instance keeps those times in memory, and when an entry comes back from Redis it compares the entry's write time against the removal times of its tags.

The catch is in how an instance learns those times. Reading the HybridCache source (10.11), an instance fetches a tag's removal time from Redis the first time it meets that tag, caches it locally, and doesn't fetch it again. A removal done in this process updates the local copy. A removal done on another instance is written to Redis, but an instance that already met the tag never goes back to look.

So:

- B met `account:42` when it first read the balance. It holds "never removed" for that tag.
- A removes the tag and writes the new removal time to Redis.
- B's memory copy expires, B reads the entry from Redis, checks it against its own idea of the tag, sees nothing wrong, and serves it.
- A fresh instance meets the tag for the first time after the removal, fetches the new removal time, and rejects the entry.

B keeps serving the old value until the Redis entry itself expires. With a 30 second expiry that is annoying. With the five minute default it means an agent tells the user their deposit isn't there.

There is an open issue for it, [dotnet/extensions#7411](https://github.com/dotnet/extensions/issues/7411).

## Pinning it in tests

I didn't want to build on behaviour I had only read about, so mcp-kit has two tests against a real Redis in Testcontainers that pin what HybridCache does today:

```csharp
[Fact]
public async Task An_instance_that_saw_the_tag_before_keeps_serving_the_invalidated_redis_entry()
{
    await using var first = Instance();
    await using var second = Instance();
    await Read(second, "old");
    await StoredInRedis(second);

    await Cache(first).RemoveByTagAsync(_tag, Token);
    await Task.Delay(LocalExpiry * 2, Token);
    await using var fresh = Instance();

    Assert.Equal("old", await Read(second, "new"));
    Assert.Equal("new", await Read(fresh, "new"));
}
```

`Read` calls `GetOrCreateAsync` with a factory that returns its second argument, so "old" means the cached entry was served and "new" means the factory ran. `LocalExpiry` is one second.

`StoredInRedis` is there because `GetOrCreateAsync` hands the value back before its Redis write has finished. Without the wait the test sometimes removed the tag before the entry existed in Redis and passed for the wrong reason.

These tests assert the bug. When HybridCache fixes it, they fail, and that is the signal to look at whether the workaround below can go.

## A generation per tag, in the key

The fix I went with doesn't rely on HybridCache telling instances about removals at all. When a distributed cache is registered, each tag also gets a generation in Redis, under `mcpkit:tag:<tag>`. The generation is part of the cache key. A write replaces it with a new value.

```csharp
public async ValueTask<string> GenerationAsync(IReadOnlyList<string> tags, CancellationToken cancellationToken)
{
    if (_shared is null || tags.Count == 0)
    {
        return string.Empty;
    }

    var generations = new string[tags.Count];
    for (var i = 0; i < tags.Count; i++)
    {
        generations[i] = await _shared.GetStringAsync(Prefix + tags[i], cancellationToken) ?? "0";
    }

    return ":" + string.Join(',', generations);
}

public async ValueTask InvalidateAsync(IEnumerable<string> tags, CancellationToken cancellationToken)
{
    foreach (var tag in tags)
    {
        await hybrid.RemoveByTagAsync(tag, cancellationToken);
        if (_shared is not null)
        {
            await _shared.SetStringAsync(Prefix + tag, Guid.NewGuid().ToString("N"), cancellationToken);
        }
    }
}
```

The read tool builds its key from the tool name, the caller, a hash of the arguments, and that generation suffix. Every instance reads the generation on every call. After a write on A, B's next call reads a new generation, builds a key nobody has used yet, misses, and runs the endpoint. The old entry is still in memory and in Redis, but nothing asks for it again, and it expires on its own.

That also means the memory copy can stay on. I didn't have to choose between a fast cache and a correct one.

`RemoveByTagAsync` stays in the write path. On a single instance with no distributed cache, `_shared` is null, the generation is empty, and tag removal works as documented.

## What it costs

The generation is one small GET per tag on every cached call, even when the entry itself comes from memory. I measured it with the load test against the ledger sample, 2000 calls per client after 200 warm-up calls, Redis 7.4 in Docker on the same machine:

| Clients | Cache | Calls/s | p50 ms | p99 ms |
|---:|---|---:|---:|---:|
| 1 | none | 804 | 1.15 | 3.63 |
| 1 | memory | 882 | 1.10 | 2.01 |
| 1 | Redis | 596 | 1.61 | 3.05 |
| 8 | none | 7691 | 0.96 | 3.07 |
| 8 | memory | 7856 | 0.96 | 2.26 |
| 8 | Redis | 5794 | 1.28 | 2.79 |

With Redis a call is about 0.4 to 0.5 ms slower at the median. The sample's read model is in memory, so the endpoint costs almost nothing and caching it can only lose. That's the point of the table: the cache pays off for reads that cost more than half a millisecond, which is any real database query or downstream API, and for an in-memory read you leave it off.

The generation keys have no expiry. They're a few bytes each, one per tag value that was ever written to, and I'd rather have that than a key expiring and a stale entry coming back with generation "0".

## What it doesn't cover

Invalidation only follows writes that go through MCP tools. If the HTTP API or a batch job changes the balance, the cache finds out when the entry expires. So the expiry on `WithMcpCache` is the real bound on staleness, and the tags only make it shorter for changes the agent made itself. I keep expiries short for anything that changes outside the agent.

The code, the tests and the numbers are in [mcp-kit](https://github.com/softvasco/mcp-kit): `ToolCacheTags.cs`, `HybridCacheAcrossInstancesTests.cs`, ADR 0018 and `docs/performance.md`.
