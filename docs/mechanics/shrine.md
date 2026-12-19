# Relics and the shrine

Country relics are trophies of the poor lands: an ember that never goes out, a seed box that remembers every soil, a bell that still rings under water. Champions and Elites drop them in poor and barren regions only (see [Drops and artifacts](drops.md#relics)). A relic does nothing in your pocket. Set in your country's **shrine**, it gives the whole country an effect.

## The shrine

Open it with `/country`, then your country, then **Shrine**, or use the commands below. Click a relic you carry to set it, and click a set relic to take it back.

| Command | What it does |
|---|---|
| `/country relic` | Opens the shrine |
| `/country relic place [slot]` | Sets the relic in your main hand (or in that inventory slot, 0–35) in the first free shrine slot |
| `/country relic take <slot>` | Takes the relic in that shrine slot back into your inventory |
| `/country relic list` | Shows the slots, what is in them and the strength |

The leader and any citizen allowed to take from the vault can set and take relics. Everyone else sees the shrine.

- **Slots.** One slot from the Stone Age, two from the Iron Age, three from the Age of Gunpowder.
- **One of each.** A shrine holds at most one relic of each kind.
- **A day's wait.** A slot you empty takes a new relic only after 24 hours, so relics can't be swapped for every fight.
- **Strength.** Relics work at **full strength** when most of your country's claimed land lies in a poor or barren region, and at **half strength** anywhere else. They can be traded, so a poor country can sell what it finds, but a rich one gets only half the help.
- **Safe.** Raids never take a relic. If your country disbands, its relics go back to whoever disbands it.

## The eight relics

| Relic | Drops in | Full strength | Half strength |
|---|---|---|---|
| Hearth Ember | Floes, Glacier, Mooshroom | In your claims the weather feels 6 °C milder | 3 °C |
| Sun Urn | Dunesea, Pyre | In your claims the weather feels 6 °C milder, in heat as in cold | 3 °C |
| Seed Reliquary | Snowpine, Shiverfjord, Breezespire | In your claims, plants from a kindred climate grow at 50% instead of 25% | 37.5% |
| Prospector's Idol | Deepeye, Marblehold, Skerry | ×1.25 coal, iron, copper and gold ore broken in your claims | ×1.12 |
| Drowned Bell | Coralmere, Wreckers | Luck, and water breathing under water, in your claims | the same |
| Bog Lantern | Blackmere, Mirewood | +6 claim chunks, +1 per citizen | +3 chunks |
| Pale Censer | Palehollow | A war declared on you waits 6 more hours | 3 hours |
| Grove Antler | Westwood | Era costs ×0.92 | ×0.96 |

Relic effects add to your [path's](paths.md). Milder weather is measured toward the comfortable range of 12 to 24 °C and never pushes you past it (see [Temperature and clothing](temperature.md)).

## See also

- [Drops and artifacts](drops.md)
- [Countries and eras](countries.md)
- [Country paths](paths.md)
- Source: [ucucraft-countries](https://github.com/ucucraft/ucucraft-countries) (`relics.yml`)
