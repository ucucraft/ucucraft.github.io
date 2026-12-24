# Seasons and weather

The year has four seasons of 8 Minecraft days each, and the season follows the world clock, so sleeping moves it too. There is no global rain switch. Each world holds a few dozen weather systems (showers, fronts, thunderstorms, cyclones and fog banks) that drift across the map with the prevailing wind, so it can pour on one island while the next is in sun. Cyclones form only over warm open sea and weaken over land.

## The weather menu

`/climate` opens the weather panel: the local weather, the season, how warm it feels, shelter, wind, rain, cloud and visibility. The events card shows what's running nearby with live countdowns. **Four-day outlook** shows today and the next three days for your region. **Field guide** (or `/climate guide`) explains every weather system, event and climate effect, and how to build a greenhouse. `/climate info` prints a reading in chat.

The **season line** above your hotbar shows the season and the day; `/climate hud off` hides it.

## Seasons

| Season | What changes |
|---|---|
| Spring | Rain can make exposed ground slippery; petals drift; fresh, light grass and leaves |
| Summer | The hottest point is mid-summer; sprinting in the open costs extra hunger; fireflies; deep greens |
| Autumn | Stronger winds; falling leaves; orange and red leaves and straw-coloured grass |
| Winter | Snow can make ground slippery; flurries; dull olive grass and bare brown leaves |

Grass and leaves change colour with the season and fade into the next over its last two days. Jungles, deserts, swamps, badlands and cherry groves keep their own colours.

On slippery ground sprinting carries momentum and you slide; walking or sneaking avoids it, and Hobnail Boots ignore it.

## Daily outlook

At dawn each region gets a day's outlook: **fair**, **rainy**, **windy**, **misty**, **hot** (+4 °C) or **frosty** (−5 °C). Fair days leave the moving weather systems in charge. Outlooks don't switch at a region's border: across a band about 190 blocks wide, one side's rain thins as the other's fog thickens. The **Storm Glass** shows tomorrow's outlook.

## Weather systems

Weather comes from systems that move across the map:

- **Showers** and **fronts** bring rain, or snow where it's cold enough.
- **Thunderstorms** bring heavy rain, lightning and slowing winds.
- **Cyclones** form over warm open sea, spin around a calm eye with a violent eyewall, drift toward the poles and weaken over land.
- **Fog banks** roll in on the wind.

Rain and snow are sent to each player separately, so your neighbour on the next island can stay dry. Fog is real fog that thickens with distance and darkens at night: sea mist near coasts at dawn, biome fog in swamps, pale gardens and snowy slopes, rain mist, fog banks, and ash or sand during events.

**Wind** shows as streaks and falling leaves, and you can hear it. Walking with a strong wind under open sky is faster, and against it slower. The **Weather Vane** shows its direction.

## What weather does to you

| Condition | Effect (outdoors unless noted) |
|---|---|
| Storm | Slowness |
| Blizzard | Slowness II and Mining Fatigue, and you start to freeze |
| Cold (felt −8 °C or below, indoors too) | Mining Fatigue, and slow freezing |
| Heat (felt 33 °C or above) | Hunger and extra exhaustion |

See [Temperature and clothing](temperature.md) for staying warm or cool.

## Shore ice

In cold belts, coastal water near players freezes at −3 °C and thaws at +2 °C.

## Greenhouses

Crops grow by temperature too. A greenhouse helps: a flat glass ceiling 2 to 6 blocks above the crop, and walls of solid blocks, glass, panes or closed doors around a rectangle up to 11 × 11. Inside, the growing temperature is pulled most of the way to 22 °C. `/climate temp` inside, at crop height, checks the enclosure. The regional rules in [Natural resources](natural-resources.md) still apply.

## On the web map

The [web map](sundered-sea.md#the-web-map) has animated **Wind** and **Fog** layers in the style of a weather site, plus cyclones with their tracks and every running event.

## Commands

| Command | What it does |
|---|---|
| `/climate` | The weather panel |
| `/climate guide` | The field guide |
| `/climate info` | A reading in chat |
| `/climate temp` | Temperature broken into its parts, and growth here |
| `/climate hud [on\|off]` | Show or hide the season line |

## See also

- [Temperature and clothing](temperature.md)
- [World events](world-events.md)
- [Season and event creatures](../creatures/events/index.md)
- [Tools and instruments](../items/tools/index.md)
- Source: [ucucraft-weather](https://github.com/ucucraft/ucucraft-weather)
