# Catching

## Attempts and cooldown

| | Default | Notes |
|---|---:|---|
| Cooldown between attempts | **10 minutes** | `Game.CatchCooldownMinutes`. Starts on every attempt, win or lose. Stored in the database, so a bot restart doesn't reset it. |
| Chance to catch a duck | **65%** | `Game.CatchChance`. Your first few attempts are guaranteed, see below. |

Gear and consumables improve both numbers; see [Shop](shop#how-bonuses-add-up).

## Beginner's luck

Your **first 3 catches are guaranteed** (`Game.GuaranteedCatches`). It counts ducks you have caught in the wild, so
every attempt before your third catch succeeds. The catch message says how far along you are ("2/3"). After that, the
normal chance applies. Set it to 0 to turn it off.

## After a catch

A catch is only the start: the duck is *pending* until you take it home or let it go. If your duck pens are full,
you can't take it home (you can still let it go).

## Which breed turns up?

Each breed has a **spawn weight** (out of 120). The breed of a wild duck is picked with those odds.

**Luck** (the Lucky Charm Set and the Rare Seed Mix) flattens the odds: every weight is raised to the power `1 - luck`, then the odds are
recomputed. Luck 0.4 is a full Lucky Charm Set, 0.5 is the Rare Seed Mix on its own, 0.8 is the most luck you can have.

| Breed | Weight | Normal | Luck 0.4 | Luck 0.5 | Luck 0.8 |
|---|---:|---:|---:|---:|---:|
| Mallard | 40 | 33.3% | 19.5% | 16.7% | 9.9% |
| Pekin | 15 | 12.5% | 10.8% | 10.2% | 8.1% |
| Khaki Campbell | 12 | 10.0% | 9.5% | 9.1% | 7.8% |
| Indian Runner | 10 | 8.3% | 8.5% | 8.4% | 7.5% |
| Swedish | 7 | 5.8% | 6.9% | 7.0% | 7.0% |
| Cayuga | 6 | 5.0% | 6.3% | 6.5% | 6.8% |
| Rouen | 5 | 4.2% | 5.6% | 5.9% | 6.5% |
| Call | 3 | 2.5% | 4.1% | 4.6% | 5.9% |
| Muscovy | 2 | 1.7% | 3.2% | 3.7% | 5.4% |
| Teal | 6 | 5.0% | 6.3% | 6.5% | 6.8% |
| Pintail | 5 | 4.2% | 5.6% | 5.9% | 6.5% |
| Crested | 3 | 2.5% | 4.1% | 4.6% | 5.9% |
| Wood Duck | 3 | 2.5% | 4.1% | 4.6% | 5.9% |
| Mandarin | 2 | 1.7% | 3.2% | 3.7% | 5.4% |
| Eider | 1 | 0.8% | 2.1% | 2.6% | 4.7% |

Wild ducks are always **pure-bred**; hybrids only come from breeding.

## Colour and pattern of a wild duck

A duck's colour gene has two alleles, each drawn from its breed's pool. The colour you see is the **dominant**
(highest-numbered) of the two: Black beats Brown beats Buff beats White. The same goes for pattern: Laced beats
Spotted beats Solid. See [Genetics](genetics).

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
| Teal | 0.0% | 0.0% | 56.2% | 43.8% |
| Pintail | 0.0% | 16.0% | 48.0% | 36.0% |
| Crested | 16.0% | 20.0% | 28.0% | 36.0% |
| Wood Duck | 0.0% | 0.0% | 25.0% | 75.0% |
| Mandarin | 0.0% | 4.0% | 32.0% | 64.0% |
| Eider | 6.2% | 18.8% | 0.0% | 75.0% |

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
| Teal | 0.0% | 44.4% | 55.6% |
| Pintail | 11.1% | 33.3% | 55.6% |
| Crested | 44.4% | 55.6% | 0.0% |
| Wood Duck | 0.0% | 11.1% | 88.9% |
| Mandarin | 0.0% | 6.2% | 93.8% |
| Eider | 25.0% | 75.0% | 0.0% |

Across all wild ducks at normal luck, the visible colours come out as
White 10.9%, Buff 14.2%, Brown 37.4%, Black 37.5%.

## Golden ducks

Every wild duck gets two alleles of the golden gene, each one golden with a **6%** chance. Golden is
**recessive**: a duck only *looks* golden with two golden alleles.

| Wild duck | Chance |
|---|---:|
| Visibly golden (two golden alleles) | **0.36%** (about 1 in 278) |
| Carrier (one golden allele, looks normal) | 11.28% |
| No golden allele | 88.36% |

A visibly golden duck is worth three times as much (see [Economy](economy)). Carriers are the way to breed more
of them.

## Size and sex of a wild duck

Size and body mass are polygenic: each is the sum of several 0/1 alleles with a coin flip each, so most ducks are
average and extremes are rare. The exact distribution is on the [Genetics](genetics#size-classes) page.
Sex is 50/50.
