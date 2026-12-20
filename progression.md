# Progression

Players earn **XP** and gain **levels** (1 to 40). Levels unlock shop items: gear, consumables, breeding feeds and
building upgrades. Peas decide whether you can *afford* something; your level decides whether you can *buy* it.

## Earning XP

You get XP whenever a duck comes into your possession:

| Event | XP |
|---|---|
| A successful **catch** (`/catchduck`) | the duck's worth × 1.0, at least 5 |
| A duckling **hatching** from your nest | the duck's worth × 1.5, at least 10 |

then × your **XP multiplier** (the server's `Game.XpMultiplier` times your gear and buffs), rounded, at least 1.

- "Worth" is the duck's value from the [Economy](economy) page, so rare breeds, big ducks and golden ducks give much
  more XP than a plain Mallard. An inbred duckling is worth less, so it gives less XP too.
- XP is paid **when the duck arrives**, whether you keep it or let it go. A failed catch gives nothing.
- Hatching pays 50% more than catching for the same worth: breeding is the way to level up faster.
- A hatchling's XP uses your XP bonuses **at the moment it hatches** (a Notebook used before then counts). The XP shows
  on the catch or hatch message, and a level-up is announced there, with what it unlocked.

### XP bonuses

All XP bonuses are **added**, then multiply the server rate:

| Source | Bonus |
|---|---|
| 🔭 Binoculars / 🦺 Field Vest / 👟 Hiking Boots (Naturalist's Kit) | +5% / +8% / +5% |
| Complete Naturalist's Kit | +7% more (**+25%** in total) |
| 📓 Birdwatcher's Notebook (60 min) | +50% |
| 🍵 Thermos of Pond Tea (120 min) | +25% |

Everything together is +100%, so ×2.0.

### Typical XP per duck

*Average* is a white solid duck with 4/8 size and 3/6 mass alleles; *best* has every size and mass allele at 1, black and
laced, without golden (see [Economy](economy#worth-per-breed)). Multiplier ×1.

| Breed | Average worth | Catch XP | Hatch XP | Best worth | Catch XP | Hatch XP |
|---|---:|---:|---:|---:|---:|---:|
| Mallard | 11 | 11 | 16 | 17 | 17 | 26 |
| Pekin | 20 | 20 | 30 | 30 | 30 | 45 |
| Khaki Campbell | 25 | 25 | 38 | 36 | 36 | 54 |
| Indian Runner | 32 | 32 | 48 | 46 | 46 | 69 |
| Swedish | 45 | 45 | 68 | 66 | 66 | 99 |
| Cayuga | 56 | 56 | 84 | 83 | 83 | 124 |
| Rouen | 73 | 73 | 110 | 108 | 108 | 162 |
| Call | 102 | 102 | 153 | 149 | 149 | 224 |
| Muscovy | 158 | 158 | 237 | 232 | 232 | 348 |
| Teal | 40 | 40 | 60 | 58 | 58 | 87 |
| Pintail | 62 | 62 | 93 | 91 | 91 | 136 |
| Crested | 85 | 85 | 128 | 124 | 124 | 186 |
| Wood Duck | 124 | 124 | 186 | 182 | 182 | 273 |
| Mandarin | 181 | 181 | 272 | 265 | 265 | 398 |
| Eider | 226 | 226 | 339 | 331 | 331 | 496 |

## Levels

XP needed to get from level *n* to *n+1*: `100 + 20·(n−1) + 2·(n−1)²`. Only your total XP is stored, so changing the
curve or `Game.XpMultiplier` never leaves anyone stuck. Level 40 is the maximum (XP keeps counting, nothing more
unlocks yet).

| Level | XP to next level | Total XP to reach it |
|:---:|---:|---:|
| 1 | 100 | 0 |
| 2 | 122 | 100 |
| 3 | 148 | 222 |
| 4 | 178 | 370 |
| 5 | 212 | 548 |
| 6 | 250 | 760 |
| 7 | 292 | 1,010 |
| 8 | 338 | 1,302 |
| 9 | 388 | 1,640 |
| 10 | 442 | 2,028 |
| 11 | 500 | 2,470 |
| 12 | 562 | 2,970 |
| 13 | 628 | 3,532 |
| 14 | 698 | 4,160 |
| 15 | 772 | 4,858 |
| 16 | 850 | 5,630 |
| 17 | 932 | 6,480 |
| 18 | 1,018 | 7,412 |
| 19 | 1,108 | 8,430 |
| 20 | 1,202 | 9,538 |
| 21 | 1,300 | 10,740 |
| 22 | 1,402 | 12,040 |
| 23 | 1,508 | 13,442 |
| 24 | 1,618 | 14,950 |
| 25 | 1,732 | 16,568 |
| 26 | 1,850 | 18,300 |
| 27 | 1,972 | 20,150 |
| 28 | 2,098 | 22,122 |
| 29 | 2,228 | 24,220 |
| 30 | 2,362 | 26,448 |
| 31 | 2,500 | 28,810 |
| 32 | 2,642 | 31,310 |
| 33 | 2,788 | 33,952 |
| 34 | 2,938 | 36,740 |
| 35 | 3,092 | 39,678 |
| 36 | 3,250 | 42,770 |
| 37 | 3,412 | 46,020 |
| 38 | 3,578 | 49,432 |
| 39 | 3,748 | 53,010 |
| 40 | max | 56,758 |

## What unlocks when

Everything not listed is available from level 1. Gear sets unlock over three levels: head, then body, then feet.
Building upgrades need a player level that rises with each upgrade: Duck Pen upgrade *n* (counting from 0) needs level
`1 + 2n`, Storage Room upgrade *n* needs `2 + 3n`, and the four lab upgrades need levels 8, 12, 20 and 25.

| Level | Becomes available |
|:---:|---|
| 2 | 📦 Storage Room level 1 |
| 3 | Camo Hat, 📯 Lure Whistle, 🛖 Duck Pen level 2 |
| 4 | Camo Jacket, 📓 Birdwatcher's Notebook |
| 5 | Camo Waders, Binoculars, 🛖 Duck Pen level 3, 📦 Storage Room level 2 |
| 6 | Field Vest, 🧲 Pea Magnet, 🍵 Thermos of Pond Tea |
| 7 | Hiking Boots, Straw Hat, 🛖 Duck Pen level 4 |
| 8 | Overalls, 🌱 Rare Seed Mix, 📦 Storage Room level 3, 🔬 Lab level 1 |
| 9 | Garden Clogs, Duck Beak Mask, 🛖 Duck Pen level 5 |
| 10 | Feather Suit, 💡 Heat Lamp |
| 11 | Flipper Boots, 🛖 Duck Pen level 6, 📦 Storage Room level 4 |
| 12 | Safety Goggles, 🥣 Growth Mash, 🌾 Lean Pellets, 🍲 Hearty Stew, 🥗 Light Salad, 🔬 Lab level 2 |
| 13 | Lab Coat, 🛖 Duck Pen level 7 |
| 14 | Rubber Boots, 🌙 Moonlit Oats, 🌻 Sunflower Seeds, 🌰 Chestnut Crumble, 🫐 Midnight Berries, 📦 Storage Room level 5 |
| 15 | Lucky Top Hat, ☢️ Glowing Pond Water, 🛖 Duck Pen level 8 |
| 16 | Clover Waistcoat, 🫘 Speckled Grain, 🐛 Lacewing Larvae |
| 17 | Horseshoe Boots, 🛖 Duck Pen level 9, 📦 Storage Room level 6 |
| 18 | 🥩 Drake Diet, 🥬 Hen Diet |
| 19 | 🛖 Duck Pen level 10 |
| 20 | 📦 Storage Room level 7, 🔬 Lab level 3 |
| 21 | 🛖 Duck Pen level 11 |
| 23 | 🛖 Duck Pen level 12, 📦 Storage Room level 8 |
| 25 | 🌽 Golden Corn, 🛖 Duck Pen level 13, 🔬 Lab level 4 |
| 26 | 📦 Storage Room level 9 |
| 27 | 🛖 Duck Pen level 14 |
| 29 | 🛖 Duck Pen level 15 |
| 31 | 🛖 Duck Pen level 16 |
| 33 | 🛖 Duck Pen level 17 |
| 35 | 🛖 Duck Pen level 18 |

Things you can't buy yet show a 🔒 with the level they need in the `/shop`, and can't be picked. Levels never go down, so
something you already bought stays yours.
