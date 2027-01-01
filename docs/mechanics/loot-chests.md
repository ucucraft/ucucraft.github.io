# Loot chests

Loot chests are set out across the map by staff and refill on their own. Find one, take what's inside, and it comes back after a while with a fresh roll of loot.

## How a loot chest works

- Any container can be one: chests, barrels, shulker boxes, dispensers. A double chest fills as one.
- Its **timer starts when it's looted**: when you close it after taking anything. Taking more before it refills doesn't reset the timer.
- The refill comes after the chest's delay plus or minus a random amount (30 minutes give or take 5 by default; richer chests wait longer). Each loot draws a new amount, so chests across the map never all come back at once.
- On refill, leftovers are cleared and a fresh draw lands in random slots.
- Timers use real time and keep counting while the server is down. A chest in an unloaded area refills when someone opens it or the area loads.

## What they hold

Each chest draws from a loot table: from everyday supplies to treasure tables with gold, diamonds and server items such as lockpicks. Some hold an armor trim or an enchanted book. Some tables use vanilla dungeon loot as their base.

## Rules

- Hoppers and hopper minecarts can't pull from loot chests.
- Breaking or blowing up a loot chest ends it for good; its contents drop as usual.

## See also

- [Drops and artifacts](drops.md): what mobs drop
- [Natural resources](natural-resources.md)
- Source: [ucucraft-lootchests](https://github.com/ucucraft/ucucraft-lootchests)
