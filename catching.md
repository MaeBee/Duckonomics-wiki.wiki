# Catching

## Attempts and cooldown

| | Default | Notes |
|---|---:|---|
| Cooldown between attempts | **10 minutes** | `Game.CatchCooldownMinutes`. Starts on every attempt, win or lose. Stored in the database, so a bot restart doesn't reset it. |
| Chance to catch a duck | **65%** | `Game.CatchChance`. |

Gear and consumables improve both numbers; see [Shop](shop.md#how-bonuses-add-up).

A catch is only the start: the duck is *pending* until you take it home or let it go. If your duck pens are full,
you can't take it home (you can still let it go).

## Which breed turns up?

Each breed has a **spawn weight** (out of 100). The breed of a wild duck is picked with those odds.

**Rare Seed Mix** (a consumable) flattens the odds: every weight is raised to the power `1 - luck`, then the odds are
recomputed. Luck 0.5 is the Rare Seed Mix on its own, 0.8 is the most luck you can have.

| Breed | Weight | Normal | Luck 0.5 | Luck 0.8 |
|---|---:|---:|---:|---:|
| Mallard | 40 | 40.0% | 23.2% | 15.2% |
| Pekin | 15 | 15.0% | 14.2% | 12.5% |
| Khaki Campbell | 12 | 12.0% | 12.7% | 12.0% |
| Indian Runner | 10 | 10.0% | 11.6% | 11.6% |
| Swedish | 7 | 7.0% | 9.7% | 10.8% |
| Cayuga | 6 | 6.0% | 9.0% | 10.4% |
| Rouen | 5 | 5.0% | 8.2% | 10.1% |
| Call | 3 | 3.0% | 6.3% | 9.1% |
| Muscovy | 2 | 2.0% | 5.2% | 8.4% |

Wild ducks are always **pure-bred**; hybrids only come from breeding.

## Colour and pattern of a wild duck

A duck's colour gene has two alleles, each drawn from its breed's pool. The colour you see is the **dominant**
(highest-numbered) of the two: Black beats Brown beats Buff beats White. The same goes for pattern: Laced beats
Spotted beats Solid. See [Genetics](genetics.md).

Chance of each visible colour, per breed (before the golden gene, see below):

| Breed | White | Buff | Brown | Black |
|---|---:|---:|---:|---:|
| Mallard | 0.0% | 4.0% | 60.0% | 36.0% |
| Pekin | 69.4% | 30.6% | 0.0% | 0.0% |
| Khaki Campbell | 0.0% | 56.2% | 43.8% | 0.0% |
| Indian Runner | 6.2% | 18.8% | 31.2% | 43.8% |
| Swedish | 11.1% | 0.0% | 0.0% | 88.9% |
| Cayuga | 0.0% | 0.0% | 2.8% | 97.2% |
| Rouen | 0.0% | 0.0% | 56.2% | 43.8% |
| Call | 6.2% | 18.8% | 31.2% | 43.8% |
| Muscovy | 25.0% | 0.0% | 31.2% | 43.8% |

Chance of each visible pattern, per breed:

| Breed | Solid | Spotted | Laced |
|---|---:|---:|---:|
| Mallard | 0.0% | 56.2% | 43.8% |
| Pekin | 100.0% | 0.0% | 0.0% |
| Khaki Campbell | 44.4% | 55.6% | 0.0% |
| Indian Runner | 11.1% | 33.3% | 55.6% |
| Swedish | 100.0% | 0.0% | 0.0% |
| Cayuga | 100.0% | 0.0% | 0.0% |
| Rouen | 0.0% | 11.1% | 88.9% |
| Call | 11.1% | 33.3% | 55.6% |
| Muscovy | 25.0% | 75.0% | 0.0% |

Across all wild ducks at normal luck, the visible colours come out as
White 12.5%, Buff 15.4%, Brown 36.9%, Black 35.2%.

## Golden ducks

Every wild duck gets two alleles of the golden gene, each one golden with a **6%** chance. Golden is
**recessive**: a duck only *looks* golden with two golden alleles.

| Wild duck | Chance |
|---|---:|
| Visibly golden (two golden alleles) | **0.36%** (about 1 in 278) |
| Carrier (one golden allele, looks normal) | 11.28% |
| No golden allele | 88.36% |

A visibly golden duck is worth three times as much (see [Economy](economy.md)). Carriers are the way to breed more
of them.

## Size and sex of a wild duck

Size and body mass are polygenic: each is the sum of several 0/1 alleles with a coin flip each, so most ducks are
average and extremes are rare. The exact distribution is on the [Genetics](genetics.md#size-classes) page.
Sex is 50/50.
