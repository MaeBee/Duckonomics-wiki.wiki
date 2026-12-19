# Breeding

## The rules

- `/breed` needs a **free drake and a free hen** from your home: ducks that are at home (not pending or released) and
  not already nesting. Parents can be any age, any breed, and **related**, but see Inbreeding below.
- **One pair at a time** for now. While the pair nests, none of the two can be released or bred again.
- There must be **room at home** for the duckling (at least one free place in your duck pens).
- The nest stays in the database, so it survives bot restarts. If the bot was offline when the egg was due, it hatches
  as soon as the bot is back.
- The duckling is **announced in the channel where `/breed` was used**, mentioning you, with **Keep it** and **Let it go**.
  It stays *pending* until you decide: keeping it needs a free place at home (and a name, or the breed's name);
  letting it go pays peas like any release.
- The parents keep living at home and can breed again.

## Hatch time

`Game.BreedingHatchMinutes` (default **30**) × your hatch factor, fixed when the nest is started.

| Equipment | Hatch factor | Hatch time (30 min base) |
|---|---:|---:|
| Nothing | ×1.00 | 30.0 min |
| Incubator (lab level 1) | ×0.75 | 22.5 min |
| Improved incubator (lab level 3) | ×0.50 | 15.0 min |
| Heat Lamp only | ×0.80 | 24.0 min |
| Improved incubator + Heat Lamp | ×0.40 | 12.0 min |

The factor is the lab factor times (1 − Heat Lamp's 20%), and never goes below ×0.25. See [Shop](shop.md).

## Inheritance

Each of the duckling's genes is built the way real genetics works (**Mendelian inheritance**):

- For every locus, **each parent passes on one of its two alleles at random** (50/50), and the duckling's pair is
  one allele from the father and one from the mother.
- **Sex:** the father always passes a Z. The mother passes a Z or a W, 50/50. So ZZ (drake) or ZW (hen), 50/50.
- **Ancestry** is inherited the same way, so breed shares follow the pedigree exactly (no mutation, no feeds, no
  inbreeding effect).

Because each allele is a coin flip, two average parents can make a duckling smaller or bigger than either; two big
parents make big ducklings *on average*, not always. Dominant genes can hide: two brown-looking parents can carry
a recessive white allele, and golden is only visible with two golden alleles.

### The order things happen in

For each of the 20 variable alleles of the duckling (size 8, mass 6, colour 2, pattern 2, golden 2):

1. The parent's allele is chosen (the coin flip above).
2. **Mutation:** with chance `MutationChance × your multiplier`, it becomes a *different* random allele of that gene.
3. **Feed:** if you used a feed that targets this gene, with the feed's strength as chance it becomes the feed's target allele.
4. **Inbreeding:** with chance `inbreeding coefficient × InbreedingSeverity`, it becomes the gene's lowest allele
   (0: small, lean, White, Solid, not golden).

Each step only ever changes the allele, never decides the final result for good, and a later step can overwrite
an earlier one.

## Mutation

`Game.MutationChance` (default **1%**) is the chance **per allele** that a mutation happens. Sex and ancestry
never mutate. A mutation picks a *different* allele of the same gene at random, so it can be good or bad.

The chance that at least one of the duckling's 20 alleles mutates:

| Setup | Per allele | Duckling has ≥ 1 mutation |
|---|---:|---:|
| Default | 1.00% | 18.2% |
| Full lab outfit (×1.75) | 1.75% | 29.7% |
| Full lab outfit + Glowing Pond Water (×2.75) | 2.75% | 42.7% |
| Glowing Pond Water only (×2.00) | 2.00% | 33.2% |

Mutation is how genes that neither parent has can appear (for example a golden allele). The multiplier comes from the
**Lab Outfit** gear (up to +75%) and **Glowing Pond Water** (+100%), added together; both are fixed when the nest
starts.

## Breeding feeds

Feeds need the lab's **Feed Station** (lab level 2) and are used up when you start a nest. Each feed nudges **one
gene** of **that egg**. For each inherited allele of that gene, the feed has a chance (its *strength*) of replacing
the allele with its *target*. Nothing is guaranteed: with a 15% feed, most alleles are untouched.

| Feed | Target | Strength |
|---|---|---:|
| Growth Mash / Lean Pellets | Size alleles → 1 (big) / 0 (small) | 15% |
| Hearty Stew / Light Salad | Mass alleles → 1 (stocky) / 0 (lean) | 15% |
| Moonlit Oats / Sunflower Seeds / Chestnut Crumble / Midnight Berries | Colour alleles → White / Buff / Brown / Black | 15% |
| Speckled Grain / Lacewing Larvae | Pattern alleles → Spotted / Laced | 15% |
| Drake Diet / Hen Diet | The mother's sex chromosome → Z / W | 30% |
| Golden Corn | Golden alleles → golden | 10% |

What that means in practice:

- **Sex feeds:** the mother passes the target chromosome with the feed's 30% chance, otherwise the usual coin flip.
  The chance of the wanted sex is **30% + 70% × 50% = 65%**.
- **Size feeds:** an allele that would be a 1 half the time becomes a 1 **57.5%** of the time with Growth Mash
  (50% + 15% of the other half). With Lean Pellets only 42.5% stay 1.
- **Golden Corn:** each of the two golden alleles has a 10% chance of becoming golden. With parents that carry no
  golden allele, that is about **1% for a visibly golden duckling** and 18% for a carrier. Parents that already carry
  golden alleles make that much likelier.

Feed effects apply before inbreeding, so inbreeding can still undo them.

## Inbreeding

The bot looks at the pedigree (up to **6 generations back**) and computes **Wright's inbreeding coefficient** `F`
of the would-be duckling: the chance that its two copies of a gene come from the same ancestor. It equals the
kinship of the two parents, so full siblings give 0.25.

Each of the duckling's 20 variable alleles then has a chance of `F × InbreedingSeverity` (default severity 1) of
being **reset to the lowest allele** of its gene. Most alleles aren't affected, but the duckling ends up smaller,
leaner, plainer and less valuable on average.

| Parents | F | Chance per allele (severity 1) | Severity 0.5 |
|---|---:|---:|---:|
| Unrelated (no shared ancestors in 6 generations) | 0 | 0% | 0% |
| First cousins | 0.0625 | 6.25% | 3.12% |
| Half siblings | 0.125 | 12.5% | 6.25% |
| Full siblings, or parent × child | 0.25 | 25% | 12.5% |
| Parent × child of full siblings (e.g. repeated sibling matings) | 0.375 | 37.5% | 18.8% |
| Several generations of sibling mating | 0.5 and up | 50% | 25% |

- A duck's own `F` is stored and shown in `/inspect` (Inbreeding), and `/breed` warns you when you pair relatives.
- Ancestors further back than 6 generations count as unrelated; wild-caught ducks are always unrelated founders.
- To keep a line healthy, bring in a duck from outside the family every few generations.
- `Game.InbreedingSeverity = 0` turns the mechanic off.
