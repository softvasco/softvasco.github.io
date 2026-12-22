---
title: "Version 7 GUIDs don't keep order inside a millisecond"
kicker: "C# and messaging / SQL Server and PostgreSQL"
description: "outbox-kit sent messages for one key in the order of created_at, then id. The ids are version 7 GUIDs, so I treated the tie-break as creation order. Inside one millisecond it is random, and on SQL Server it is random anyway. What I measured on both databases, and the fix in the message factory."
repo: outbox-kit
image: /assets/cards/version-7-guids-in-the-same-millisecond.png
---

[outbox-kit](https://github.com/softvasco/outbox-kit) promises that messages with the same ordering key go out in the order they were saved. The relay's claim query does that with `order by created_at, id`, and by skipping a message while an older one for its key is still pending. The id is a version 7 GUID from `Guid.CreateVersion7`. Those sort by time, so I took the id as a safe tie-break for two messages with the same `created_at`.

It isn't one. A version 7 GUID starts with 48 bits of Unix time in milliseconds. After that, apart from the version and variant bits, .NET fills it with random data. Two ids from the same millisecond sort in random order, and two messages with equal timestamps are always in the same millisecond. The tie-break was a coin toss exactly when it was needed.

## What the databases do with it

I made 30 ids from one timestamp, saved them with that timestamp in PostgreSQL 18 and SQL Server 2022, read them back with `order by created_at, id`, and counted how many of the 29 neighbouring pairs came back in the wrong order. The first case is six runs, the other two are there for comparison:

| Case | PostgreSQL | SQL Server |
|---|---:|---:|
| 30 rows, same timestamp | 13 to 16 of 29 | 13 to 17 of 29 |
| 30 rows, timestamps 1 µs apart | 0 | 0 |
| 30 ids 1 ms apart, `order by id` only | 0 | 14 of 29 |

The first row is the coin toss. The last one is a separate problem: SQL Server compares a `uniqueidentifier` starting from its last six bytes, and in a version 7 GUID those are random. So on SQL Server the id doesn't give creation order at any distance, not even with a millisecond between the rows.

## How often two messages share a timestamp

With a real clock it's less common, but it depends on the database too. `DateTimeOffset` counts in ticks of 100 ns. SQL Server's `datetimeoffset(7)` keeps all of them. PostgreSQL's `timestamptz` keeps microseconds, so readings that were different in C# can be equal once they're saved.

I took 1,000 readings of `DateTimeOffset.UtcNow` in a loop, serialising a small object to JSON between them, which is roughly what creating an outbox message does. Of three runs on my laptop, two had no swaps in PostgreSQL. The third had 86. SQL Server had none in all three.

That is the kind of bug that shows up as one consumer complaining, once, that `OrderPaid` came before `OrderPlaced`. In outbox-kit the burst is the normal case, too: an aggregate that raises three events in one call creates three messages one after the other, for the same key.

## The test that fails every time

I didn't want a test that depends on how fast the machine is. A frozen clock gives every message the same reading:

```csharp
// a frozen clock is the worst case of a burst inside one append: every message gets the same reading
var factory = new OutboxMessageFactory(
    new MessageTypeRegistry([MessageTypeRegistration.For<string>("orders.placed")]),
    new JsonMessageSerializer(),
    new FakeTimeProvider(Now));
var created = Enumerable.Range(0, 30).Select(i => factory.Create($"step {i}", "order-1")).ToList();
```

The test saves all thirty, claims and marks them dispatched until nothing is left, and compares the order. It's in the contract that both database stores run, and it failed on both.

## The fix is in the clock reading

I could have added a sequence column. That means a schema change for everyone already using the table, and an identity column on a table written from several transactions has its own ordering problem, because numbers are handed out at insert and not at commit.

The message factory is simpler. It already reads the clock, so it now makes sure it never gives the same time twice:

```csharp
private DateTimeOffset NextCreatedAt()
{
    var now = _timeProvider.GetUtcNow();
    var reading = now.AddTicks(-(now.Ticks % TimeSpan.TicksPerMicrosecond));
    lock (_gate)
    {
        _lastCreatedAt = reading > _lastCreatedAt ? reading : _lastCreatedAt.AddTicks(TimeSpan.TicksPerMicrosecond);
        return _lastCreatedAt;
    }
}
```

It cuts the reading to whole microseconds first, because that's what PostgreSQL will keep. If I bumped by one tick instead, two messages could still be equal after the save. If the clock reads the same, or goes back after a time sync, the next message gets one microsecond more than the last. The claim query didn't change.

In a burst `created_at` can run ahead of the real time by a microsecond per message. For a column that is only used to order and to measure how long a message waited, I'm fine with that.

## What it doesn't cover

The order holds per factory, so the factory has to be a singleton. Two instances of a service writing to the same key in the same microsecond still have no order between them. If that matters, the writes to that key have to be serialised somewhere else, usually by the aggregate's own version check.

If you're on PostgreSQL 18 and let the database make the ids, its `uuidv7()` puts a finer timestamp after the milliseconds. 1,000 rows from a single insert came back in order when I sorted by id. That's PostgreSQL's function, though. `Guid.CreateVersion7` doesn't do it, and I had been reading the two as the same thing.

The change is in [PR #84](https://github.com/softvasco/outbox-kit/pull/84), and [ADR 4](https://github.com/softvasco/outbox-kit/blob/main/docs/adr/0004-ordering-per-key-in-the-claim-query.md) has the longer note on ordering.
