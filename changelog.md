# Duckonomics changelog

## [1.2.0] · 2026-12-21

### Added
- **Beginner's luck:** a player's first 3 catches are guaranteed. It counts ducks caught in the wild, so it also covers anyone who has caught fewer than 3 so far. The catch message shows the progress. Setting: `Game.GuaranteedCatches` (default 3, 0 = off). See [Catching](catching#beginners-luck).
- **Optional duck ID for `/inspect` and `/show`:** without an ID, a pop-up lists the player's 25 newest ducks at home to choose from. With an ID both commands work as before (any duck, any owner, released or not). See [Commands](commands).
- **Catch logging:** every catch attempt now writes one log line with the user, the effective chance, the roll and the result, and every error writes a line with the exception. All lines carry the process ID, so two bot processes running at once are easy to spot. The bot also prints its name, version and process ID at startup.

### Fixed
- **Catch attempts could be lost to errors.** The cooldown was started before the command was acknowledged to Discord and before the duck was stored, so if either step failed (Discord rejecting the response, a database error, two bot processes answering the same command) the player lost their attempt and saw no duck. Now an attempt that fails before it is resolved is **given back**: the cooldown timer is put back to what it was. A roll that comes up "got away", or a duck that was stored, still counts as a real attempt.

---

## [1.1.0] · 2026-12-20

### Added
- **Six new breeds:** Teal, Pintail, Crested, Wood Duck, Mandarin, Eider. See [Genetics](genetics#breeds) and [Catching](catching#which-breed-turns-up). Mallards drop from 40% to 33% of wild catches.
- **Lucky Charm Set** (rare-breed luck): Lucky Top Hat, Clover Waistcoat, Horseshoe Boots, levels 15 to 17, +40% luck as a full set, 740 peas.
- **`/ducks` Sort & filter:** filter by breed (hybrids lumped together), sex and sequenced; sort by newest, oldest, worth or name. See [Commands](commands).
- **`/breed [father] [mother]`:** optional duck IDs. Both given starts the nest directly, one given fixes that parent in the pop-up.

### Changed
- **Consumable durations:** 60 minutes for normal buffs, 120 for the long ones (Pond Tea, Heat Lamp, Glowing Pond Water). The base is the new setting `Game.ConsumableBuffMinutes`, and the long ones are double it. Previously 30 and 60 minutes.
- **Economy rebalance.** The numbers are on the [Economy](economy#balance-what-things-are-worth) page.

| Item | Old price | New price | Lasts |
|---|---:|---:|---:|
| Stale Bread | 40 | 10 | 60 min |
| Lure Whistle | 60 | 35 | 60 min |
| Birdwatcher's Notebook | 80 | 30 | 60 min |
| Pea Magnet | 70 | 15 | 60 min |
| Thermos of Pond Tea | 70 | 25 | 120 min |
| Rare Seed Mix | 90 | 30 | 60 min |
| Heat Lamp | 80 | 15 | 120 min |
| Glowing Pond Water | 120 | 40 | 120 min |

| Breeding feeds | Old price | New price |
|---|---:|---:|
| Size, mass, sex feeds | 60 | 25 |
| Colour and pattern feeds | 70 | 30 |
| Golden Corn | 200 | 100 |

Gear prices are unchanged.

---

## [1.0.0] · Initial Release

Everything before the first change log and prior to Alpha testing.
