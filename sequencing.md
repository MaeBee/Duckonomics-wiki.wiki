# Genome sequencing

A duck's genes are hidden. The **Genome Sequencer** reads them out.

## Getting it

The sequencer is **lab level 4**: the last lab upgrade. It costs **2,500 peas** and needs **player level
25**, and you need lab levels 1 to 3 first (see [Shop](shop#lab-breeding-equipment)).

## Sequencing a duck

Open `/ducks` and press **🧬 Sequence a genome**. Pick a duck from the drop-down.

- Only ducks **at home** that have **never been sequenced** can be sequenced, and only by their owner.
- It takes **60 minutes** by default (`Game.SequencingMinutes`), and the sequencer handles **one duck at a time**.
- It costs nothing but time.
- Progress shows in `/ducks` and `/inspect` ("sequencing, ready ..."), and sequenced ducks are marked in `/ducks`.
  There is no notification when it finishes.
- A duck is only ever sequenced once; the result stays with it for good.

## What it shows

Once a duck is sequenced, `/inspect` and `/show` add a **Genome** section for it, for example:

```
Sex      ZW (hen)
Size     10  11  01  00  (5/8 big)
Mass     01  10  00  (2/6 stocky)
Colour   Brown + Black → Black
Pattern  Solid + Spotted → Spotted
Golden   carrier (1 copy)
Breeds   Mallard 50% · Pekin 50%
```

Each pair of digits is one gene, one allele from each parent (see [Genetics](genetics)): the size and mass genes show
which alleles are big/stocky (1) or small/lean (0), and the colour, pattern and golden genes show both alleles, including
the hidden ones the visible trait doesn't show. The breed mix shows the percentages that [hybrids](genetics#breed-mix-and-hybrids) are made of.
That is what you need to plan [breeding](breeding).

## Who can see a sequenced genome

Genomes are private. A sequenced duck's genome is shown:

| Who is looking | Duck | Sees the genome? |
|---|---|:---:|
| The owner (`/inspect`, `/show`, their list) | sequenced, at home | **yes** |
| The owner using `/show` | sequenced, at home | **yes, and so does everyone in the channel** (they chose to show it) |
| Another player (`/inspect` or `/show`) | sequenced, still at someone's home | no |
| Anyone | sequenced and **released** | **yes** |
| Anyone | never sequenced, or sequencing still running | no |

So releasing a duck that was sequenced makes its genome public for good: a released duck that has been sequenced
shows its genome to everyone, which is how a line's genes can be shared with other breeders.
