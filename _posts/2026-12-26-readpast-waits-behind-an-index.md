---
title: "An index made READPAST wait for a locked row"
kicker: "C# and messaging / SQL Server"
description: "The cleanup in outbox-kit deletes old rows on SQL Server and skips the locked ones with READPAST. I added an index on the column it filters by, and it started waiting for them instead. The two plans, the lock it waits on, and the delete that skips again."
repo: outbox-kit
image: /assets/cards/readpast-waits-behind-an-index.png
---

[outbox-kit](https://github.com/softvasco/outbox-kit) keeps sent messages in the outbox table for a week and then deletes them in batches. On SQL Server the delete looked like this:

```sql
DELETE TOP (@batch_size) FROM outbox_messages WITH (ROWLOCK, READPAST)
WHERE dispatched_at < @cutoff
```

`READPAST` tells SQL Server to skip rows that another transaction has locked. A cleanup job should never queue behind someone else's update, because the row will still be there on the next run. There was a test for it on both databases, and it passed.

Then I added an index on `dispatched_at`, so the delete wouldn't have to scan the table, and the test timed out on SQL Server. The hint was still there, and the delete was waiting for the locked row.

## Reproducing it

I used SQL Server 2022 in a container, with 21,000 rows in a small `outbox` table. One session updates one of the ten oldest rows and leaves its transaction open. Another runs the delete with a batch of 10 and a lock timeout of 3 seconds.

| Delete | Result |
|---|---|
| Direct, no index on `dispatched_at` | 10 rows deleted, the locked one skipped |
| Direct, with the index | error 1222, lock request time out, 0 rows deleted |
| Ids picked first, with the index | 9 rows deleted, the locked one skipped |

`READ_COMMITTED_SNAPSHOT` made no difference. The two deletes with the index gave the same result with it on and off.

While the direct delete was stuck, it was waiting for a `U` lock on the primary key of the locked row. In this table the primary key is the clustered index, so that is the row itself.

## What the plan shows

This is the direct delete with the index, with the object names shortened:

```text
Clustered Index Delete (primary key, outbox_dispatched)
  Top (10)
    Index Seek (outbox_dispatched, dispatched_at < cutoff)
```

The seek finds ten entries in the index on `dispatched_at`. The other transaction changed a different column, so it holds no lock there and there is nothing to skip. The ten entries go through `Top` and straight to the delete operator, which has to lock the rows in the clustered index. That is the first time anything touches the locked row, and by then it isn't a read that can move on to the next row. It waits.

Without the index the delete scans the clustered index. The scan meets the locked row, `READPAST` skips it, and `Top` keeps going until it has ten others.

The [documentation for the hint](https://learn.microsoft.com/en-us/sql/t-sql/queries/hints-transact-sql-table) does say it is about reading, and that updates and deletes might still block on foreign keys, indexed views or secondary indexes. I had read that as being about maintaining those structures. I didn't expect an index that only helps to find the rows to change which locks get skipped.

## The delete that skips again

The fix is to make the statement read each row through the primary key before it deletes it:

```csharp
// small batches and ROWLOCK keep the engine from escalating to a table lock under the relays.
// The ids come from a subquery because READPAST only skips locks on what is read: a delete driven by an
// index on dispatched_at never reads the row itself, so it would wait for whoever holds it.
private static string DeleteDispatchedSql(string table) => $"""
    DELETE FROM {table} WITH (ROWLOCK, READPAST)
    WHERE id IN (SELECT TOP (@batch_size) id FROM {table} WHERE dispatched_at < @cutoff)
    """;
```

The plan now has one more step between the index and the delete:

```text
Clustered Index Delete
  Nested Loops
    Top (10)
      Index Seek (outbox_dispatched, dispatched_at < cutoff)
    Clustered Index Seek (primary key, id = id)
```

I left out a spool and two scalar operators. The clustered index seek is a read, it runs with the hint, and it skips the locked row.

`Top` runs before the skip here, so a batch of 10 with one locked row deletes 9. That matters if the job loops until a batch comes back smaller than the batch size, because it will stop early. For a cleanup that runs again later that's fine by me.

The inbox table had the same delete over `handled_at`, and the same problem once it got its index. Its primary key has two columns, so it uses a join instead of `IN`.

## The test needed the index

Each cleanup has a test that opens a transaction, updates one old row and runs the delete with a five second limit. This is the part that matters from the inbox one:

```csharp
hold.CommandText = $"UPDATE {_table.Name} SET handled_at = handled_at WHERE message_id = 'held'";
await hold.ExecuteNonQueryAsync(Token);

using var timeout = CancellationTokenSource.CreateLinkedTokenSource(Token);
timeout.CancelAfter(TimeSpan.FromSeconds(5));
var deleted = await _retention.DeleteHandledAsync(Now, 10, timeout.Token);
```

They had been passing because the test tables were created with only a primary key. The library didn't ship any indexes then, it only described the columns. The tests now create their tables from the same scripts people install, indexes included, so a plan that changes because of one of our indexes changes in the tests too.

The plan can still be different on someone else's table. If you use `READPAST` in a delete or an update on a queue table, look at the actual plan. When rows go from a nonclustered index to the delete with nothing reading the table in between, the hint won't help with a locked row.

The change is in [PR #88](https://github.com/softvasco/outbox-kit/pull/88), and [ADR 10](https://github.com/softvasco/outbox-kit/blob/main/docs/adr/0010-partial-indexes-instead-of-partitions.md) has the rest of the indexes. ledger-core got the fix when it moved to outbox-kit 0.2.0.
