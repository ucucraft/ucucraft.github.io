# Countries and eras

Players found countries that claim land, share a vault and deal with each other through alliances and wars. A country climbs twelve eras, and each era unlocks crafting of more equipment and ships. Everything is in one menu: type `/country` (or `/c`).

## Founding and joining

- `/country create <name>` founds a country, with you as its leader. A name is 3 to 32 Latin or Ukrainian letters, digits and spaces.
- `/country invite <player>` invites a player without a country, who has a minute to `/accept <you>`.
- `/country leave` leaves. A leader can't leave: first hand the country to another citizen with `/country transfer <player>` (or **Make leader** on their page in the menu), or `/country disband` it. After a handover you are a Noble, and only the new leader can hand it back. If a leader has gone for good, ask an admin in a [ticket](help.md).
- `/country info [name]`, `/country registry` and `/country list` show the countries of the server.
- The leader sets the country's flag from a banner in the hand (`/country flag`) or designs one in the menu.

## Ranks

From the top: **Leader**, **Noble**, **Citizen** and **Rookie**. New members join as rookies. Nobles may invite, exile, promote, claim land and take from the vault, citizens may invite, and rookies may do none of these. `/country promote` and `/country demote` move a citizen ranked below you one step; `/country kick` exiles one.

## The crown

Only a country's **leader** can wear the crown. On anyone else it comes off, so a captured crown is a trophy until you lead a country yourself. Craft it from four raw gold and an amethyst shard:

```
G A G
G . G
```

It is a mark of rank and gives no boosts. Right-click with it to wear it from the wardrobe, over your real helmet, or put it in the helmet slot, where it protects like an ordinary golden helmet.

## Land

- `/country claim` claims the chunk you stand in, and `/country map` opens the land map, where you can claim and release chunks up to 7 away. New claims must touch the country's land.
- Your era sets how many chunks the country may hold: a base, plus some for every member (table below). Members past the tenth bring one chunk less each. [Paths](paths.md) and the Bog Lantern [relic](shrine.md) add more.
- A **Border Stone** adds one more chunk for good. Any citizen can craft one from mob drops, by any of five recipes (earth, sea, sky, war or fire), and right-click it on the country's land. A country can set two for every era it has reached, up to 24. Sneak and right-click to see the borders around you instead.
- Claimed land is protected: outsiders can't build, break, open chests or use doors there while it is closed.

| Era | Base | Each member | Alone | 5 members | 10 members |
|---|---:|---:|---:|---:|---:|
| Stone Age | 6 | 1 | 7 | 11 | 16 |
| Settlement | 9 | 1 | 10 | 14 | 19 |
| Copper Age | 12 | 3 | 15 | 27 | 42 |
| Foundry Age | 15 | 3 | 18 | 30 | 45 |
| Iron Age | 18 | 3 | 21 | 33 | 48 |
| Age of Mechanisms | 22 | 3 | 25 | 37 | 52 |
| Golden Age | 26 | 4 | 30 | 46 | 66 |
| Age of Letters | 30 | 4 | 34 | 50 | 70 |
| Age of Gunpowder | 34 | 4 | 38 | 54 | 74 |
| Diamond Age | 40 | 4 | 44 | 60 | 80 |
| Age of Relics | 46 | 5 | 51 | 71 | 96 |
| Netherite Age | 54 | 5 | 59 | 79 | 104 |

### Outposts

From the Iron Age a country can hold land away from home, such as a fort on another island. A claim that touches neither your homeland nor an outpost founds a new **outpost**, at least 6 chunks from the homeland; claims next to an outpost grow it. Outposts have their own allowance, separate from the homeland's, and it grows with the eras:

| From | Outposts | Chunks between them |
|---|---|---|
| Iron Age | 1 | 9 |
| Golden Age | 2 | 20 |
| Age of Gunpowder | 3 | 32 |
| Diamond Age | 3 | 45 |
| Netherite Age | 4 | 64 |

An outpost is your country's land in every other way: protected, and open to raiders under the same rules. `/country info` shows how many outposts and outpost chunks you have.

## The vault

Each country has a shared vault of three pages (`/country vault` or Treasury in the menu). Anyone in the country can put things in. Taking out is for the leader, nobles and citizens the leader trusts (`/country vault trust <player>`). Each era caps how much copper, iron, gold and diamond the vault may hold.

## Diplomacy and raids

- `/country ally invite <country>` proposes an alliance (the other leader answers with `/country ally accept`), `/country war <country>` declares war and `/country peace <country>` offers peace. The Diplomacy screen in the menu does the same. Wars and alliances are announced to the server.
- Allies may build and use doors on each other's land, but not open chests. A leader changes that per ally with `/country ally access <country> <none|doors|build|containers>`. Allies never count as raiders.
- Land is **open** to raiders only while one of its citizens (not away from the keyboard) is on it or within 7 chunks, and for 5 minutes after the last leaves. Then outsiders may break and place blocks and use doors; chests stay locked. Citizens hear when someone intrudes.
- A new country has 24 hours of grace, a raided country a 2-hour shield, and raid damage is put back 30 minutes after the raid. A crafted breach charge breaks blocks on open land, where plain TNT does nothing, but never chests. While every citizen is away or AFK the land is closed and a charge just fizzles.
- Griefing lowers your **social rating**, which comes back with time, defending and peace. It lengthens or shortens grace and shields. `/country raid` shows your land's state and `/country rating` a player's rating.

## Alliances

Several countries can join one named **alliance**:

