---
title: "An event store append in one round trip, on SQL Server and PostgreSQL"
kicker: "C# and data / SQL Server and PostgreSQL"
description: "A load test of an event-sourced ledger stopped at about 60 transfers a second. Every statement ran in under a millisecond; the time went in network round trips made while holding the append lock. How the append became one T-SQL batch with OPENJSON on SQL Server and one NpgsqlBatch on PostgreSQL, and what it did to throughput."
repo: ledger-core
image: /assets/cards/one-round-trip-under-the-append-lock.png
---

The transfers load test in [ledger-core](https://github.com/softvasco/ledger-core) stopped at about 60 transfers a second on SQL Server. With one client it did 26 a second, with 8 it did 59, and with 32 it still did 59 while the median went from 38 ms to 512 ms. More clients only made the queue longer.

A queue that doesn't care how many clients there are usually means one lock. ledger-core has one on purpose: every append to the event store takes a single application lock, on both engines. Positions in the global log come from an identity column, and identity values are handed out at insert, not at commit, so two appends running side by side can commit out of order and a reader following the log by position can skip an event for good. I wrote up [that problem](https://softvasco.github.io/2026/10/event-store-append-order/) when I built the PostgreSQL store. The lock makes appends run one at a time across all streams, and I accepted that as the price.

What I hadn't checked was how long each append held it.

## Where the time went

I ran 200 transfers with one client and then read `sys.dm_exec_query_stats`. Every statement averaged under 1 ms on the server. The slowest, reading an account's events after its snapshot, was 0.78 ms.

So the time wasn't in SQL Server. A `select 1` from the API to SQL Server in Docker on the same laptop takes 0.71 ms, and a transfer made about 40 round trips. A transfer appends five times (requested, the withdrawal, source debited, the deposit, completed), and each append made five round trips:

1. begin the transaction
2. `sp_getapplock`
3. read the stream's current version
4. insert the events
5. commit

The lock is taken in step 2 and released at commit, so four of those round trips happened while holding it. That is about 3 ms of mostly network time per append, 15 ms per transfer, and a ceiling of roughly 65 transfers a second. The measured 59 to 61 sits right under it.

The statements weren't slow, the lock was just held while packets crossed the network. On a laptop with Docker that's 0.7 ms a trip. Against a database in another availability zone it would be several times that, and the ceiling would drop the same way.

## SQL Server: one batch with OPENJSON

The fix is to send the whole append as one T-SQL batch. The lock, the version check, the insert and the commit all run on the server, and the client waits once.

```csharp
// one round trip, so the append lock is never held while a packet crosses the network
private const string AppendBatch =
    """
    set nocount on;
    set xact_abort on;
    begin transaction;

    -- IDENTITY hands out positions at insert, not at commit, so appends go one at a time
    declare @lock int;
    exec @lock = sp_getapplock @Resource = @resource, @LockMode = 'Exclusive', @LockOwner = 'Transaction', @LockTimeout = -1;
    if @lock < 0
        throw 51000, 'sp_getapplock refused the append lock.', 1;

    declare @actual bigint =
        (select isnull(max(version), 0) from dbo.events where stream_category = @category and stream_id = @id);
    if @actual <> @expected
    begin
        rollback transaction;
        select @actual;
        return;
    end

    -- only insert ... select ... order by promises identity values in that order
    insert into dbo.events (stream_category, stream_id, version, event_type, data)
    select @category, @id, version, event_type, data
    from openjson(@events) with (version bigint, event_type nvarchar(200) '$.type', data nvarchar(max))
    order by version;

    commit transaction;
    select @actual;
    """;
```

A few details matter here.

The events go in as one `nvarchar(max)` parameter holding a JSON array, and `OPENJSON ... WITH` turns it back into rows. A table-valued parameter would also work, but it needs a user-defined table type in the schema and a `DataTable` or `SqlDataRecord` on the client. The JSON parameter needs neither, and the event data is JSON already.

`set xact_abort on` means any error rolls the transaction back and ends the batch, so a failed insert can't leave the lock held on a pooled connection.

The batch returns the version it found whether or not the append went through. If it doesn't match what the caller expected, the C# side throws `ConcurrencyConflictException` with both numbers, and nothing else needs a query.

The `order by version` on the insert is not decoration. SQL Server only guarantees that identity values follow an order for `insert ... select ... order by`, and positions inside one append have to follow the versions.

## PostgreSQL: one NpgsqlBatch, no explicit transaction

PostgreSQL had the same shape: begin, `pg_advisory_xact_lock`, version check, inserts, commit. Npgsql has `NpgsqlBatch`, which sends several statements in one round trip. Without an explicit transaction, PostgreSQL runs the batch as one implicit transaction, and an error in any statement rolls the whole batch back.

```csharp
// one batch is one implicit transaction in one round trip, so the lock never waits on the network
await using var batch = new NpgsqlBatch(connection);
var lockCommand = new NpgsqlBatchCommand("select pg_advisory_xact_lock(@key)");
lockCommand.Parameters.AddWithValue("key", AppendLockKey);
batch.BatchCommands.Add(lockCommand);
batch.BatchCommands.Add(StreamCommand(
    "select coalesce(max(version), 0) from events where stream_category = @category and stream_id = @id",
    stream));
var version = expectedVersion;
foreach (var @event in serialized)
{
    batch.BatchCommands.Add(InsertCommand(stream, ++version, @event));
}
```

There is a catch. A batch can't branch: the inserts run whatever the version check returned. On SQL Server the `if` stops the batch before inserting. Here, each insert carries its own guard instead:

```sql
insert into events (stream_category, stream_id, version, event_type, data)
select @category, @id, @version, @type, @data
where (select coalesce(max(version), 0) from events
       where stream_category = @category and stream_id = @id) = @version - 1
```

*Update, 19 December: this is wrong for appends of more than one event. A stale append of two events could still write the second one. [The follow-up](https://softvasco.github.io/2026/12/a-conflict-that-still-wrote-an-event/) has the bug and the fix.*

If the stream has moved on, every insert writes nothing, the client reads the version from the second result, sees it doesn't match and throws the same conflict exception. If the stream was where the caller expected, each insert finds the one before it and writes.

The client reads every result set to the end. Otherwise an error in the third insert surfaces when the reader is disposed, not inside the `try` that turns it into a domain exception.

## What changed

The SQL Server transfers load test, before and after, back to back on a fresh database on 2026-12-09:

| Clients | Before: transfers/s | Before: p50 | After: transfers/s | After: p50 |
|---:|---:|---:|---:|---:|
| 1 | 26 | 37.87 ms | 37 | 26.17 ms |
| 8 | 59 | 127.63 ms | 124 | 60.20 ms |
| 32 | 59 | 511.86 ms | 135 | 228.31 ms |

The ceiling more than doubled, from about 300 appends a second to at least 675. In the BenchmarkDotNet runs, one PostgreSQL append went from 2.017 ms to 0.844 ms. Ten events in one PostgreSQL append stayed at about 2.9 ms, so with ten inserts the inserts themselves cost more than the round trips did.

The lock is still there, and appends still run one at a time. The difference is that it's held only while the database works. A transfer still makes about 20 round trips outside the lock (loading three accounts, the idempotency key, the read model), and those affect latency but not the ceiling.

The thing I'd check first next time is the round-trip count under any lock, before looking at query plans. Here, query plans would have shown nothing, because there was nothing wrong with the queries.

The code is in `SqlServerEventStore.cs` and `PostgresEventStore.cs` in [ledger-core](https://github.com/softvasco/ledger-core), and the numbers and how to run them are in [docs/performance.md](https://github.com/softvasco/ledger-core/blob/main/docs/performance.md).
