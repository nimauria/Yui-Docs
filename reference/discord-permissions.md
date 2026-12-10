# Discord permissions explained

When you add Yui to a Discord server, Discord shows the permissions Yui requests. Yui asks for a fixed set of
permissions that its features need, and **never for Administrator**. An Administrator bot can do anything in your
server, including things no feature needs. Asking only for what is used limits the damage a bug or a compromised
token could cause.

| Permission | Used for | Modules |
| --- | --- | --- |
| **View Channels** | Seeing the channels you choose in settings (log, welcome, ticket, announcement channels) and the messages automod and leveling act on. | All |
| **Send Messages** | Replies, welcome and leave messages, logs, level-up announcements, scheduled announcements, custom command responses. | All |
| **Send Messages in Threads** | Posting in ticket threads. | Tickets |
| **Embed Links** | Rich messages (embeds) for cases, logs, ranks, panels. Without it, Yui falls back to plain text where possible. | Most |
| **Read Message History** | Working reliably in the channels and ticket threads Yui manages (Discord hides earlier messages from bots without it). Yui does not scan back through message history. | Tickets, Automod |
| **Manage Messages** | Deleting messages that break automod rules. | Automod |
| **Kick Members** | `/kick`, and automod when its punishment is set to kick. | Moderation, Automod |
| **Ban Members** | `/ban`, `/unban`, temporary bans, and automod when its punishment is set to ban. | Moderation, Automod |
| **Timeout Members** (Moderate Members) | `/timeout`, `/untimeout`, escalation, and the automod timeout punishment. | Moderation, Automod |
| **Manage Roles** | Automatic roles for new members, the role for accepting the rules, level rewards, self-assignable roles, temporary roles. | Welcome, Leveling, Roles |
| **Create Private Threads** | Opening each ticket as a private thread that only the member and staff can see. | Tickets |
| **Manage Threads** | Managing the private ticket threads Yui opens (for example creating them as not invitable, so members cannot add others). | Tickets |
| **Manage Channels** | Creating temporary voice rooms and deleting them once empty. | Voice rooms |
| **Move Members** | Moving a member into the room made for them. | Voice rooms |

Servers that added Yui before voice rooms existed are listed as missing these two until they are granted. Nothing else
is affected.

## What Yui does not ask for

- **Administrator**: never.
- **Manage Server**, **Manage Webhooks**: not needed by any current feature.
- **Mention @everyone, @here and All Roles**: Yui's messages never ping `@everyone`. Other mentions only notify people
  when a feature deliberately allows it, for example the new member in a welcome message, or the staff roles you choose
  for new tickets.

## If you remove a permission

Yui keeps working without a permission, but features that need it stop working in that server. The Console lists the
missing permissions for each connected server. Typical effects:

| Missing | Effect |
| --- | --- |
| Manage Messages | Automod cannot delete rule-breaking messages. It can still alert and punish. |
| Kick / Ban / Timeout Members | The matching commands and automod punishments fail and are reported. |
| Manage Roles | Automatic roles, rewards, self-assignable roles and temporary roles fail. |
| Create Private Threads | Tickets are still recorded and visible in the Console, but no thread is opened. |
| Embed Links | Messages that need embeds are reduced or fail. |

## Role hierarchy

Permissions are not enough on their own: Discord only lets Yui manage roles and members **below its own highest role**.
Place the Yui role above the roles it should assign and above the members it should moderate. See
[Connect a Discord server](../getting-started/connect-discord.md#role-position).

## Data access (gateway intents)

Some features need Discord to send Yui events that Discord treats as sensitive:

- **Server members** (joins and leaves): welcome messages, automatic roles, raid alerts, join and leave logs.
- **Message content**: automod content rules, leveling text XP, ticket thread mirroring, custom commands with a text
  prefix.

These are configured by Nimauria for the Yui application, not per server. Yui processes message content to apply your
rules. It does not store message content except where a feature states it, such as automod evidence on a moderation
case or messages in ticket threads. See [Privacy and your data](../privacy.md).
