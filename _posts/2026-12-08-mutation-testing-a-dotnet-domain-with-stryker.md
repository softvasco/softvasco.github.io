---
title: "Mutation testing a .NET domain with Stryker.NET, and how much of 92% was exclusions"
kicker: "C# and .NET / testing"
description: "Stryker.NET 5.2 on the domain project of an event-sourced ledger: the MSBuild error on .NET 10 and the one-line fix, what the first 50% run found, why static tables show up as survivors, and an honest split of the move to 92% between new tests and excluded mutants."
repo: ledger-core
image: /assets/cards/mutation-testing-a-dotnet-domain-with-stryker.png
---

The domain project in [ledger-core](https://github.com/softvasco/ledger-core) had a lot of tests: money, IBANs, accounts, journal entries, transfers. I wanted to know how many of them would notice if the code underneath changed, so I ran Stryker.NET on it. Stryker changes the code one small thing at a time (a `<` becomes `<=`, a string becomes empty, a statement disappears), runs the tests against each change, and counts how many changes the tests caught. Those changes are mutants. A mutant the tests catch is killed, one they miss survived.

The first run scored 50.16%. After one evening it was 92.27% and CI fails below 85%. This post is how it got there, and I'll be upfront that a good part of the jump was me deciding what not to count.

## Getting it to run on .NET 10

The first attempts failed before any mutant ran, with "Failed to analyze project builds". Stryker's analyser reads `TargetFramework` from the csproj. In this repo it lives in `Directory.Build.props`, so the analyser found nothing, assumed .NET Framework, and picked the Visual Studio 2022 MSBuild (17.14). That MSBuild can't load SDK 10.0.404, which wants MSBuild 18 or later.

Telling Stryker the framework fixed it. The config sits next to the test project:

```json
{
  "stryker-config": {
    "project": "LedgerCore.Domain.csproj",
    "target-framework": "net10.0",
    "test-runner": "mtp",
    "reporters": ["progress", "html", "json", "markdown"],
    "ignore-methods": [
      "ArgumentNullException.ThrowIfNull",
      "ArgumentException.ThrowIfNullOrWhiteSpace",
      "ArgumentOutOfRangeException.ThrowIfNegativeOrZero",
      "*Exception.ctor",
      "DomainError.ctor"
    ],
    "thresholds": { "high": 95, "low": 90, "break": 85 }
  }
}
```

`test-runner: mtp` is there because the tests run on xUnit v3 with Microsoft.Testing.Platform. The tool itself is pinned in `dotnet-tools.json` at 5.2.0, so CI and my machine run the same version.

## What the first run found

The first run left 152 mutants undetected (131 survived, 21 had no test covering them at all). Grouped by file and kind, the top of the list was:

| File | Mutation | Undetected |
|---|---|---|
| `Iban.cs` | string | 38 |
| `Currency.cs` | string | 27 |
| `Account.cs` | statement | 12 |
| `Account.cs` | string | 10 |
| `Transfer.cs` | statement | 7 |
| `Money.cs` | equality | 4 |

The two biggest rows are the same thing. `Iban` has a table of IBAN lengths per SEPA country and `Currency` has a table of ISO 4217 codes with their minor units. Both are `static readonly` frozen dictionaries, and Stryker had turned every key in them into an empty string.

Those mutants survived even where a test reads the table directly. Stryker compiles all the mutants into one assembly and switches them on at run time, one at a time, in a test process that stays up. A static initialiser has already run by the time a mutant is switched on, so the mutated table is never built. A survivor there tells you nothing about the tests. I wrapped both tables in `// Stryker disable` comments with a line saying why:

```csharp
// the table and its constructor only run in the static initialiser, once per test process,
// so stryker can't switch these mutants on and reports them as survivors
// Stryker disable all
private static readonly FrozenDictionary<string, Currency> Known = new[]
```

The `ignore-methods` list covers the other category I chose not to count: guard clauses and exception messages. Removing `ArgumentNullException.ThrowIfNull(x)` is a mutant, and a test for each one would be a test that a null throws, on every method. Nullable reference types are on with warnings as errors, so the compiler already flags most of those nulls inside the solution, and I'd rather spend the tests elsewhere.

## The tests it made me write

The rest of the list was real gaps. Some of them were small and a bit embarrassing.

`Money` had tests for `<` and `>` with different amounts, never with equal ones. Stryker turned `<` into `<=` and nothing failed, and no test called `<=` at all. Same for `IsNegative` with zero. Now:

```csharp
[Fact]
public void Strict_comparisons_are_false_for_equal_amounts()
{
    Assert.False(Eur(2m) < Eur(2m));
    Assert.False(Eur(2m) > Eur(2m));
    Assert.True(Eur(2m) <= Eur(2m));
    Assert.True(Eur(1m) <= Eur(2m));
    Assert.False(Eur(3m) <= Eur(2m));
}
```

The IBAN one was more interesting. `TryParse` checks the length for the country, the two check digits, that every character is a letter or digit, and then the mod-97 checksum. Stryker turned `compact.All(char.IsAsciiLetterOrDigit)` into `Any(...)` and the tests still passed, because every invalid IBAN in them already failed the checksum. So I went looking for an IBAN with a symbol in it that passes the checksum. In `Mod97` a `-` is mapped as if it were a letter, `c - 'A' + 10`, which gives -10, and the arithmetic carries on with a negative digit. `BE755390075-7034` has the right length for Belgium and its remainder comes out at exactly 1. Only the character check stops it:

```csharp
[Fact]
public void Rejects_a_symbol_even_when_the_length_and_checksum_add_up()
{
    // '-' maps to a negative digit in mod 97 and this one happens to land on 1
    Assert.False(Iban.TryParse("BE755390075-7034", out _));
}
```

I checked the remainder by hand in Python before trusting it.

Two more. `Transfer.FromHistory` rebuilds a transfer from its events and refuses a history that is empty or doesn't start with `TransferRequested`. Stryker turned the `||` between those two checks into `&&` and nothing failed, because no test passed it a bad history. Now two tests do. And in `JournalEntry`, the line that adds up one side of the entry survived `p.Side == side` becoming `p.Side != side`. That makes the debit total add up the credits and the other way round. The unbalanced entry is still refused, so the only visible change is the error message, which then says the wrong side is heavier. The test checked the message with `Contains` for both amounts, which passes either way round, so it now compares the whole message.

## The honest numbers

A mutation score is detected divided by detected plus undetected, and excluded mutants leave both. So the score moves when you add tests and also when you exclude things. Here are both runs:

| | First run | Final run |
|---|---|---|
| Killed | 153 | 179 |
| Survived | 131 | 12 |
| No coverage | 21 | 3 |
| Ignored | 57 | 168 |
| Score | 50.16% | 92.27% |

The count of mutants the score is taken over went from 305 to 194. Net of the ones I excluded, new tests killed 26 more. Exclusions (the static tables and the method filter) removed 111. Most of the 42 points came from deciding what doesn't count, and I think that's fine as long as each exclusion has a reason written next to it. The 26 were the useful part, and the IBAN case is a test I wouldn't have thought to write.

What still survives is mostly error message text: account state names like `"frozen"` and `"credited"`, and the messages in `AccountErrors`. No test reads them because callers branch on the error code, not the text. The text still goes out as the `detail` of the problem response, so I left them in the report rather than excluding them.

## In CI

Mutation runs are slow compared with the normal test run, so the workflow only runs on pull requests that touch the domain or its tests, plus once a week on Monday morning and by hand:

```yaml
on:
  pull_request:
    paths:
      - src/LedgerCore.Domain/**
      - tests/LedgerCore.Domain.Tests/**
      - .github/workflows/mutation.yml
  schedule:
    - cron: "17 4 * * 1"
  workflow_dispatch:
```

It writes the markdown report to the job summary and uploads the HTML one as an artifact. The break threshold is 85 with the score at 92, so a PR that adds untested branches fails without the gate going off on every small change. The first push had `low` at 75 and `break` at 85, which Stryker rejects since `low` can't be under `break`. CI caught that before anything merged.

The workflow and config are in [ledger-core PR #159](https://github.com/softvasco/ledger-core/pull/159).
