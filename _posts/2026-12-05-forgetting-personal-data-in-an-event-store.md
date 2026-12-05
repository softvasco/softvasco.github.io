---
title: "Forgetting personal data in a .NET event store without rewriting events"
kicker: "C# and event sourcing / GDPR"
description: "Crypto-shredding in an event-sourced ledger: the IBAN is encrypted per account with AES-GCM, the key lives in its own table on SQL Server or PostgreSQL, and deleting it leaves the balance and history readable with the IBAN gone."
repo: ledger-core
image: /assets/cards/forgetting-personal-data-in-an-event-store.png
---

[ledger-core](https://github.com/softvasco/ledger-core) keeps every account as an append-only stream of events. Replaying a stream always gives the same account, and the rest of the design leans on that: snapshots are a cache of a replay, read models are rebuilt from the stream, and nothing ever updates an event in place.

GDPR's right to erasure doesn't fit that well. If a person asks to be forgotten, their personal data has to become unreadable, and the obvious ways to do it break the stream: rewrite `AccountOpened` without the IBAN, or delete the stream. The money side can't go anyway. Deposits, transfers and balances are bookkeeping records with their own retention rules. What has to go is what ties them to a person, and today in this ledger that is the IBAN.

The approach I went with is crypto-shredding (ADR 0020). Personal fields are stored encrypted with a key per data subject. Forgetting the subject means deleting the key. The events stay exactly as they were written, but without the key the IBAN in them is noise.

## Where the encryption happens

Not in the domain. `Account` still works with an `Iban` value object, and `AccountOpened` still carries one. The encryption sits where events and snapshots are written to storage, in a `PersonalDataProtector` that both event stores (SQL Server and PostgreSQL) and both snapshot stores call. It knows which stored documents hold personal fields:

```csharp
// stored document name to its personal fields; the subject is the stream's aggregate
private static readonly FrozenDictionary<string, string[]> PersonalFields = new Dictionary<string, string[]>
{
    ["account_opened"] = ["iban"],
    [AccountSnapshot] = ["iban"],
}.ToFrozenDictionary(StringComparer.Ordinal);
```

On append it swaps the plain value for a protected one. Every other event passes through untouched, and it only asks for a key when there is something to encrypt, so a `MoneyDeposited` never touches the key table.

Until there is a customer aggregate the data subject is the account, so the key is per account and the stream id is the subject id. When customers arrive the key moves to the customer.

## The stored value

Each value is AES-256-GCM with a random 96-bit nonce, stored as text so it still fits in the event JSON:

```csharp
RandomNumberGenerator.Fill(nonce);
using var aes = new AesGcm(key, TagSize);
aes.Encrypt(nonce, plain, cipher, tag, AssociatedData(subjectId));

return Prefix + Convert.ToBase64String(sealedValue);
```

The stored IBAN ends up as `pii:v1:` followed by base64 of the nonce, ciphertext and tag. The `v1` is there so a later change of algorithm doesn't have to guess what old values are. The prefix also lets the reader tell an encrypted value from a plain one written before this change, which it reads as it is.

The subject id goes in as associated data. GCM authenticates it without storing it, so a value copied from one account's event into another's fails to decrypt instead of quietly reading as someone else's IBAN. There's a test for exactly that: protect an IBAN on one stream, try to read it on another stream that has its own key, and expect a `CryptographicException`.

## Keys in their own table

Keys sit behind an `IPersonalDataKeys` port with three calls: get or create, find, delete. There's an in-memory one for tests and one each for SQL Server and PostgreSQL, in a `keys` schema. A connection string called `LedgerKeys` can put that schema in another database altogether, which matters more than it sounds: if the keys are in the same backup as the events, restoring last week's backup brings a deleted key back.

Two details in the key store took more thought than the encryption.

The first call for a subject can race. Two callers asking for its first key at the same moment must get the same one, or one of them writes an IBAN nobody can read. On SQL Server that's an insert guarded by a range lock:

```sql
insert into keys.personal_data_keys (subject_id, key_material, created_at)
select @subject, @key, @now
where not exists (
    select 1 from keys.personal_data_keys with (updlock, serializable) where subject_id = @subject);

select key_material from keys.personal_data_keys where subject_id = @subject;
```

On PostgreSQL I first wrote it as one statement, an `insert ... on conflict do nothing` in a CTE with a select after it. That has a hole: the whole statement runs on one snapshot, so when another caller commits the key in between, the insert does nothing and the select doesn't see their row either. Running the insert and the select as two commands in one `NpgsqlBatch` fixes it, because the second command gets a fresh snapshot.

The second detail is that deleting a key doesn't delete the row. It leaves a tombstone: `key_material` goes to null and `forgotten_at` is set, with a check constraint that allows exactly one of the two. Without it, the next write for that account would create a fresh key and new personal data would be readable again. With it, asking for a key of a forgotten subject throws.

## What a forgotten account looks like

Reading is the mirror of writing. The protector looks up the key once per stream, and when the key is gone the field comes back as null:

```csharp
key ??= await _keys.FindAsync(stream.Id, cancellationToken).ConfigureAwait(false);
node[field] = key is null ? null : PersonalDataCipher.Unprotect(stored, key, stream.Id);
```

That meant the domain had to accept a missing IBAN, so `AccountOpened.Iban` became `Iban?`. It's the one domain change in the whole feature. A replay of a forgotten account still rebuilds the balance, the status and the full history, and the account still works: the test for it replays an account opened with no IBAN, a deposit of 30 and a withdrawal of 10, and then withdraws 5 more without a problem.

Read models are the other copy. The account list keeps the IBAN in plain text, because it sorts and shows it. So forgetting is a command, `ForgetPersonalData`, exposed as `DELETE /accounts/{id}/personal-data` for operators only. Its handler deletes the key and then asks every read model that holds a copy to drop it:

```csharp
// the key goes first: if a copy fails after it, sending the command again finishes the job
await keys.DeleteAsync(command.AccountId.Value, cancellationToken).ConfigureAwait(false);
foreach (var copy in copies)
{
    await copy.ForgetAsync(command.AccountId, cancellationToken).ConfigureAwait(false);
}
```

Deleting the key first is the safe order. If the read model update fails, the IBAN is already unreadable at the source, and a rebuild of the read model from the stream would also come back without it. Running the command again finishes the job, since both steps are safe to repeat.

So forgetting an account touches one key row and one read model row. No event and no snapshot is rewritten.

## What it doesn't cover

Integration events published to the broker already carried no IBAN (ADR 0016), so nothing outside the database needs shredding. Search by IBAN can't use the encrypted value; if it's needed it will be an HMAC next to it with the same key lifetime. And streams written before this change still hold a plain IBAN. Here they're local and demo data, so they get reset; a real deployment would need a one-off migration that encrypts them in place, the only time I'd accept rewriting stored events.

The code is in [ledger-core](https://github.com/softvasco/ledger-core), under `src/LedgerCore.Infrastructure/PersonalData`, with the reasoning in ADR 0020. If you've done crypto-shredding in production, I'd like to know where you keep the keys and how you stop a backup restore from bringing one back.
