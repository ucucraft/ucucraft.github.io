# Country paths

Every country walks one of five paths: War, Shadows, Industry, Trade or Diplomacy. A path is a **trunk** that every country on it shares, and **three branches** the country builds its own way through.

## How picking works

- **Choose the path.** The country's leader picks it once with `/path choose <path>`, or in the menu (`/country`, then Paths). The choice is final.
- **Reach a milestone.** The Copper, Iron, Golden, Diamond and Netherite Ages are milestones. When your country reaches one, the leader gets a pick.
- **Pick a node.** At each milestone the leader picks one node from any of the three branches, with `/path pick <era> <branch>` or Paths, then your path, then **Branches**. The node's buffs go to every citizen, or to the country itself for things like land and era costs.
- **The capstone.** A branch's Netherite node needs at least two earlier picks in that same branch. Four picks always leave at least one branch with two, so every country reaches some capstone.
- **The title.** Four picks in one branch earn that branch's name as the country's title, for example *Vanguard*. It is announced to the server.
- **Changing your mind.** `/path respec` clears every pick. It is free once after each milestone your country reaches; otherwise it costs 8 diamonds and can be done once a day. It is never possible while your country is at war, or while a war declared on it is waiting to start.

`/path` shows your country's picks and what is open, and `/path tree <country>` shows another country's build.

## Abilities

Some nodes give an ability, used with `/path use <ability>`. Abilities that only buff you (Charge, Hunt, Ambush, Riptide Run) cool down for each citizen separately. The others cool down for the whole country.

## War notice

A country with the Diplomacy path's **Neutral** branch gets notice before a war on it begins: 12 hours from the Iron Age node, 24 from the Diamond node. The war is announced at once but starts only when the notice runs out, and the two countries can still sign peace with `/country peace` in the meantime.

## The paths

Numbers here come straight from the server's configuration.

{{path-trees}}

## See also

- [Countries](countries.md)
- [Skills and professions](skills.md): classes are a player's profession and stack with the path
- Source: [ucucraft-countries](https://github.com/ucucraft/ucucraft-countries) (`paths.yml`, [reference](https://github.com/ucucraft/ucucraft-countries/blob/main/docs/PATHS.md))
