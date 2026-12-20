# Economy

The currency is **frozen peas** 🫛. Ducks love them.

## Where peas come from

Only one place: **releasing a duck**. It hands you peas on its way out, as a thank-you or in a hurry (the line is
random flavour text, the amount is not). You can release

- a duck you've just caught or hatched, with **Let it go**, or
- a duck at home, from `/ducks` → **Release**. Ducks that are nesting can't be released.

The amount is the duck's **worth**, multiplied by your **pea bonus** (Pea Picker's Outfit up to +25%, Pea Magnet +25%;
at most ×1.50), rounded to the nearest pea, at least 1.

## What a duck is worth

```
worth = breedBaseValue
      × (1 + 0.02  × sum of the 8 size alleles)
      × (1 + 0.015 × sum of the 6 mass alleles)
      × colourMultiplier(allele A) × colourMultiplier(allele B)
      × patternMultiplier(allele A) × patternMultiplier(allele B)
      × 1.10 ^ (number of golden alleles)
      × 3.0   if the duck is visibly golden (two golden alleles)
```

rounded to the nearest pea, minimum 1. Every allele counts, **including hidden recessive ones**, so two ducks that
look the same can be worth slightly different amounts. For a hybrid, `breedBaseValue` is the average of its breeds'
base values weighted by share.

### Breed base values

| Breed | Base value | Spawn weight |
|---|---:|---:|
| Mallard | 10 | 40 |
| Pekin | 18 | 15 |
| Khaki Campbell | 22 | 12 |
| Indian Runner | 28 | 10 |
| Swedish | 40 | 7 |
| Cayuga | 50 | 6 |
| Rouen | 65 | 5 |
| Call | 90 | 3 |
| Muscovy | 140 | 2 |
| Teal | 35 | 6 |
| Pintail | 55 | 5 |
| Crested | 75 | 3 |
| Wood Duck | 110 | 3 |
| Mandarin | 160 | 2 |
| Eider | 200 | 1 |

Rarer breeds are worth more.

### Gene multipliers

Colour (per allele, both alleles multiply):

| Colour allele | Per allele | Both alleles the same |
|---|---:|---:|
| White | 1.00 | 1.0000 |
| Buff | 1.02 | 1.0404 |
| Brown | 1.04 | 1.0816 |
| Black | 1.06 | 1.1236 |

Pattern (per allele):

| Pattern allele | Per allele | Both alleles the same |
|---|---:|---:|
| Solid | 1.00 | 1.0000 |
| Spotted | 1.03 | 1.0609 |
| Laced | 1.08 | 1.1664 |

Size adds up to **+16%** (all 8 alleles at 1) and mass up to **+9%**. Each golden allele is ×1.10, and a visibly
golden duck is another ×3.

### Worth per breed

*Average* means size alleles 4/8, mass alleles 3/6, a white solid duck without golden. *Best* means every size and
mass allele at 1, black and laced (both alleles). *Best golden* adds two golden alleles.

| Breed | Base | Average | Best | Best golden |
|---|---:|---:|---:|---:|
| Mallard | 10 | 11 | 17 | 60 |
| Pekin | 18 | 20 | 30 | 108 |
| Khaki Campbell | 22 | 25 | 36 | 132 |
| Indian Runner | 28 | 32 | 46 | 168 |
| Swedish | 40 | 45 | 66 | 241 |
| Cayuga | 50 | 56 | 83 | 301 |
| Rouen | 65 | 73 | 108 | 391 |
| Call | 90 | 102 | 149 | 541 |
| Muscovy | 140 | 158 | 232 | 842 |
| Teal | 35 | 40 | 58 | 211 |
| Pintail | 55 | 62 | 91 | 331 |
| Crested | 75 | 85 | 124 | 451 |
| Wood Duck | 110 | 124 | 182 | 662 |
| Mandarin | 160 | 181 | 265 | 962 |
| Eider | 200 | 226 | 331 | 1203 |


## Balance: what things are worth

How the prices were set. Assumptions for an **active** player: they try as soon as the cooldown ends (**6 attempts an
hour** at the default 10-minute cooldown, so 3 in half an hour), catch with the base **65%** chance, and release every
duck. Over all breeds, a wild duck is worth **46 peas on average** (most are worth far less; the rare breeds pull
the average up), so:

- one attempt is worth about **30 peas**, and
- an active hour is worth about **181 peas** (and about as much XP).

Breeding for better ducks raises that a lot: a good hybrid is worth several times the average wild duck, and a golden
one more again.

### Consumables

A consumable should pay for itself within its duration. *Extra* is what the buff adds for an active player over its
whole duration, *Return* is extra ÷ price.

| Item | Price | Lasts | Extra peas | Return | Why |
|---|---:|---:|---:|---:|---|
| 🍞 Stale Bread | 10 | 60 min | +28 | ×2.8 | +10% catch chance |
| 📯 Lure Whistle | 35 | 60 min | +97 | ×2.8 | −35% cooldown: about 3 more attempts an hour |
| 🌱 Rare Seed Mix | 30 | 60 min | +89 | ×3.0 | rarer breeds are worth far more |
| 🧲 Pea Magnet | 15 | 60 min | +45 | ×3.0 | +25% peas |

The XP buffs, over their whole duration:

| Item | Price | Lasts | Extra XP | Why |
|---|---:|---:|---:|---|
| 📓 Birdwatcher's Notebook | 30 | 60 min | +90 XP | +50% XP |
| 🍵 Thermos of Pond Tea | 25 | 120 min | +90 XP | +25% XP for twice as long |

The Heat Lamp (15) and Glowing Pond Water (40) help breeding rather than income: a faster egg, and double the mutation
chance for the egg. Breeding feeds cost 25 to 30 peas (Golden Corn 100): a fraction of one egg's worth.

### Gear

Permanent, so it is judged by payback time at the same pace. *Extra* is peas per active hour.

| Set | Price | Extra / hour | Payback | Bonus |
|---|---:|---:|---:|---|
| 🌲 Hunter's Camo | 400 | +42 | 10 h | +15 points of catch chance |
| 🎭 Duck Costume | 440 | +60 | 7 h | −25% cooldown |
| 🌱 Pea Picker's Outfit | 500 | +45 | 11 h | +25% peas |
| 🍀 Lucky Charm Set | 740 | +69 | 11 h | luck 0.4 |

The Naturalist's Kit (470) and Lab Outfit (660) pay in XP and mutations rather than peas.

### Reading these numbers

They describe someone who plays every cooldown. Someone who plays half of them earns half as much from everything, and
the buffs and gear pay back proportionally more slowly, but the prices stay proportionate. Buffs only pay while
you're around to use them, which is why they are cheap.


## Peas and XP are separate

Peas come only from releasing; **XP comes from catching and hatching**, whether you keep the duck or let it go. A duck
you keep for breeding still earned its XP, it just didn't pay peas. See [Progression](progression).

## What the peas are for

Spend them in the `/shop`: more room for ducks and items, a lab, gear and supplies. Prices are on the [Shop](shop)
page. There is no way to sell items, and nothing costs peas except the shop.
