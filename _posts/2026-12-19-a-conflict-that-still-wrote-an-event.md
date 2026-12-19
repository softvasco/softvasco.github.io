---
title: "A concurrency conflict that still wrote an event"
kicker: "C# and data / PostgreSQL"
description: "The one-round-trip PostgreSQL append in ledger-core guarded each insert on its own. An append of two events with a stale version threw a conflict and still committed the second event. How it slipped past the tests, the single statement that replaced it, and how the outbox insert now hangs off the events insert."
repo: ledger-core
image: /assets/cards/a-conflict-that-still-wrote-an-event.png
---

A week ago I wrote about making the event store append in [ledger-core](https://github.com/softvasco/ledger-core) [one round trip](https://softvasco.github.io/2026/12/one-round-trip-under-the-append-lock/). On PostgreSQL that meant one `NpgsqlBatch` with no explicit transaction: take the advisory lock, read the stream version, run one guarded insert per event. I said that if the stream had moved on, every insert writes nothing. That was wrong for appends with more than one event, and the batch would commit an event behind a concurrency conflict.

I found it this week while putting outbox messages into the same append.

## What the old batch did

Each event got its own insert, guarded by the version right before it:

```sql
insert into events (stream_category, stream_id, version, event_type, data)
select @category, @id, @version, @type, @data
where (select coalesce(max(version), 0) from events
       where stream_category = @category and stream_id = @id) = @version - 1
```

For one event, that is the whole check. For two, it is two checks, and they don't ask the same question. The first asks "is the stream at the expected version?". The second asks "is the stream one behind my second event?", and that is true in two cases: the first insert just ran, or someone else already wrote version 1.

Take a stream that already has one event, and a caller that read it before that event and expects version 0:

| Statement | Guard | Stream max | Result |
|---|---|---:|---|
| insert version 1 | max = 0 | 1 | nothing |
| insert version 2 | max = 1 | 1 | writes version 2 |

The client then reads the version from the second result, sees 1 where it expected 0 and throws `ConcurrencyConflictException`. The caller sees a conflict and retries. But nothing raised an error inside the batch, so the implicit transaction committed, with version 2 in it: the second half of a stale decision, appended after an event the caller never saw.

I checked it against a plain PostgreSQL 18 container with the old statements copied in. After the two inserts the stream holds version 1 (the real one) and version 2 (the stale one).

## Why the tests didn't catch it

The contract tests had a stale append, but with one event. The concurrency test races ten appends of one event each. Both pass with per-insert guards, because with a single event the guard is the full check. The missing case was the one that needs a second statement to see a different state than the first: a stale append of several events. That test is now in the contract that every store runs, the in-memory one included:

```csharp
[Fact]
public async Task A_stale_append_of_several_events_writes_none_of_them()
{
    var stream = NewStream();
    await _store.AppendAsync(stream, 0, Events(1), Token);

    await Assert.ThrowsAsync<ConcurrencyConflictException>(() => _store.AppendAsync(stream, 0, Events(2, 3), Token));

    Assert.Equal([1], (await ReadStream(stream)).Select(Number));
}
```

SQL Server never had the problem. Its batch is T-SQL, so it reads the version once into a variable and an `if` rolls back and returns before any insert. PostgreSQL batches can't branch, which is why the guards were there in the first place.

## One insert, one check

The fix is to stop sending one statement per event. All events go in as two arrays, and one `insert ... select` checks the version once for the whole set:

```csharp
// checked once for the whole append, and order by hands out positions in version order
private const string InsertEvents =
    """
    insert into events (stream_category, stream_id, version, event_type, data)
    select @category, @id, @expected + e.n, e.event_type, e.data::jsonb
    from unnest(@types, @data) with ordinality as e(event_type, data, n)
    where (select coalesce(max(version), 0) from events
           where stream_category = @category and stream_id = @id) = @expected
    order by e.n
    returning version
    """;
```

`with ordinality` numbers the rows, so version is `@expected + n` and the guard compares against `@expected` itself, not against a moving target. The subquery is evaluated once for the statement and every row sees the same snapshot, so either all events go in or none do. The `order by` matters too: positions in the global log come from an identity column, and I want them handed out in version order.

It also sends fewer statements. Ten events used to be ten inserts in the batch, and now they're one.

## Hanging the outbox on the events

The outbox is why I was in this code at all. ledger-core now saves integration events (account opened, transfer completed, transfer failed) for other services, and they go into [outbox-kit](https://github.com/softvasco/outbox-kit)'s `outbox_messages` table in the same transaction as the events that raise them. A relay sends them to Service Bus later.

The batch commits even on a conflict, as above. So the messages can't be a separate statement after the events, or a conflict would leave messages for events that were never written. They have to depend on the events insert. A data-modifying CTE does that in one statement:

```sql
with appended as (
    insert into events (...) select ... where (...) = @expected order by e.n returning version
)
insert into outbox_messages (id, type, payload, created_at, ordering_key, trace_parent)
select m.id, m.type, m.payload, m.created_at, @ordering_key, m.trace_parent
from unnest(@message_ids, @message_types, @payloads, @created_at, @trace_parents)
    as m(id, type, payload, created_at, trace_parent)
where exists (select 1 from appended)
```

If the version check fails, `appended` is empty and the outbox insert writes nothing. If it passes, both inserts are part of the same statement and the same commit. In the same container, a stale append of two events with two messages leaves the stream at one event and the outbox empty. There's a test for that on both engines, `A_conflicting_append_saves_no_message`.

On SQL Server the outbox insert is just one more `insert ... select from openjson(@messages)` after the events, before `commit transaction`. The `if` that returns early on a stale version already covers it.

The stream id is the ordering key, so a consumer gets one transfer's messages in the order they happened.

## What I changed in the earlier post

The numbers in the earlier post still hold: the round trip count was the problem and the batch fixed it. The PostgreSQL code in it had this bug, so I added a note there pointing here.

The two changes are separate commits in [PR #181](https://github.com/softvasco/ledger-core/pull/181), the fix first. The code is in `PostgresEventStore.cs` and `SqlServerEventStore.cs`, and the contract tests in `EventStoreContract.cs`.
