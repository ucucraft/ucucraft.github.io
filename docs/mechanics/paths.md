# Country paths

Every country walks one of five paths: War, Shadows, Industry, Trade or Diplomacy. A path gives every country on it three **era perks**, and has **one tree** that the country climbs its own way: it starts at a single node and forks into three branches.

## How the tree works

- **Look first.** Open `/country`, then Paths, and click any path to see its whole tree. Click a node to read what it gives. The row at the bottom shows the path's three era perks. You don't need to have chosen the path, or even to be in a country. In chat, use `/path info <path>`.
- **Choose the path.** The country's leader presses Choose over the tree, or uses `/path choose <path>`.
- **Earn points.** Your country gets a path point at the Copper Age and one more at every era after it, ten by the Netherite Age.
- **Climb.** The first node opens at the Copper Age. Each of the three branches begins with one node at the Iron Age, splits into two routes (Golden and Diamond Ages), and ends in a capstone at the Netherite Age that either route opens. A node needs its era, a point to spend, and the node before it. Its buffs go to every citizen, or to the country itself for things like land and era costs.
- **Pick.** The leader clicks a node on the country's tree and presses Pick, or uses `/path pick <node>`.
- **One capstone.** A country can hold only one of its path's three capstones.
- **Build your own way.** Ten points fill the first node and one whole branch (seven nodes) and leave three for another branch.
- **The title.** Five nodes in one branch earn that branch's name as the country's title, for example *Vanguard*. It is announced to the server.
- **Changing your mind.** `/path respec` clears every node and gives the points back. It is free once after each of the Copper, Iron, Golden, Diamond and Netherite Ages your country reaches; otherwise it costs 8 diamonds and can be done once a day. It is never possible while your country is at war, or while a war declared on it is waiting to start.
- **Changing the path.** Craft a **Path Charter** from two trial keys, a herald's sigil, an oak gall, paper and amethyst (or sculk ichor and serpent scale in place of the keys and paper). The leader right-clicks it twice: the country leaves its path and gets every point back to choose again. Sneaking, it only takes the picks back. It doesn't work at war or during a raid.

!!! note "The trees changed in January 2027"
    Every country that already had a path got all its points back, and its leader may change the path once without a charter. The offer waits until it is used.

`/path` shows your points and the nodes you can take next, and `/path tree <country>` shows any country's whole tree with the node ids.

## Abilities

Some nodes give an ability, used with `/path use <ability>`. Abilities that only buff you (Charge, Hunt, Ambush, Ghost, Riptide Run) cool down for each citizen separately. The others cool down for the whole country.

## Nomads and raiders

Countries on the **Path of War** live on the move, from the Copper Age on:

- **Lighter eras.** Every era needs 10% fewer resources, and no buildings at all before the Diamond Age.
- **Spoils.** Picking a lock or cracking a chest with a breach charge in a raid takes 3% off your next era, once per country every 3 days. A won battle takes off 6%. Together they reach 12% at most, and start from zero in each era. Raiding a country less than half your size brings nothing, and so does a battle the other side never came to.
- **Moving the land.** The leader stands at the new place and uses `/country move`, then `/country move confirm`. All of the homeland moves there in the same shape; outposts stay. What you built doesn't move and loses its protection. It works once every 3 days, and not at war or during a raid.

## War notice

A country with the Diplomacy path's **Neutral** branch gets notice before a war on it begins: 12 hours from Formal Notice, 24 from Long Notice. The war is announced at once but starts only when the notice runs out, and the two countries can still sign peace with `/country peace` in the meantime.

## The paths

Numbers here come straight from the server's configuration. In each branch, a cell with two nodes holds both routes: the top node leads to the top node of the next era, the bottom one to the bottom one.

{{path-trees}}

## See also

- [Countries](countries.md)
- [Skills and professions](skills.md): classes are a player's profession and stack with the path
- Source: [ucucraft-countries](https://github.com/ucucraft/ucucraft-countries) (`paths.yml`, [reference](https://github.com/ucucraft/ucucraft-countries/blob/main/docs/PATHS.md))