- A leader founds one with `/country alliance create <name>` and invites countries with `/country alliance invite <country>`; their leader answers with `/country alliance accept`. Joining makes the country an ally of every member.
- With two or more members the alliance can claim **common land**: `/country alliance claim` in the chunk you stand on, 6 chunks for each member country. The first chunk can go anywhere; later ones must touch the alliance's land or a member's land.
- Citizens of every member country may build and open chests on common land, and no one else may. It is never raided, and explosions, fire and breach charges leave it alone.
- Members can't end their alliance with each other or declare war on each other while both are in it. `/country alliance leave` leaves, and the founding country may `kick` a member or `disband`. An alliance left with one member dissolves and its land goes back to the wild.
- `/country alliance info` shows the members and land, and `/country alliance list` every alliance.

## Eras

An era unlocks **crafting**. Gear you loot or take from a fallen enemy works whatever your country's era; only redstone parts also wait for the Age of Mechanisms to be placed or used. `/country era` shows your country's progress and what the next era needs.

| Era | Unlocks crafting of |
|---|---|
| Stone Age | Wooden and stone tools, leather armour, the basics |
| Settlement | Bows, arrows, fishing rods, leads, bundles, barrels, smokers, campfires, clothes for summer and winter |
| Copper Age | Copper tools, armour and spears, copper lanterns and chests, spyglasses, brushes, the copper rod |
| Foundry Age | Blast furnaces, stonecutters, smithing tables, grindstones, bells, the blacksmith hammer |
| Iron Age | Iron and chainmail gear, shields, anvils, buckets, saddles, harnesses, lockpicks, the iron rod |
| Age of Mechanisms | Redstone, rails and minecarts, crossbows, compasses |
| Golden Age | Gold gear, golden apples, clocks, brewing stands, rose gold, obsidian (mined with a rose gold pickaxe), the gilded rod |
| Age of Letters | Books, bookshelves, lecterns, enchanting tables, maps, name tags |
| Age of Gunpowder | TNT, fireworks, fire charges, breach charges |
| Diamond Age | Diamond gear, ender chests, jukeboxes, the deep-sea rod, shimmer buckets |
| Age of Relics | Maces, wind charges, tridents, conduits, totems, enchanted golden apples |
| Netherite Age | Netherite gear, beacons, elytra, end crystals, shulker boxes |

### Buildings

Most eras also ask for a building. Build it on your country's land, stand inside and type `/country building` (or press **Check building** on the era screen). The room has to be closed in: walls, a roof and doors in the doorways. Rooms joined by open doorways count as one building. Floor tiles are the room's floor area, furniture included. `/country building info` lists what the next one needs.

| To reach | Building | Needs | Checked |
|---|---|---|---|
| Settlement | Hut | 6 floor tiles, bed, door, crafting table | at once |
| Foundry Age | Workshop | crafting table, 2 furnaces, a work station (loom, smoker, fletching or cartography table, composter), 2 glass, 2 lights | at once |
| Iron Age | Forge | blast furnace, smithing table, grindstone, walls, floor and roof 60% stone or brick | at once |
| Age of Mechanisms | 2 Townhouses | each: 24 floor tiles, 2 beds, 4 glass, a chest or barrel | at once |
| Golden Age | Town Hall | 48 floor tiles, [bell](#crafting-a-bell), 2 banners, 6 glass, 50% stone or brick | by staff |
| Age of Gunpowder | Library | 15 bookshelves, lectern, enchanting table | by staff |
| Diamond Age | Armoury | 48 floor tiles, anvil, smithing table, grindstone, 6 chests or barrels, 8 lights, an iron door, 60% stone or brick | at once |
| Age of Relics | Observatory | 64 floor tiles, 32 glass, 24 copper blocks, lectern, 12 bookshelves, 8 lights, 40% stone or brick | by staff |
| Netherite Age | Sanctum | 80 floor tiles, 24 obsidian, 9 iron, gold, diamond or emerald blocks, 2 brewing stands, 16 lights, 60% stone or brick | by staff |
| Netherite Age | Citadel | 144 floor tiles, heavy core, enchanting table, 30 bookshelves, brewing stand, ender chest, anvil, 4 banners, 4 beds, 70% stone or brick | by staff |

The small buildings count the moment the check passes. The Town Hall, Library, Observatory, Sanctum and Citadel have to pass the same check, and then a [ticket](help.md) opens for staff, who come and look at the building before they approve it. You'll be told when they decide.

### Crafting a bell

The Town Hall needs a bell. There are no villagers here to sell you one, so craft it at a crafting table, from the Foundry Age on:

| | | |
|:---:|:---:|:---:|
| | Stick | |
| Gold ingot | Gold ingot | Gold ingot |
| Gold ingot | Gold nugget | Gold ingot |

From the Diamond Age on, an era also asks for **trophies**: drops of the sea's own beasts, such as golem cores, essences or serpent scales, put into the vault. Any one kind from the list is enough.

The era also sets what [artifacts](drops.md#artifacts) your citizens find (stone, copper, iron or diamond) and how many shrine slots the country has. The full payment table is in the [progression guide](https://github.com/ucucraft/ucucraft-map/blob/main/PROGRESSION.md).

## Paths and relics

At the Copper, Iron, Golden, Diamond and Netherite Ages the leader picks a node on the country's [path](paths.md). Relics that mobs drop in poor lands go into the country's [shrine](shrine.md) for effects of the same kind.

## See also

- [Country paths](paths.md): the five paths, their branches and how the leader picks
- [Relics and the shrine](shrine.md)
- [Ships and sailing](ships-and-sailing.md)
- Source: [ucucraft-countries](https://github.com/ucucraft/ucucraft-countries) ([commands](https://github.com/ucucraft/ucucraft-countries/blob/main/docs/README.md))
