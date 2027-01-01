# Enchanting and class scrolls

Enchanting works as in ordinary Minecraft, with one difference: only an **Enchanter**, a class you learn from a scroll, gets every level the enchanting table offers. Everyone else gets level I.

| | Everyone | Enchanter |
|---|---|---|
| Enchanting table | Level I, without Silk Touch and Infinity | Every vanilla level: Sharpness V, Protection IV and so on |
| Two items in an anvil | No | Yes: books on gear, joining, repairing |
| Renaming in an anvil | Yes | Yes |

Loot, trades and fishing give level I. Finished gear works for anyone and is never lowered, so an Enchanter can sell it. Armor trims are only for looks.

Crafting the blocks waits for your country's era: the anvil in the Iron Age and the enchanting table in the Age of Letters.

## Enchanter skills

| Skill | Level | What it does |
|---|---|---|
| Open Book | 1 | Every level at the table, and two-item anvil work |
| Second Look | 2 | Sneak and right-click the table with an empty hand: new offers for 1 level and 1 lapis |
| Overflow | 2 | A quarter of the time the table adds one more enchantment |
| Unbind | 3 | Sneak and right-click the table with enchanted gear in the main hand and a book in the other: one enchantment moves to the book |
| Strip Curses | 3 | Remove Curse of Binding and Curse of Vanishing from an item |
| Resonance | 4 | Enchanted gear sometimes acts one level higher |
| Patient Anvil | 4 | Anvils cost half and never say Too Expensive |
| Runeweaver | 5 | Overflow happens 35% more often |

## Books the table never gives

Five enchantments only drop, as enchanted books at a random level. An Enchanter puts them on gear in an anvil. Hunt a pirate ship for Mending: every one carries at least one book.

| Enchantment | Sources |
|---|---|
| Mending | **every pirate ship's coffer, always**: 1 book, 2 on a xebec or brig, 3 on a galleon · any beaten invasion 6%, and 10% more from Black Sails and Blood · blood moon and war bands 0.6% · the deep, Heartland and Wreckers finds 0.4% · solar eclipse and aurora 0.3% · fishing (sea, reef) · treasure chests |
| Frost Walker | wraith 40% and sloop 10% coffers · frost invasion 15% · war bands 1.2% · cold snap, ice caves, and Glacier, Snowpine and Shiverfjord finds 1% · winter 0.5% · fishing |
| Soul Speed | lugger coffer 15% · ember invasion 15% · war bands 1.2% · the deep, and Blackmere, Dunesea and Aurum finds 1% · dungeon chests |
| Swift Sneak | ketch coffer 20% · insect invasion 15% · the deep, war bands, and Westwood, Silverbirch, Verdhollow and Palehollow finds 1% · solar eclipse 0.5% · dungeon chests |
| Wind Burst | galleon and brig 25%, xebec 20% coffers · stone invasion 12% · Stormcrown and Geodehaven finds 1% · war bands 0.6% · aurora and meteor shower 0.5% · storm sea 0.4% · treasure chests |

**Finds** come from the regional mobs of that land. Chances are per kill and double at local difficulty 100. A coffer is what a sunk [pirate ship](pirates.md) leaves.

## Class scrolls

A class scroll is a glinting scroll that teaches one profession. Right-click it to learn the class; the scroll is used up. You can have one class at a time. A different scroll switches you to its class at level 1, and `/skills class remove` forgets your class. `/skills class` opens the class menu: your class, level, XP and Warrior stance, and a page for each class with what it learns at each level and where its scrolls come from. You can forget your class there too.

Each class has its own scroll: parchment on two wooden rods, sealed in the class's colour (red Warrior, green Hunter, purple Thief, orange Blacksmith, light blue Enchanter, deep blue Harpooner).

| Class | What it does |
|---|---|
| Warrior | Extra damage to hostile mobs. From level 3 you choose a stance: Assault (up to +10% on charged sword and axe hits) or Guard (5% less melee damage with a shield). |
| Hunter | Rerolls bow modifiers at a fletching table, then slowing arrows, marking prey, steady aim and crossbow tricks as it levels. |
| Thief | Safe falls when sneaking, extra damage on sneak attacks from behind, a smoke screen, and a late or silent alert when entering another country's land. Lockpicking and pickpocketing are switched off for now. |
| Blacksmith | Forges modifiers onto weapons, tools and armor with a hammer at an anvil. |
| Enchanter | Every level at the enchanting table, and two-item anvil work, as described above. |
| Harpooner | See [Skills](skills.md#harpooner). |

### Where scrolls come from

| Source | Chance | Which class |
|---|---|---|
| Regional variant kill | 0.8% per kill (0.5% for a land's second class), doubling at local difficulty 100 | The land's profession (below) |
| Tsunami mob kill | 1% | Harpooner |
| War band mob kill | 1.2% Warrior and 1.2% Hunter per mob | Warrior or Hunter |
| Pirate brig coffer | 5% | Warrior |
| Fishing treasure | 4% of treasure catches | Any of the six, or the local ones (below) |

| Land | Scroll from its variants |
|---|---|
| Heartland, Glacier, Dunesea | Blacksmith |
| Westwood, Snowpine, Shiverfjord, Verdhollow | Hunter |
| Silverbirch, Palehollow, Geodehaven | Enchanter |
| Stormcrown | Warrior, Harpooner |
| Aurum | Warrior |
| Blackmere | Thief |
| Wreckers | Thief, Harpooner |

Fishing gives a local scroll in some waters: Wreckers (Thief or Harpooner), Shiverfjord and the Floes (Hunter or Harpooner), Lanternport (Enchanter or Thief), Coralmere (Enchanter or Harpooner) and the Skerry (Thief, Warrior or Harpooner). Anywhere else it can be any class.

!!! note "Class levels"
    A class levels up from its own work, up to level 5 within your country's era: an Enchanter earns XP for each enchantment made at the table, each book put on gear in an anvil, each one moved to a book and each curse removed. Every level gives a skill point for the class's skill tree.

## See also

- [Skills and professions](skills.md)
- [Countries](countries.md): the eras that unlock the anvil, smithing table and enchanting table
- [Mobs and spawning](mobs.md) and [War bands](../creatures/encounters/index.md)
- Source: [ucucraft-skills](https://github.com/ucucraft/ucucraft-skills) · [where enchantments come from](https://github.com/ucucraft/ucucraft-skills/blob/main/docs/enchantment-sources.md)
