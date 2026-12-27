# Skills and professions

Professions are optional. A class scroll makes you a specialist: a **Warrior**, **Hunter**, **Thief**, **Blacksmith** or **Runesmith**. You have one class at a time. It levels from 1 to 5 as you do its work, and your country's era decides how far it can go.

## Getting a class

Right-click a class scroll to learn its class; the scroll is used up. A different scroll switches you to that class at level 1, and `/skills class remove` forgets your class. Scrolls drop from mobs, events, pirates and fishing; see [where scrolls come from](enchanting.md#where-scrolls-come-from).

Each class has its own scroll: parchment on two wooden rods, sealed in the class colour (red Warrior, green Hunter, purple Thief, orange Blacksmith, blue Runesmith).

Wrong scroll? Throw it into [shimmer](ores-and-equipment.md) and it turns into the next one: Warrior → Hunter → Thief → Blacksmith → Runesmith → Warrior. A stack turns all at once.

## Levels and the era cap

You earn class XP only from your own class's work. Each gain shows on the action bar.

| Class | XP comes from |
|---|---|
| Warrior | Killing hostile mobs by hand (4) |
| Hunter | Killing hostile mobs or wild animals with your own arrows (4), reforging a bow (25) |
| Thief | Picking a lock (15), picking a pocket (20), killing a hostile mob by hand while sneaking (3) |
| Blacksmith | Forging a modifier with the hammer (25), clearing a bad modifier (10) |
| Runesmith | Each level the trim table adds (10), copying a template (20), stripping a curse (15) |

Mobs from spawners, trial spawners, spawn eggs, commands or breeding give no XP, so mob farms can't level a class. Killing players gives nothing.

Levels need 200, 320, 512 and 819 XP, 1851 in all from level 1 to 5. Your country's era sets the highest level you can reach:

| Era reached | Highest level |
|---|---|
| Stone Age | 1 |
| Copper Age | 2 |
| Iron Age | 3 |
| Age of Gunpowder | 4 |
| Diamond Age | 5 |

Without a country you stop at level 1. At the cap the XP bar fills and stops, and extra XP is lost. The first time it fills, you're told which era the next level needs. When your country reaches it, the level arrives the next time you earn XP or join. Levels are never taken away, even if the country loses an era.

## Skill trees

Levels make you better at your class. The tree decides **what kind** of Warrior or Thief you become.

- Each class starts with its root skill. Every level after the first gives one point, so level 5 has 4 points.
- Every tree has 6 to 8 skills besides the root, so you can never take them all.
- A skill needs its class level (its column), a skill that leads to it, and no skill that rules it out.
- **Reset** returns every point, once a day. Forgetting the class clears the tree too.

| Class | Lines (number = level needed) |
|---|---|
| Warrior | Battle Stance (2) → Bulwark (3) **or** Warlord (5) · Thick Skin (2) → Unshakable (4) · Second Wind (3) |
| Hunter | Mark Prey (2) → Fleet Foot (3) → Predator's Rush (4) → Hawk Eye (5) · Ready Crossbow (3) · Slowing Arrows (2) → Steady Aim (3) → Stacking Hits (4) |
| Thief | Backstab (2) → Light Feet (4) · Smoke Screen (3) → Ghost (5) · Quiet Picks (2) → Pickpocket (3) → Deep Pockets (4); Ghost **or** Deep Pockets |
| Blacksmith | Steady Hand (2) → Masterwork (4) → Grandmaster (5) · Tempered Skin (3) · Anvil Born (2) → Miner's Grip (3) |
| Runesmith | Gear Trims (2) → Resonance (4) · Copy Templates (2) → Thrifty Hands (3) · Strip Curses (3) → Practised Hand (4) → Runeweaver (5) |

Hawk Eye needs all 4 points down one line, and Runeweaver needs 3.

## The class menu

`/skills class`, or the Classes tile in the country menu, shows your class level out of 5, the points left to spend, which era the next level needs and where your XP comes from. The **Skill tree** button draws your tree: columns headed by level and era, learned skills in the class colour, skills you can learn now outlined. Click a skill to see what it does and why it's locked, with a Learn button when you can take it. Reset and Forget class are on the same page. You can open any other class's tree read-only to plan ahead.

Players who can't open the menu use `/skills tree`, `/skills learn <skill>` and `/skills tree reset` in chat.

## The classes

### Warrior

Fully charged hits against hostile mobs deal extra damage. At level 3 pick a stance with `/skills stance assault` or `/skills stance guard`:

- **Assault** (default): charged sword and axe hits on hostile mobs deal 2.5% more damage per level, up to 10%.
- **Guard**: with a shield in the off hand, melee hits from hostile mobs deal 5% less.

Switching takes ten seconds to cool down. PvP, sweeps and projectiles use normal damage.

### Hunter

The ranged class. Bows and crossbows a Hunter crafts roll a good modifier, the same kind the Blacksmith forges. Right-click a **fletching table** holding a bow to reroll its modifier for a material cost, up to 5 times per bow. Further along the tree: slowing arrows, sneak and right-click a bow to make nearby mobs glow (Mark Prey), a crossbow that sometimes stays loaded, a charged shot while sneaking still, and arrow hits that stack damage.

### Thief

Sneak to land safely from up to six blocks. A sneaking attack from behind deals 10% more. Sneak and swap hands for a smoke screen: two seconds of invisibility and a burst of speed, once a minute.

On another country's land, its citizens normally get an anonymous "someone is intruding" alert. A Thief delays it by 3 seconds per level, up to a minute, and from level 5 entering sets off no alert at all. Breaking, placing or opening something still does, and a breach charge always does.

### Blacksmith

Craft a reusable hammer from five iron ingots and two sticks: three ingots on top, ingot–stick–ingot in the middle, a stick in the bottom centre. Hold a weapon, tool or armour piece in the main hand and the hammer in the off hand, then sneak and right-click an anvil to forge a positive modifier onto it. Each item takes five rolls, counting its first. A strike on a debuffed item clears the debuff. Anyone can use the finished gear.

### Runesmith

Anyone can enchant to level I. A Runesmith stacks templates on gear at the trim table (sneak and right-click an enchanting table): each template adds trim points, from 1 at level 1 to 3 at level 5, and every whole point is a level up to the trim cap, III for Sharpness, Power and Protection. Runesmiths also copy templates and strip curses. See [Enchanting and class scrolls](enchanting.md) for caps, templates and the skill tree.

## Commands

| Command | What it does |
|---|---|
| `/skills class` | Open the class menu |
| `/skills class remove` | Forget your class |
| `/skills stance [assault\|guard]` | Show or switch the Warrior stance (level 3) |
| `/skills tree`, `/skills learn <skill>`, `/skills tree reset` | The skill tree in chat |

`/sk` is short for `/skills`.

## See also

- [Enchanting and class scrolls](enchanting.md): caps, templates, the trim table and where scrolls drop
- [Ores and equipment](ores-and-equipment.md)
- [Countries and eras](countries.md)
- Source: [ucucraft-skills](https://github.com/ucucraft/ucucraft-skills)
