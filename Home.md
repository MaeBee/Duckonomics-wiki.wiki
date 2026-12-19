# Duckonomics wiki

How the game works, with the actual numbers. Everything here is generated from the same constants the bot uses,
so if a number in the code changes, regenerate (or fix) the page.

| Page | What's in it |
|---|---|
| [Commands](commands) | Every slash command and what the buttons and pop-ups do |
| [Catching](catching) | Catch chance, cooldown, which breeds turn up, colour and pattern odds |
| [Genetics](genetics) | Genes, alleles, dominance, and how size, weight, sex, colour and breed are worked out |
| [Breeding](breeding) | Nests, hatch time, inheritance, mutation, feeds, inbreeding |
| [Progression](progression) | XP, levels, and what unlocks when |
| [Economy](economy) | What a duck is worth, releasing for peas, bonuses |
| [Shop](shop) | Buildings, gear sets, consumables and breeding feeds, with prices |
| [Sequencing](sequencing) | The genome sequencer: how to use it and who can see a sequenced genome |

## The game in one minute

1. `/catchduck` tries to catch a wild duck at the pond (a cooldown applies). A caught duck is **undecided**: you can
   **take it home** (and name it) or **let it go**.
2. Ducks at home show up in `/ducks`. You can rename, inspect and release them there.
3. **Releasing** a duck makes it hand over **frozen peas** as it leaves. The peas are the currency.
   Catching or hatching a duck also earns **XP** according to its worth; levels unlock shop items.
4. `/breed` pairs a drake and a hen from your home. After a while their egg hatches and you can **keep** the
   duckling or let it go.
5. Every duck carries hidden **genes** (a lab **genome sequencer** can reveal them) that decide how it looks, how big it is and what it is worth. Breeding mixes
   its parents' genes, with a pinch of mutation. Breed unrelated ducks for healthy lines and good traits;
   inbreeding makes ducklings worse.
6. `/shop` spends peas on **buildings** (more room, a lab), **gear** that improves catching, cooldowns, breeding and
   pea income, **consumables** with short buffs, and **breeding feeds** that nudge an egg's genes.

## Glossary

- **Allele:** one copy of a gene, a small number whose meaning depends on the gene.
- **Locus:** one place in the genome that holds a gene (two alleles, one from each parent).
- **Phenotype:** what you can see of a duck (colour, size, weight, sex).
- **Genotype / genome:** the hidden genes behind that.
- **Drake / hen:** male / female duck.
- **XP / level:** experience earned from ducks; your level (1 to 40) gates gear, supplies and building upgrades.
- **Pending / kept / released:** a duck is *pending* right after it's caught or hatched, *kept* once it lives at home,
  *released* once it has gone.
