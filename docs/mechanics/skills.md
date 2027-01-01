# Skills and professions

Professions are optional. A class scroll makes you a specialist: a **Warrior**, **Harpooner**, **Hunter**, **Thief**, **Blacksmith** or **Enchanter**. You have one class at a time. It levels from 1 to 5 as you do its work, and your country's era decides how far it can go.

## Getting a class

Right-click a class scroll to learn its class; the scroll is used up. Clicking a bed, chest, door or other usable block opens the block instead. A different scroll switches you to that class at level 1, and `/skills class remove` forgets your class. Scrolls drop from mobs, events, pirates and fishing; see [where scrolls come from](enchanting.md#where-scrolls-come-from).

Each class has its own scroll: parchment on two wooden rods, sealed in the class colour (red Warrior, green Hunter, purple Thief, orange Blacksmith, light blue Enchanter, deep blue Harpooner).

Wrong scroll? Throw it into [shimmer](ores-and-equipment.md) and it turns into the next one: Warrior → Harpooner → Hunter → Thief → Blacksmith → Enchanter → Warrior. A stack turns all at once.

## Levels and the era cap

You earn class XP only from your own class's work. Each gain shows on the action bar.

| Class | XP comes from |
|---|---|
| Warrior | Killing hostile mobs by hand (4) |
| Hunter | Killing hostile mobs or wild animals with your own arrows (4), reforging a bow (25) |
| Thief | Picking a lock (15), picking a pocket (20), killing a hostile mob by hand while sneaking (3) |
| Blacksmith | Forging a modifier with the hammer (25), clearing a bad modifier (10), repairing gear that is at least 25% worn (8) |
| Enchanter | Enchanting at the table (6, 12 or 18 by the button), putting a book on gear in an anvil (8), moving an enchantment to a book (5), stripping a curse (15) |
| Harpooner | Killing hostile mobs with a trident or harpoon, in the hand or thrown (4) |

Mobs from spawners, trial spawners, spawn eggs, commands or breeding give no XP, so mob farms can't level a class. Custom mobs count like any other: regional mobs, pirates, invaders and hostile sea monsters. Killing players gives nothing.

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
| Enchanter | Second Look (2) → Resonance (4) · Overflow (2) → Unbind (3) · Strip Curses (3) → Patient Anvil (4) → Runeweaver (5) |
| Harpooner | Wide Swing (2) → Shield Breaker (3) → Storm Call (5) · Sure Throw (2) → Returning (3) → Drag (4) · Diver (3) → Tide-born (4) |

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

Craft a reusable hammer from five iron ingots and two sticks: three ingots on top, ingot–stick–ingot in the middle, a stick in the bottom centre. Hold a weapon, spear, tool or armour piece in the main hand and the hammer in the off hand, then sneak and right-click an anvil.

**Pick what you want.** The forge window shows every modifier for that piece, what each star gives and what it takes. You always get the one you pick: common ones from level 1, uncommon from level 2, rare from level 3. Or trust to luck, which can bring any of them at any level, but never the one the item has.

**Hammering is a game of four strikes.** A white marker runs along a bar in the middle of the screen. Left-click while it is on the orange zone for a good strike, on the yellow middle for a perfect one. The zone shrinks and the marker speeds up. The better you strike, the more stars:

| Score | Stars |
|---|---|
| below 40 | ★ |
| 40 | ★★ |
| 70 | ★★★ |
| 90 | ★★★★ |

Levels 1 and 2 can reach ★★, level 3 ★★★ and level 4 ★★★★. A score of 90 is a masterpiece: one star beyond your level. Each item takes five forges, and one is spent when you start. Forging the same modifier again for more stars never costs the ones you have. A strike on a debuffed item clears the debuff instead. Anyone can use the finished gear, and its description names the smith who forged it last.

**Repair worn gear.** The first line of the forge window mends the piece with its own material, such as diamonds for a diamond pickaxe: two if it is about to break, one if it is half worn or less. The same four strikes decide how much of the wear goes, from 40% if you miss them all to all of it for a perfect score. It spends no forge and no experience levels, and the modifier and enchantments stay. Gear with no forges left can be repaired too. Tridents can't.

**Gear you craft is better.** Weapons, spears, tools and armour a Blacksmith crafts get 2.5% more at level 1, then 5, 7.5, 10 and 15% at level 5: damage, digging speed, protection and durability. It stays through every forge and works for whoever uses the piece.

| Gear | Modifiers, at ★★★★ |
|---|---|
| Weapons | damage +2.1 or +2.8, attack speed +0.5, reach +0.65 blocks, stronger sweeps, more knockback, 45% less wear |
| Tools | digging 40% faster, reach +2 blocks, a 20% chance of one more from ores, 45% less wear, walking 18% faster, faster swings with 27% faster digging, faster digging under water |
| Armour, each piece | armour +1.4, health +2, walking 6% faster, melee damage +0.45, digging 6% faster, 45% less wear. Softer falls, better diving and less knockback also add armour; shorter burning adds toughness; faster sneaking adds walking speed |

**Spears** have seven modifiers of their own, from one star to four, and can also get the one for less wear:

| Modifier | What it does | How often |
|---|---|---|
| Phalanx | 8 to 30% less knockback | common |
| Vanguard | You walk 3 to 10% faster | common |
| Pointed | +0.5 to 1.7 jab damage | uncommon |
| Darting | Jabs faster | uncommon |
| Poised | A lowered spear can hit 0.1 to 0.25 s sooner | uncommon |
| Long-shafted | +0.25 to 0.75 blocks of reach | rare |
| Jousting | +8 to 24% damage from a charge | rare |

### Enchanter

Gets every level the enchanting table offers, where others get level I, and is the only one who can combine two items in an anvil. Further along the tree: new offers for a level and a lapis, one more enchantment now and then, moving an enchantment to a book, and cheaper anvils. See [Enchanting and class scrolls](enchanting.md).

### Harpooner

Tridents and harpoons strike as fast as a sword: 1.6 swings a second instead of 1.1. A real trident waits for the Age of Relics, so start with a [copper or iron harpoon](ores-and-equipment.md#tools).

- **Wide Swing**: a charged hit sweeps on to enemies beside the target for 35% of its damage. **Shield Breaker**: a charged hit puts a raised shield down for 5 seconds, like an axe.
- **Storm Call**: sneak and swap hands. For 10 seconds every charged hit and throw calls lightning and deals 3 more damage. Once in 90 seconds.
- **Sure Throw**: throws deal 15% more. **Returning**: the trident flies back without Loyalty. **Drag**: a throw pulls its target to you.
- **Diver**: faster swimming, longer breath. **Tide-born**: 15% more damage while you're in water or rain.

!!! note "Fisher, Cook and Traveller"
    These three classes were removed, because [country paths](paths.md) cover the same ground. If you had one, you are asked to pick another when you join: `/skills class choose <class>`. Your level and XP stay.

## Commands

| Command | What it does |
|---|---|
| `/skills class` | Open the class menu |
| `/skills class choose <class>` | Pick a class if yours was removed |
| `/skills class remove` | Forget your class |
| `/skills stance [assault\|guard]` | Show or switch the Warrior stance (level 3) |
| `/skills tree`, `/skills learn <skill>`, `/skills tree reset` | The skill tree in chat |

`/sk` is short for `/skills`.

## See also

- [Enchanting and class scrolls](enchanting.md): who gets which level, and where books and scrolls drop
- [Ores and equipment](ores-and-equipment.md)
- [Countries and eras](countries.md)
- Source: [ucucraft-skills](https://github.com/ucucraft/ucucraft-skills)
