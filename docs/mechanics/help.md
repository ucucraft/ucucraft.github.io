# Help and tickets

When something goes wrong, open a ticket and choose what it is about: a bug, country progression, a rules question, a player report, an appeal or something else. Open it in game with `/ticket create`, or message the server's help desk bot in Telegram. That works even if you can't join, for example to appeal a ban. Staff answer in game and in Telegram.

## Ticket types

| Type | What to write |
|---|---|
| **Bug** | What happened, what you expected, where (coordinates) and how to make it happen again. Add a screenshot |
| **Country progression** | Your country and what's stuck: an era requirement, a claim, the vault, a path or diplomacy. Staff-checked [era buildings](countries.md#buildings) arrive this way too |
| **Rules question** | Your question |
| **Player report** | Who did what, where and when, with coordinates and screenshots |
| **Appeal** | Which punishment, when, and why it should be lifted |
| **Other** | What you need |

## In game

- `/ticket types` lists the types; click one to start the command.
- `/ticket create <type> <message>` opens a ticket, for example `/ticket create bug My boat sank at 120 64 -300`. Without a type it becomes **Other**.
- `/ticket list` shows your tickets and `/ticket view <id>` one of them with its replies.
- `/ticket comment <id> <message>` adds to it.

## In Telegram

Open a private chat with the server's help desk bot:

1. **New ticket** → pick a type → read the hint → send one message. A photo with a caption works too, for screenshots.
2. Staff replies arrive in the same chat. **Reply** (or a Telegram reply to any message about the ticket) adds to it, and replying to a closed ticket reopens it.
3. **My tickets** lists your tickets, open ones first.

If you linked Telegram when you [logged in](logging-in.md), the bot opens tickets as your Minecraft account, so they also show in `/ticket list`. Tickets you open in game send staff replies to your Telegram too. Without a linked account you can still open tickets under your Telegram name, so you can appeal even when you can't join.

## Commands

| Command | What it does |
|---|---|
| `/ticket create [type] <message>` | Open a ticket |
| `/ticket types` | The types and what to write |
| `/ticket list` | Your tickets |
| `/ticket view <id>` | One ticket with its replies |
| `/ticket comment <id> <message>` | Add a comment |

## See also

- [Logging in](logging-in.md): linking Telegram, which also lets the help desk bot know who you are
- Source: [ucucraft-tickets](https://github.com/ucucraft/ucucraft-tickets)
