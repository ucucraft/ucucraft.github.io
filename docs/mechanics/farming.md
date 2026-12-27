# Farming

Twelve crops grow on farmland across the Sundered Sea: rice and tea in the warm wet south, barley and flax in the cool north, cloudberries on the glacier. A crop grows fastest in its home lands, slowly in kindred climate belts and not at all anywhere else, and the weather at its spot speeds or slows it. Frost hurts young plants and storms can flatten tall ones. The harvest goes into dishes that warm you in winter or cool you in summer.

## The crops

| Crop | Kind | Home lands | Best °C | Notes |
|---|---|---|---|---|
| Rice | annual | Verdhollow, Mirewood, Blackmere | 22–32 | Needs water beside its farmland |
| Corn | annual | Heartland, Kharadun | 20–30 | Tall: storms can flatten it |
| Tomato | annual | Heartland, Lanternport, Emberleaf | 20–29 | |
| Chili | annual | Dunesea, Sunscar, Aurum, Rustreach | 24–34 | |
| Barley | annual | Stormcrown, Kharadun, Breezespire, Silverbirch | 10–20 | Hardy to −6 °C |
| Flax | annual | Silverbirch, Westwood, Lanternport | 12–22 | Spun into linen shirts |
| Lettuce | annual | Lanternport, Silverbirch, Heartland | 10–20 | The quickest: 3 days |
| Grapes | perennial | Aurum, Rustreach, Emberleaf | 18–30 | |
| Tea | perennial | Verdhollow, Emberleaf, Mirewood | 18–28 | Grows faster in fog |
| Coffee | perennial | Verdhollow, Emberleaf, Starfall | 22–30 | |
| Cranberries | perennial | Blackmere, Mirewood, Snowpine | 6–16 | Needs water beside its farmland |
| Cloudberries | perennial | Glacier, Snowpine, Shiverfjord, Floes | 2–12 | Hardy to −20 °C |

`/farm crops` lists them in game.

## Seeds and planting

- Breaking grass, dry grass, dead bushes or ferns sometimes (12%) drops the seed of a crop that's at home there. Crops from a kindred belt drop a quarter as often.
- Right-click farmland with seeds to plant. Planting is refused where the crop is foreign; away from home the action bar warns that it will be slow.

## Growing

A crop has four stages. How fast it moves through them depends on:

- **Temperature**: fastest in its best range, slower towards the edges.
- **Land**: full speed at home, a quarter in a kindred climate belt.
- **Water**: fully wet farmland or rain on it; dry farmland grows at about a third. Rice and cranberries also need water right beside their farmland, or they crawl along at 15%.
- **Light**: open sky or block light of 9 or more.

Right-click a growing crop to read its line: stage, percent, temperature and what's holding it back. `/farm info` shows the same for the crop you look at. Bone meal adds a fifth of the growth, less away from home.

## Weather

- **Frost**: on a night at or below its frost point, an exposed young annual loses a stage and a sprout dies. Ripe plants and perennials only stop growing. A **Frost Cloth** keeps frost off for 3 days.
- **Storms**: a storm can flatten tall corn by a stage.

Each of these happens to a plant at most once a day. See [Seasons and weather](seasons-and-weather.md).

## Harvest

- Right-click a ripe crop. Annuals give their produce and 1 or 2 seeds back and are gone. Perennials give produce and drop back to their fruiting stage.
- At home there's a 30% chance of one extra.
- Left-click pulls a plant up and gives its seed back.
- Farmland under a crop isn't trampled and doesn't dry out. Breaking the farmland drops the plant's seed.

Crops follow claims: you can only plant and harvest where you're allowed to build.

## The kitchen

Dishes from the harvest: rice bowl, chili stew, garden salad, roasted corn, hot tea, iced tea, coffee and barley bread. Hot tea, coffee and chili stew **warm** you; iced tea and garden salad **cool** you. See [Temperature and clothing](temperature.md).

## Commands

| Command | What it does |
|---|---|
| `/farm crops` | Every crop, its home lands and best temperature |
| `/farm info` | The status of the crop you look at |

## See also

- [Natural resources](natural-resources.md): how ordinary plants follow the land
- [Crops](../items/crops/index.md) · [Seeds](../items/seeds/index.md) · [Harvest](../items/harvest/index.md) · [Kitchen](../items/kitchen/index.md)
- Source: [ucucraft-farming](https://github.com/ucucraft/ucucraft-farming)
