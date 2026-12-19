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

## Peas and XP are separate

Peas come only from releasing; **XP comes from catching and hatching**, whether you keep the duck or let it go. A duck
you keep for breeding still earned its XP, it just didn't pay peas. See [Progression](progression).

## What the peas are for

Spend them in the `/shop`: more room for ducks and items, a lab, gear and supplies. Prices are on the [Shop](shop)
page. There is no way to sell items, and nothing costs peas except the shop.
