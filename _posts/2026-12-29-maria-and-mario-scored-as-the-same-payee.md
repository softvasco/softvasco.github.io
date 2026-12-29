---
title: "Maria and Mario scored as the same payee"
kicker: "C# and .NET / Name matching"
description: "payee-match compares names with Jaro-Winkler and averages over the words. Maria Silva came back as a match for Mario Silva, and no threshold separates that pair from the names that should match. What the scores look like and the rule I added."
repo: payee-match
image: /assets/cards/maria-and-mario-scored-as-the-same-payee.png
---

[payee-match](https://github.com/softvasco/payee-match) checks the name a payer typed against the name on the account, before the money is sent. It answers match, close match or no match. On a close match the payer sees the name on record and decides. On a match they see nothing and the payment goes.

I was writing a page that explains how the score works, with a table of tricky names. I added "Maria Silva" against "Mario Silva" expecting a close match. It came back as a match, with a score of 0.960.

## Where 0.960 comes from

The names are normalised, split into words and paired. Each pair gets a score, and the total is the average. A word that is the same on both sides is worth 1. A word that is only similar is worth its [Jaro-Winkler](https://en.wikipedia.org/wiki/Jaro%E2%80%93Winkler_distance) score, if that is at least 0.85. From 0.95 up, the name was a match.

Jaro-Winkler adds a bonus for words that start the same way:

```csharp
var prefix = CommonPrefixLength(first, second);
return jaro + (prefix * PrefixScale * (1 - jaro));
```

The prefix counts up to four letters. That helps with typos, because people rarely get the first letters wrong. It is the wrong bonus for given names in Portuguese or Spanish, where the masculine and the feminine often differ only at the end.

| Words | Jaro | Jaro-Winkler |
|---|---:|---:|
| maria, mario | 0.867 | 0.920 |
| paulo, paula | 0.867 | 0.920 |
| fernando, fernanda | 0.917 | 0.950 |
| daniel, daniela | 0.952 | 0.971 |
| silvva, silva | 0.944 | 0.967 |
| fereira, ferreira | 0.911 | 0.938 |

The last two are typos. "daniel" and "daniela" are closer than either of them.

Then the average makes it worse. "silva" is worth 1 on both sides, so (0.920 + 1) / 2 is 0.960. Every other word in common pulls the score further up:

| Payer typed | On record | Score |
|---|---|---:|
| Maria Silva | Mario Silva | 0.960 |
| Maria Santos Silva | Mario Santos Silva | 0.973 |
| Maria Santos Costa Silva | Mario Santos Costa Silva | 0.980 |
| Maria Santos Costa Pereira Silva | Mario Santos Costa Pereira Silva | 0.984 |

Long names are common here, and a brother and sister can have all the same surnames.

## Why not raise the threshold

That was my first idea. 0.97 would have caught "Maria Silva". It would not have caught the other three.

There is also a pair that has to stay a match. Not every letter survives the trip between banks, so "João" can arrive as "Jo?o". The payer typed it right and the letter got lost on the way, so I treat the `?` as an unknown letter with a small penalty. "Jo?o Silva" against "João Silva" scores 0.975.

So these three need different answers:

| Payer typed | On record | Score | Should be |
|---|---|---:|---|
| Ana Fereira | Ana Ferreira | 0.969 | close match |
| Jo?o Silva | João Silva | 0.975 | match |
| Daniel Costa | Daniela Costa | 0.986 | close match |

The one that has to match is in the middle. There is no number I can put in the configuration that gets all three right.

## The rule

The matcher already knew more than the score. Every pair of words has a kind (exact, similar, initial, unknown letter and a few more), and the decision returns reasons built from those kinds. The information was there, and the last step ignored it and looked at one number.

Now it looks at both:

```csharp
var outcome = Thresholds.Classify(score);

// Maria and Mario are one letter apart too, so the payer has to look. The score stays, it ranks joint holders
if (outcome == MatchOutcome.Match && reasons.Contains(ReasonCode.SpellingDiffers))
{
    outcome = MatchOutcome.CloseMatch;
}
```

Companies already had a rule like this, because one letter apart is often another brand. It lowered the score to the close match threshold instead of changing the outcome. I didn't keep that. A joint account is checked against each holder and the highest score wins, so with two holders one letter apart, both were lowered to the same score and the first on record won even when the other was closer.

I also thought about a list of given names, so that Maria and Mario would count as two different words and the answer would be no match. It would be more accurate for the names on the list. For a name that isn't on it, the old behaviour would come back and nothing would say so. The list can still be added later on top of this rule.

## What it costs

Someone who types "Joao Silvva" used to get a match and now gets asked. I think that's right, since they did type it wrong, but it is one more question before a payment.

The evaluation set had 53 made-up pairs of names, each with the answer I expected. Five changed with the rule, all from match to close match, and close match was the expected answer for all five. The report already listed them as misses, and next to them I had written that a bank that minds can raise the threshold. None of the 53 had a different first name one letter away, so nothing in the set showed what else was getting through. Two pairs like that are in it now.

Maria and Mario are still a close match, so whoever typed the wrong one gets to see the other's name. The table in the docs says so, and a test runs every row of it.

If you score names, or anything else, by averaging parts, try one pair where a single part is wrong and the rest is long. Then see if your threshold still catches it.

The change is in [PR #76](https://github.com/softvasco/payee-match/pull/76), the reasoning is in [ADR 4](https://github.com/softvasco/payee-match/blob/main/docs/adr/0004-a-spelling-difference-is-never-a-match.md), and the [decision guide](https://github.com/softvasco/payee-match/blob/main/docs/decisions.md) has the full table.
