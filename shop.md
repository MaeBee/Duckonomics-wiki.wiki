# Shop

Open it with `/shop`. Everything is paid for in peas. Bought items go into your **storage**; gear is worn from
`/inventory`.

## Buildings

Permanent upgrades. Each upgrade needs the previous one **and a minimum player level** (see [Progression](progression)).
Upgrades you can't unlock yet show a 🔒 in the shop and can't be picked.

### 🛖 Duck Pen: how many ducks you can keep at home

20 ducks to start, **+10 per level, up to 200 ducks (18 levels)**. The cost of the upgrade from level n is
`100 × 1.25ⁿ`, rounded to the nearest 5.

| Upgrade | Capacity after | Cost | Total spent | Needs level |
|:---:|---:|---:|---:|---:|
| 0 → 1 | 30 | 100 | 100 | 1 |
| 1 → 2 | 40 | 125 | 225 | 3 |
| 2 → 3 | 50 | 155 | 380 | 5 |
| 3 → 4 | 60 | 195 | 575 | 7 |
| 4 → 5 | 70 | 245 | 820 | 9 |
| 5 → 6 | 80 | 305 | 1,125 | 11 |
| 6 → 7 | 90 | 380 | 1,505 | 13 |
| 7 → 8 | 100 | 475 | 1,980 | 15 |
| 8 → 9 | 110 | 595 | 2,575 | 17 |
| 9 → 10 | 120 | 745 | 3,320 | 19 |
| 10 → 11 | 130 | 930 | 4,250 | 21 |
| 11 → 12 | 140 | 1,165 | 5,415 | 23 |
| 12 → 13 | 150 | 1,455 | 6,870 | 25 |
| 13 → 14 | 160 | 1,820 | 8,690 | 27 |
| 14 → 15 | 170 | 2,275 | 10,965 | 29 |
| 15 → 16 | 180 | 2,840 | 13,805 | 31 |
| 16 → 17 | 190 | 3,555 | 17,360 | 33 |
| 17 → 18 | 200 | 4,440 | 21,800 | 35 |

Ducks count towards the limit when they are **kept**. A caught or hatched duck that is still undecided doesn't, but
you can't keep it while the pens are full. `/breed` also needs one free place for the duckling.

### 📦 Storage Room: how many items you can carry

10 items to start, **+10 per level, up to 100 items (9 levels)**. Cost from level n is `75 × 1.35ⁿ`, rounded to the
nearest 5. Worn gear doesn't take up storage.

| Upgrade | Capacity after | Cost | Total spent | Needs level |
|:---:|---:|---:|---:|---:|
| 0 → 1 | 20 | 75 | 75 | 2 |
| 1 → 2 | 30 | 100 | 175 | 5 |
| 2 → 3 | 40 | 135 | 310 | 8 |
| 3 → 4 | 50 | 185 | 495 | 11 |
| 4 → 5 | 60 | 250 | 745 | 14 |
| 5 → 6 | 70 | 335 | 1,080 | 17 |
| 6 → 7 | 80 | 455 | 1,535 | 20 |
| 7 → 8 | 90 | 615 | 2,150 | 23 |
| 8 → 9 | 100 | 825 | 2,975 | 26 |

### 🔬 Lab: breeding equipment

| Lab level | Equipment | Effect | Cost | Needs player level |
|:---:|---|---|---:|---:|
| 1 | Incubator | Eggs hatch in **75%** of the normal time | 300 | 8 |
| 2 | Feed Station | Unlocks breeding feeds | 600 | 12 |
| 3 | Improved incubator | Eggs hatch in **50%** of the normal time | 1,200 | 20 |
| 4 | Genome Sequencer | Lets you sequence your ducks' genomes (see [Sequencing](sequencing)) | 2,500 | 25 |

## Gear

Three slots: **Head**, **Body**, **Feet**. Each piece has its own bonus, and wearing all three pieces of the **same
set** adds a **set bonus**. Mix and match across sets if you like, but you only get a set bonus from a complete set.

| Set | Head | Body | Feet | Set bonus | Total (full set) |
|---|---|---|---|---|---|
| 🌲 **Hunter's Camo**: catch chance | 🧢 Camo Hat +3% (🫛120, lvl 3) | 🧥 Camo Jacket +4% (🫛160, lvl 4) | 🥾 Camo Waders +3% (🫛120, lvl 5) | +5% | **+15%** catch chance (400 peas) |
| 🔭 **Naturalist's Kit**: XP | 🔭 Binoculars +5% (🫛140, lvl 5) | 🦺 Field Vest +8% (🫛190, lvl 6) | 👟 Hiking Boots +5% (🫛140, lvl 7) | +7% | **+25%** XP from ducks (470 peas) |
| 🌱 **Pea Picker's Outfit**: peas | 👒 Straw Hat +5% (🫛150, lvl 7) | 👖 Overalls +8% (🫛200, lvl 8) | 👞 Garden Clogs +5% (🫛150, lvl 9) | +7% | **+25%** peas from releases (500 peas) |
| 🎭 **Duck Costume**: cooldown | 🎭 Duck Beak Mask −5% (🫛130, lvl 9) | 🪶 Feather Suit −7% (🫛180, lvl 10) | 🩴 Flipper Boots −5% (🫛130, lvl 11) | −8% | **−25%** catch cooldown (440 peas) |
| 🧪 **Lab Outfit**: mutation | 🥽 Safety Goggles +15% (🫛200, lvl 12) | 🥼 Lab Coat +20% (🫛260, lvl 13) | 👢 Rubber Boots +15% (🫛200, lvl 14) | +25% | **+75%** mutation chance (660 peas) |

