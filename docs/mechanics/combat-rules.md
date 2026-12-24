# Combat rules

PvP is on in the wild and limited on country land. Logging out mid-fight kills you, fresh respawns are protected, and a few items are limited so fights stay fair. Proximity voice chat works with Simple Voice Chat.

## Where you can fight

- **The wild** (unclaimed land and the sea): PvP is always on.
- **Country land**: only countries **at war** can fight there. Members of the same country can't hurt each other on their own land.
- **Raids** follow their own rules; see [Diplomacy and raids](countries.md#diplomacy-and-raids).

## Combat tagging

Hitting a player, or being hit, tags you for **15 seconds**. A countdown shows on the action bar. Log out while tagged and you die where you stood, dropping your items.

Friends can spar without tagging: if two players add each other with `/utils pvp add <player>`, their hits don't start a tag. `/utils pvp list` shows your list and `/utils pvp remove <player>` takes someone off.

## Respawn protection

After you respawn, other players can't hurt you for **30 seconds**. The protection ends early when you put on armour or move more than 16 blocks from your respawn point. The action bar shows it.

## Item limits

| Item | Rule |
|---|---|
| Totem of Undying | You can carry **one**. Extra totems drop at your feet |
| Mace | Only **one** can be crafted on the whole server; the crafter is announced |
| Ender pearl | 10 seconds between throws |
| End crystals, beds and respawn anchors | Their explosions deal no damage |
| Golden apple | Cheaper: 4 gold ingots around an apple |

Some enchantments are capped everywhere; see [Enchanting](enchanting.md).

## Invisible kills

Kill someone while invisible and the death message hides your name and weapon.

## Voice chat

The server runs [Simple Voice Chat](https://modrinth.com/plugin/simple-voice-chat). Install the client mod to talk to players near you. An invisible player's voice comes out distorted to everyone nearby, so you hear something is there without knowing who. Players in their voice group hear them clearly.

## Commands

| Command | What it does |
|---|---|
| `/utils pvp add <player>` | Add a sparring partner (both must add each other) |
| `/utils pvp remove <player>` | Remove them |
| `/utils pvp list` | Your list |

## See also

- [Countries and eras](countries.md): war, peace and raids
- Source: [ucucraft-utils](https://github.com/ucucraft/ucucraft-utils)
