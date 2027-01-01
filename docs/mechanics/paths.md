# Country paths

Every country walks one of five paths: War, Shadows, Industry, Trade or Diplomacy. A path is a **trunk** that every country on it shares, and **three branches**, each a small skill tree the country climbs its own way.

## How the trees work

- **Choose the path.** The country's leader picks it once with `/path choose <path>`, or in the menu (`/country`, then Paths). Changing it takes a **Path Charter**.
- **Earn points.** Your country gets a path point at the Copper Age and one more at every era after it, ten by the Netherite Age.
- **Climb a branch.** Every branch starts with one node at the Copper Age, splits into two routes of three nodes (Iron, Golden and Diamond Ages), and joins again at a capstone in the Netherite Age that either route opens. A node needs its era, a point to spend, and the node before it. The node's buffs go to every citizen, or to the country itself for things like land and era costs.
- **Pick.** The leader spends a point with `/path pick <node>`, or in Paths, then your path, then **Branches**, where the tree is drawn with lines from each node to the ones it opens.
- **Build your own way.** Ten points fill one branch (eight nodes) and start another, or take one route and the capstone in each of two branches.
- **The title.** Five nodes in one branch earn that branch's name as the country's title, for example *Vanguard*. It is announced to the server.
- **Changing your mind.** `/path respec` clears every node and gives the points back. It is free once after each of the Copper, Iron, Golden, Diamond and Netherite Ages your country reaches; otherwise it costs 8 diamonds and can be done once a day. It is never possible while your country is at war, or while a war declared on it is waiting to start.
- **Changing the path.** Craft a **Path Charter** from two trial keys, a herald's sigil, an oak gall, paper and amethyst (or sculk ichor and serpent scale in place of the keys and paper). The leader right-clicks it twice: the country leaves its path and gets every point back to choose again. Sneaking, it only takes the branch picks back. It doesn't work at war or during a raid.

`/path` shows your points and the nodes you can take next, and `/path tree <country>` shows any country's whole tree with the node ids.

## Abilities

Some nodes give an ability, used with `/path use <ability>`. Abilities that only buff you (Charge, Hunt, Ambush, Riptide Run) cool down for each citizen separately. The others cool down for the whole country.

## War notice

A country with the Diplomacy path's **Neutral** branch gets notice before a war on it begins: 12 hours from Formal Notice, 24 from Long Notice. The war is announced at once but starts only when the notice runs out, and the two countries can still sign peace with `/country peace` in the meantime.

## The paths

Numbers here come straight from the server's configuration. In each branch, a cell with two nodes holds both routes: the top node leads to the top node of the next era, the bottom one to the bottom one.

{{path-trees}}

## See also

- [Countries](countries.md)
- [Skills and professions](skills.md): classes are a player's profession and stack with the path
- Source: [ucucraft-countries](https://github.com/ucucraft/ucucraft-countries) (`paths.yml`, [reference](https://github.com/ucucraft/ucucraft-countries/blob/main/docs/PATHS.md))
