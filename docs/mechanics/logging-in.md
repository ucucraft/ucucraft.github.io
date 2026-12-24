# Logging in

On your first visit you register a password and link your Telegram account. After that you choose how you log in: with your password, by pressing Approve on the message the server's bot sends you, or straight in from IPs you trust.

## First visit

1. You wait at spawn. Until you log in you can't move, chat, use commands or be hurt, and your inventory is hidden.
2. Register: `/register <password> <password>`.
3. Link Telegram: the chat shows a code and a link that opens the server's bot with the code filled in. Send it (or `/start <code>`) to the bot. Linking lets you in.
4. Accept the server's resource packs. They draw the server's items, mobs, menus and weather.

## How you log in

| Mode | What you do on each join |
|---|---|
| **Telegram** (the default) | Press **Approve** on the bot's message. It names the account, the server and your IP; **Deny** kicks whoever is trying |
| **Password** | Type `/login <password>` |
| **Trusted IP** | From an IP you trust you go straight in. Any other IP gets an Approve message, with **Approve and trust this IP** |

Change it with `/auth mode <telegram|password|ip>`. `/auth ip add` trusts the IP you're on now, and `/auth ip list` and `/auth ip remove <ip>` manage the rest.

## Sessions

Rejoining from the same IP within 10 minutes skips the login. `/auth logout` ends your session, for example on a shared computer.

## Staying safe

- After a password login the bot sends your Telegram a **Not me** button. Press it if it wasn't you: whoever is on is kicked, the session ends and your account switches to Telegram approval.
- Nobody can join with your name while you're online, even in different letter case.
- Someone typing your name sees neither your items nor where you were standing.

## Trouble

- **Forgot your password**: at the login prompt type `/auth forgot`, and approve on Telegram.
- **Telegram is down**: your password still works.
- **Lost your phone or Telegram account**: open a ticket through the [help desk](help.md), or ask staff.
- Message the bot anything to see which accounts are linked to your Telegram and how each logs in.

## Commands

| Command | What it does |
|---|---|
| `/register <password> <password>` | Register on your first visit |
| `/login <password>` | Log in with your password |
| `/auth mode <telegram\|password\|ip>` | Choose how you log in |
| `/auth ip [list\|add\|remove <ip>]` | Your trusted IPs |
| `/auth link` | Show the Telegram link code again |
| `/auth password <new> <new>` | Change your password |
| `/auth forgot` | Log in through Telegram when you forgot the password |
| `/auth logout` | End your session |

## See also

- [Help and tickets](help.md)
- Source: [ucucraft-auth](https://github.com/ucucraft/ucucraft-auth)
