# Commands

Every command a player can use, by system. Most of them also have a button in a menu: `/country` opens the country menu, and the class, weather and wardrobe menus open from it too. Staff commands aren't listed.

## Countries

| Command | What it does |
|---|---|
| `/country` (or `/c`) | Open the country menu |
| `/country create <name>` | Found a country, with you as leader |
| `/country invite <player>` · `/accept <player>` | Invite a player without a country · accept an invite (valid 60 s) |
| `/country leave` · `/country disband` | Leave · disband (leader) |
| `/country rename <name>` | Rename the country (leader) |
| `/country transfer <player>` | Hand the country to another citizen (leader) |
| `/country info [name]` · `/country list` · `/country registry` | The countries of the server |
| `/country promote` · `demote` · `kick <player>` | Move a lower-ranked citizen one rank, or exile them |
| `/country flag` · `/country flag design …` | Set the flag from the banner in hand, or design one (leader) |
| `/country claim [x z]` · `/country unclaim [x z]` | Claim or release a chunk |
| `/country move` | Path of War only: carry your land to where the leader stands |
| `/country map` | The land map |
| `/country vault` · `/country vault trust <player>` | The shared vault · let a citizen take from it |
| `/country era` | Era progress and what the next era needs |
| `/country building` · `/country building info` | Check the building you stand in · what the next era's buildings need |
| `/country ally invite\|accept\|disband\|list [country]` | Two-country alliances (leader) |
| `/country ally access <country> <none\|doors\|build\|containers>` | What an ally may do on your land |
| `/country alliance create\|invite\|accept\|leave\|info\|list\|claim` | Named alliances of several countries |
| `/country war <country>` · `/country peace <country>` | Declare war · offer or accept peace (leader) |
| `/country raid` | Whether your land can be raided right now, and your breach charges |
| `/country rating [player]` | Social rating of a player and their country |
| `/country ui size <0.5-1.5>` | Make your menu panel smaller or larger |

See [Countries and eras](countries.md).

## Paths

| Command | What it does |
|---|---|
| `/path` · `/path list` · `/path info <path>` | Your path · every path · one path's tiers |
| `/path choose <path>` | Pick the country's path (leader) |
| `/path pick <node>` · `/path tree [country]` | Spend a path point · show the branch tree |
| `/path respec` | Clear your branch picks |
| `/path use <ability> [player]` | Fire an unlocked path ability |

See [Country paths](paths.md).

## Skills

| Command | What it does |
|---|---|
| `/skills class` (or `/sk class`) | The class menu |
| `/skills class choose <class>` | Pick a class if yours was removed |
| `/skills class remove` | Forget your class |
| `/skills stance [assault\|guard]` | The Warrior stance |
| `/skills tree` · `/skills learn <skill>` · `/skills tree reset` | The skill tree in chat |

See [Skills and professions](skills.md).

## Weather, farming and the land

| Command | What it does |
|---|---|
| `/climate` · `/climate guide` | The weather panel · the field guide |
| `/climate info` · `/climate temp` | A reading in chat · the temperature broken down |
| `/climate hud [on\|off]` | Show or hide the season line |
| `/farm crops` · `/farm info` | Every crop · the crop you look at |
| `/growth` | Your region and belt, and what grows here |
| `/fish` · `/fish here` · `/fish records` | The fishing journal · the water you look at · records |

## Creatures and cosmetics

| Command | What it does |
|---|---|
| `/bestiary` | Every mob you've met, with its drops |
| `/wardrobe` · `/wardrobe preview` | Your worn hat and coat · see yourself as others do |

## Ships

| Command | What it does |
|---|---|
| `/blockships info` | Statistics of the ship you're on |
| `/blockships dismount` | Get off a ship if you're stuck |

## Combat

| Command | What it does |
|---|---|
| `/utils pvp add\|remove\|list [player]` | Sparring partners: hits between two players who added each other don't start combat tagging |

## Account and help

| Command | What it does |
|---|---|
| `/register <password> <password>` · `/login <password>` | Register · log in |
| `/auth mode <telegram\|password\|ip>` | How you log in |
| `/auth ip [list\|add\|remove <ip>]` · `/auth password <new> <new>` | Trusted IPs · change password |
| `/auth forgot` · `/auth logout` | Log in through Telegram · end your session |
| `/ticket create [type] <message>` | Open a ticket |
| `/ticket types` · `/ticket list` · `/ticket view <id>` | Ticket types · your tickets · one ticket |
| `/ticket comment <id> <message>` | Add to a ticket |
