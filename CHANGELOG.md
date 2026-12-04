# Changelog

---

## [2.1.2]

### Added
- End chests can hold maps that lead to the Enderkeep Courtyard, the Phantom Citadel, the Mega Ship, the Enderskog, the Starlight Voyager and the Mythic Garden
  - The Astral Hideaway's and the Manuscript Shrine's chests are no longer empty: each holds a map
- Added advancements for finding the Mega Ship, crashed ships, the Phantom Citadel and Enderskog, looting the ship's treasure, and a challenge for finding every End landmark

### Changed
- The Phantom Citadel's spawners now pick endermen or phantoms at random
- A spawner in the crashed deepslate mega ship that did nothing now spawns endermen
- Now requires Moog's Structure Lib 4.1.0 or newer
- Chests in the End structures now hold End loot (ender pearls, chorus fruit, shulker shells and more) instead of End city treasure, with the best of it in the hardest places to reach
- End chests can now hold a spire armor trim or dragon's breath

### Fixed
- Enchanted loot in some chests can now roll treasure enchantments such as Mending, as it does on newer versions
- Fixed the mod not loading on NeoForge 1.20.5
- Chests that couldn't be opened because of a block above them now open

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

### Fixed
- A few chests that always held the exact same handful of items now roll real loot, like every other chest in the mod
- Chests and barrels that generated completely empty now hold proper loot
- Brushing suspicious sand now turns up End themed finds. It used to give nothing at all

---

## [2.0.3] - 2026-05-05

### Fixed
- Fixed server crash during `mega_ship_deepslate_2_middle.nbt` generation

---

## [2.0.2] - 2026-05-04

### Fixed
- Converted stray entity items from old NBT format (pre-1.20.5) to new component format for 1.20.5+ compatibility
- Added versioned structure pool elements for mega ship structures containing strays, serving old-format NBTs for 1.20-1.20.4 and new-format NBTs for 1.20.5-1.20.6

---

## [2.0.1] - 2026-05-03

### Added
- Added 3 new loot tables: `end_common`, `end_uncommon`, `end_rare`
- Assigned loot tables to containers in: enderwatch_tower, manuscript_shrine, monolith, mythic_garden, phantom_citadel, placid_prairie, starlight_voyager

### Removed
- Removed 21 unused overworld loot tables

---

## [2.0.0] - 2026-05-01

### Added
- Converted to datapack with dependency on MoogsStructureLib (moogs_structures)
- New loot tables for empty barrels: a minimal end-themed junk table and a rarer mid-tier variant
- All empty containers now have loot tables assigned

### Fixed
- All custom type IDs updated to use the correct moogs_structures namespace
- Replaced all vanilla end city treasure references with a custom equivalent
- Fixed sign NBT format incompatible with 1.20
- Removed broken entry from Mega Ship Crashed Deepslate's top pool
- Removed 5 unused processor lists

---