A complete set takes three levels to unlock: head first, then body, then feet.

Camo adds *percentage points* to your catch chance (65% → 80%). The other bonuses are percentages: the Duck Costume
takes 25% off the cooldown (10 min → 7 min 30 s), the Lab Outfit multiplies the mutation chance by 1.75, the Pea
Picker's Outfit pays 25% more peas, the Naturalist's Kit gives 25% more XP.

## Consumables

A short buff, started from `/inventory`. Using the same consumable again **restarts** its timer (it doesn't add up).
Different consumables stack with each other and with gear.

| Item | Price | Needs level | Effect | Lasts |
|---|---:|---:|---|---:|
| 🍞 Stale Bread | 40 | 1 | +10% catch chance | 30 min |
| 📯 Lure Whistle | 60 | 3 | −35% catch cooldown | 30 min |
| 📓 Birdwatcher's Notebook | 80 | 4 | +50% XP from ducks | 30 min |
| 🧲 Pea Magnet | 70 | 6 | +25% peas from releases | 30 min |
| 🍵 Thermos of Pond Tea | 70 | 6 | +25% XP from ducks | 60 min |
| 🌱 Rare Seed Mix | 90 | 8 | Rare breeds more likely (luck 0.5, see [Catching](catching#which-breed-turns-up)) | 30 min |
| 💡 Heat Lamp | 80 | 10 | −20% egg hatch time, **for nests started while it's on** | 60 min |
| ☢️ Glowing Pond Water | 120 | 15 | +100% mutation chance, **for nests started while it's active** | 60 min |

Hatch and mutation bonuses are locked in when the nest starts, so the buff can run out before the egg hatches.

## Breeding feeds

Need the **Feed Station** (lab level 2, which itself needs player level 12) to buy, plus the player level listed below. Chosen in `/breed`, one per nest, used up when the nest starts.
They nudge one gene (see [Breeding](breeding#breeding-feeds)); they never guarantee anything.

| Feed | Price | Needs level | Nudges |
|---|---:|---:|---|
| 🥣 Growth Mash | 60 | 12 | Size towards big |
| 🌾 Lean Pellets | 60 | 12 | Size towards small |
| 🍲 Hearty Stew | 60 | 12 | Body mass towards stocky |
| 🥗 Light Salad | 60 | 12 | Body mass towards lean |
| 🌙 Moonlit Oats | 70 | 14 | Colour towards white |
| 🌻 Sunflower Seeds | 70 | 14 | Colour towards buff |
| 🌰 Chestnut Crumble | 70 | 14 | Colour towards brown |
| 🫐 Midnight Berries | 70 | 14 | Colour towards black |
| 🫘 Speckled Grain | 70 | 16 | Pattern towards spotted |
| 🐛 Lacewing Larvae | 70 | 16 | Pattern towards laced |
| 🥩 Drake Diet | 60 | 18 | Sex towards drake (65%) |
| 🥬 Hen Diet | 60 | 18 | Sex towards hen (65%) |
| 🌽 Golden Corn | 200 | 25 | A long shot at the golden gene |

## How bonuses add up

All bonuses of the same kind are **added**, then capped:

| Stat | Base | Gear and buffs | Cap |
|---|---|---|---|
| Catch chance | 65% | + percentage points (Camo, Stale Bread) | 95% (or the config value, if higher) |
| Catch cooldown | 10 min | − fractions added together (Costume, Lure Whistle) | at most −60% (4 min) |
| Mutation chance | ×1 | + fractions (Lab Outfit, Glowing Water) | none |
| Peas from releases | ×1 | + fractions (Pea Picker's, Pea Magnet) | none |
| Egg hatch time | lab factor | the lab factor × (1 − Heat Lamp) | never below ×0.25 |
| Rare-breed luck | 0 | Rare Seed Mix | 0.8 |
| XP from ducks | ×1 (× `Game.XpMultiplier`) | + fractions (Naturalist's Kit, Notebook, Pond Tea) | none |

Example: a full Camo set plus Stale Bread: 65% + 15% + 10% = **90%** catch chance. A full Duck Costume plus a Lure
Whistle would be −60% exactly, a cooldown of **4 minutes**.

`/inventory` shows what everything adds up to for you right now.

The cooldown you see is worked out from your gear **at the time you check**, so swapping outfits changes the time
left on a running cooldown.
