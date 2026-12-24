# Fishing

Fishing on the Sundered Sea replaces vanilla fishing. Each of the 36 kinds of fish bites in its own water, region, climate, season, time of day, weather or sky event. Big fish fight back on a tension bar, rods follow your country's era, and bottles lead to treasure on the sea floor.

## Catching a fish

1. **Cast.** Your rod's era is checked against your country. How long the bite takes depends on the rod, the bait, the local stock and rain at the bobber.
2. **Bite.** The bobber dips and the action bar shows `! Bite !`. Reel in.
3. **What bit.** A roll picks treasure (more with luck), junk (less with luck) or a fish that lives in this water.
4. **Line check.** Every fish has a strength from 1 to 6 and every rod a line. One point over your line makes a hard fight. More than that snaps the line at once, and the message tells you how strong a line the fish needs.
5. **Fight.** Bigger fish open the tension bar. **Hold jump** (space, works in a boat too) to push the green zone toward the reel, let go to let it fall. Keep the fish marker ◆ inside the zone to fill the meter on the left. A full meter lands the fish; an empty one loses it and the bait. Reeling in early gives up.
6. **Landed.** Sized fish roll a weight. Most land light, and ★★★★ trophies are rare. The fish carries your name and where you caught it, and goes into your journal and the server records.

**Luck** raises treasure and every rarity above common. It comes from Luck of the Sea on the rod, the Luck effect (whales and Isleback turtles near your ship grant it), the rod itself and the bait.

## Rods

| Rod | Era | Line | Notes |
|---|---|---:|---|
| Fishing Rod (vanilla) | none | 2 | |
| Copper Fishing Rod | Copper Age | 3 | Bites come 8% sooner |
| Iron Reel Rod | Iron Age | 4 | Bites come 15% sooner |
| Gilded Lure Rod | Golden Age | 4 | +2 luck: the treasure rod |
| Deep-Sea Rod | Diamond Age | 6 | Bigger fish; the only rod that holds strength-6 legends |

## Bait

Hold bait in your off hand; one is used each time a fish bites.

- **Worms**: dig them from soil with a shovel, more often in rain.
- **Chum**: two sprats or minnows with bone meal. Fast bites, but it drains the stock.
- **Glow lure**: for deep water.
- **Live bait**: sprats, minnows, herring and lanternfish draw predators.

## Where fish live

Use `/fish here` while looking at water: it tells you the water type, depth, region, climate belt, season, time, the stock left, your line, luck and bait, and how many kinds can bite there.

| Rarity | Kinds and where to look |
|---|---|
| Common | Cod and herring at sea in the cold and temperate north; salmon in rivers (best in autumn); tropical fish on warm reefs; mackerel at sea; perch in rivers and lakes; sprats and minnows everywhere, as bait |
| Uncommon | Flounder and sea bass on coasts; brook trout and pike in cold lakes; catfish in warm swamps; red snapper and coral parrotfish on reefs; eels at dusk and night; blind cavefish in caves; oasis tilapia in Dunesea and Sunscar; lanternfish at night; pufferfish on warm reefs |
| Rare | Arctic char in polar waters; sturgeon in big rivers; halibut in cold seas; bluefin tuna far out at sea; ember carp in Pyre and Sunscar; golden carp in Aurum; geode loach in Geodehaven caves; blood piranha only during a Blood Moon |
| Epic | Swordfish in warm seas by day; storm marlin at sea in a storm; aurora char at night under an aurora; eclipse eel only during a solar eclipse |
| Legendary | Wreck grouper off the Wreckers; fjord kingfish in Shiverfjord and the Floes in autumn and winter; coral queen on Coralmere's reefs by day; abyss angler at sea at night |

## Stocks

Each 64-block patch of water holds a number of catches: 80 in the open sea, 20 in a lake. Every fish takes from it and it regrows over real hours, faster in spring and slower in winter. A thin stock bites slowly and hides rarer fish. The action bar warns at 35% and calls the water fished out below 10%, so move on.

## Treasure and sea charts

Treasure can be a regional good, a rune template, a message in a bottle, a class scroll or a sea curio. Fishing is the only source of the **Angler** (Lure) and **Mariner** (Luck of the Sea) templates, and it also gives the other water templates. Some waters give a local [class scroll](enchanting.md#where-scrolls-come-from).

Right-click a **message in a bottle** to turn it into a **sea chart** that marks a coffer 250 to 900 blocks away in unclaimed open water. Hold the chart for a compass on the action bar. Within 10 blocks the coffer appears on the sea floor with 3 to 5 treasure rolls. An emptied coffer disappears, and charts and coffers expire after a week.

## The field journal

`/fish` opens your journal: every kind, with your count, your best and the server record for those you've caught, and hints about where and when to look for the rest. Every 5 new kinds you discover pays treasure rolls. A new heaviest catch of a rare or better kind is announced to the server. `/fish records` lists the record for every kind.

## Cooking

Cod and salmon kinds cook in a furnace, smoker or campfire into cooked cod or salmon, one portion per few kilograms of weight: a 60 kg sturgeon gives eight cooked salmon. The result still counts for era payments that ask for cooked fish.

## Commands

| Command | What it does |
|---|---|
| `/fish` | Open the field journal |
| `/fish here` | Read the water you look at |
| `/fish records` | The heaviest catch of every kind |
| `/fish help` | List the commands |

## See also

- [Seasons and weather](seasons-and-weather.md)
- [World events](world-events.md): Blood Moon, eclipses and auroras
- [Ships and sailing](ships-and-sailing.md)
- Source: [ucucraft-items/fishing](https://github.com/ucucraft/ucucraft-items/tree/main/fishing)
