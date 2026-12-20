# Genetics

Every duck has a hidden **genome**: a handful of genes, each stored as a pair of **alleles** (one inherited from each
parent). Players only ever see the results (the phenotype). The lab's [genome sequencer](sequencing) can show the genes themselves.

## The genes

| Gene | Loci | Alleles | How it works | What it decides |
|---|---:|---|---|---|
| Sex | 1 | Z (0), W (1) | ZW system as in real birds: **ZZ = drake, ZW = hen**. WW doesn't exist. | Sex, and the weight/length difference between sexes |
| Size | 4 | 0 or 1 each | **Additive**: add up all 8 alleles | Frame size (length, and weight cubed) |
| Mass | 3 | 0 or 1 each | **Additive**: add up all 6 alleles | Stocky vs lean for the same frame (weight) |
| Colour | 1 | 0 White, 1 Buff, 2 Brown, 3 Black | **Dominant**: the higher allele shows | Plumage colour |
| Pattern | 1 | 0 Solid, 1 Spotted, 2 Laced | **Dominant**: the higher allele shows | Plumage pattern |
| Golden | 1 | 0 normal, 1 golden | **Recessive**: shows only with two 1s | Golden plumage (replaces the colour name) |
| Ancestry | 8 | one breed per allele | **Mendelian**, counted as shares | The breed mix (see below) |

So a duck has 20 alleles that can **mutate** and be nudged by feeds (size 8, mass 6, colour 2, pattern 2, golden 2).
Sex and ancestry follow the pedigree exactly.

## Size and weight

```
sizeFactor  = 0.85 + 0.30 × (sum of the 8 size alleles) / 8        (0.85 … 1.15)
massFactor  = 0.90 + 0.20 × (sum of the 6 mass alleles) / 6        (0.90 … 1.10)
sexScale(s) = 1 + s × dimorphism / 2   for a drake
            = 1 − s × dimorphism / 2   for a hen

length (cm) = baseLength × sizeFactor × sexScale(0.5)
weight (kg) = baseWeight × sizeFactor³ × massFactor × sexScale(1.0)
```

`baseLength`, `baseWeight` and `dimorphism` come from the breed (see below); for a hybrid they are the
**average of its breeds, weighted by their share**.

### Size distribution

Each size allele is a fair coin, so the sum of the 8 follows a binomial distribution:

| Sum of size alleles | sizeFactor | Size class | Chance |
|:---:|---:|---|---:|
| 0 | 0.8500 | Tiny | 0.4% |
| 1 | 0.8875 | Tiny | 3.1% |
| 2 | 0.9250 | Small | 10.9% |
| 3 | 0.9625 | Average | 21.9% |
| 4 | 1.0000 | Average | 27.3% |
| 5 | 1.0375 | Average | 21.9% |
| 6 | 1.0750 | Large | 10.9% |
| 7 | 1.1125 | Huge | 3.1% |
| 8 | 1.1500 | Huge | 0.4% |

### Size classes

Size class is a label from `sizeFactor`: Tiny below 0.90, Small below 0.95, Average below 1.05, Large below 1.10,
Huge from 1.10.

| Class | Chance (random gene pool) |
|---|---:|
| Tiny | 3.5% |
| Small | 10.9% |
| Average | 71.1% |
| Large | 10.9% |
| Huge | 3.5% |

### Body mass

| Sum of mass alleles | massFactor | Chance |
|:---:|---:|---:|
| 0 | 0.9000 | 1.6% |
| 1 | 0.9333 | 9.4% |
| 2 | 0.9667 | 23.4% |
| 3 | 1.0000 | 31.2% |
| 4 | 1.0333 | 23.4% |
| 5 | 1.0667 | 9.4% |
| 6 | 1.1000 | 1.6% |

## Breeds

Base values per breed. *Typical* weights are for a duck with sizeFactor 1.0 and massFactor 1.0.
*Range* is the lightest hen to the heaviest drake that is possible.

| Breed | Base weight (kg) | Base length (cm) | Dimorphism | Typical hen / drake (kg) | Weight range (kg) | Length range (cm) |
|---|---:|---:|---:|---:|---:|---:|
| Mallard | 1.1 | 58 | 12% | 1.03 / 1.17 | 0.57 – 1.95 | 47.8 – 68.7 |
| Pekin | 3.6 | 58 | 10% | 3.42 / 3.78 | 1.89 – 6.32 | 48.1 – 68.4 |
| Khaki Campbell | 2.0 | 55 | 10% | 1.90 / 2.10 | 1.05 – 3.51 | 45.6 – 64.8 |
| Indian Runner | 1.8 | 65 | 8% | 1.73 / 1.87 | 0.96 – 3.13 | 54.1 – 76.2 |
| Swedish | 3.2 | 58 | 10% | 3.04 / 3.36 | 1.68 – 5.62 | 48.1 – 68.4 |
| Cayuga | 3.0 | 55 | 10% | 2.85 / 3.15 | 1.58 – 5.27 | 45.6 – 64.8 |
| Rouen | 4.0 | 62 | 14% | 3.72 / 4.28 | 2.06 – 7.16 | 50.9 – 73.8 |
| Call | 0.6 | 38 | 5% | 0.58 / 0.61 | 0.32 – 1.03 | 31.9 – 44.2 |
| Muscovy | 3.5 | 70 | 45% | 2.71 / 4.29 | 1.50 – 7.17 | 52.8 – 89.6 |
| Teal | 0.33 | 36 | 8% | 0.32 / 0.34 | 0.18 – 0.57 | 30.0 – 42.2 |
| Pintail | 0.85 | 60 | 10% | 0.81 / 0.89 | 0.45 – 1.49 | 49.7 – 70.7 |
| Crested | 2.8 | 55 | 10% | 2.66 / 2.94 | 1.47 – 4.92 | 45.6 – 64.8 |
| Wood Duck | 0.68 | 48 | 10% | 0.65 / 0.71 | 0.36 – 1.19 | 39.8 – 56.6 |
| Mandarin | 0.55 | 45 | 12% | 0.52 / 0.58 | 0.29 – 0.98 | 37.1 – 53.3 |
| Eider | 2.0 | 60 | 15% | 1.85 / 2.15 | 1.02 – 3.60 | 49.1 – 71.6 |

## Breed mix and hybrids

A duck's ancestry is **8 loci × 2 alleles = 16 breed alleles**. A wild duck is pure: all 16 are its breed. A duckling
inherits one allele per locus from each parent, so:

- Pure Mallard × pure Pekin: every duckling is **50% Mallard, 50% Pekin** (8 of each).
- Their offspring, bred with each other, scatter around 50/50 in steps of 1/16 (6.25%).
- Breed shares change in steps of 6.25%.

The duck's **breed** is the one with the biggest share (ties go to the breed listed first above). It is called by
that name alone if the share is **85% or more** (14 of 16 alleles); otherwise it is called, for example, a
*Mallard-Pekin hybrid*, using the two biggest shares. A hybrid's base weight, length, dimorphism and base value
are the share-weighted averages of its breeds.

Breed shares aren't shown to players, except in a duck's [sequenced genome](sequencing).

## Colour names

The visible colour is the dominant colour allele (White, Buff, Brown, Black), unless the duck is visibly golden, in
which case it is called **Golden**. A duck's appearance is its colour, then its pattern unless it's Solid, for
example *Brown Spotted* or *Golden*. Its full name adds the breed: *Brown Spotted Mallard*.
