# Changelog

---

## [2.2.1]

### Added
- Now works on Minecraft 26.4

---

## [2.2.0]

### Added
- End chests can hold maps that lead to the Enderkeep Courtyard, the Phantom Citadel, the Mystical Archway, the Mega Ship, the Enderskog, the Starlight Voyager and the Mythic Garden
  - The Astral Hideaway's and the Manuscript Shrine's chests are no longer empty: each holds a map
- Three royal mega ships built from pale oak, on Minecraft 1.21.4 and newer: two still flying with a royal crew and captain aboard, and one crashed
  - They are the rarest mega ships and hold the richest treasure
  - Mega Ship Maps can lead to them
- The Bloody Mary, a black and red pirate ship crewed by skeleton pirates in worn netherite
  - Mega Ship Maps can lead to it too

![royal-ships](https://i.moogsmods.com/images/931eb9d6abbe4985beb3e06f2d3c0fc9.png)

![bloody-mary-and-royal-ships](https://i.moogsmods.com/images/10dedf59848b47ab8fcd31d83d220cf0.png)

- Added advancements for finding the Mega Ship, crashed ships, the Phantom Citadel and Enderskog, looting the ship's treasure, and a challenge for finding every End landmark

### Changed
- The Phantom Citadel's spawners now pick endermen or phantoms at random
- A spawner in the crashed deepslate mega ship that did nothing now spawns endermen
- Now requires Moog's Structure Lib 4.1.0 or newer
- Chests in the End structures now hold End loot (ender pearls, chorus fruit, shulker shells and more) instead of End city treasure, with the best of it in the hardest places to reach
- End chests can now hold a spire armor trim or dragon's breath

### Fixed
- Chests on Minecraft 26.3 now give full stacks and enchanted items, the same as on older versions
- Chests that couldn't be opened because of a block above them now open

---

## [2.1.1] - 2026-09-17

### Added
- Minecraft 26.3 support

---

## [2.1.0] - 2026-09-06

### Added
- Every mega ship now has a proper crew. Each intact ship is led by a captain, backed by sword-carrying guards and archers, all kitted out in armoured gear with trims
- Two of the deepslate ships now fly decorated banners
- Every structure now has its own toggle, spacing slider and preview button in the mod's config screen

### Changed
- Ship crews are rolled fresh every time a ship generates
- The crashed mega ships now get buried into the terrain they generate in instead of on top. This makes generation look a lot more natural
- Mega ship treasure chests hand out fewer netherite ingots, noticeably fewer end crystals, and nether stars are now a genuinely rare find
- The overgrown vines on the placid prairie have been trimmed back to varied lengths
- Every structure has been rebuilt for each Minecraft version it supports, fixing a range of small visual and loading problems
- The pack now loads on Minecraft 26.2

### Fixed
- A few chests that always held the exact same handful of items now roll real loot, like every other chest in the mod
- Chests and barrels that generated completely empty now hold proper loot
- Brushing suspicious sand now turns up End themed finds. It used to give nothing at all

---

## [2.0.3] - 2026-05-22

### Fixed
- Versioned structures now have a defined path for Minecraft 26.1–26.1.2, so the game stops logging "no version mapping matched" warnings and no longer falls back to an older structure template.

---

## [2.0.2] - 2026-05-03

### Added
- Added 3 custom End loot tables (end_common, end_uncommon, end_rare) and applied them to all structures
- Filled empty barrels in the Deepslate Mega Ships with loot

### Fixed
- Removed a broken template pool from the Crashed Deepslate Mega Ship that referenced NBT files which don't exist

### Changed
- Consolidated all mega ship NBTs from versioned folders (v1_21_0_4, v1_21_5_10) into a single `mega_ship/` subfolder as files were identical across versions
- Removed versioned pool elements from all mega ship pools except mega_ship_deepslate_2/side_pool (which still needs versioning for the chain -> iron_chain rename in 1.21.9)

### Removed
- Removed 18 unused loot table files that were leftover from earlier development

---

## [2.0.1] - 2026-05-01

### Changed
- Updated for 1.21.11

---
