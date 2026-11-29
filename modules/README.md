# Modules

Yui's features come as **modules** that you enable per workspace in the Console under **Modules**. Each module works
on every connected platform that supports it, and its settings apply to all of the workspace's connections.

All official modules are version 0.1.0 and support Discord and TeamSpeak.

| Module | What it does | Commands | Plan |
| --- | --- | --- | --- |
| [Moderation](moderation.md) | Warnings, timeouts, kicks and bans with numbered cases, history, escalation and logging. | `warn`, `timeout`, `untimeout`, `kick`, `ban`, `unban`, `case`, `history` | Free (essential) |
| [Automod](automod.md) | Automatic protection against spam, floods, mention spam, prohibited words, malicious links, phishing and raids. | — | Free (essential) |
| [Welcome & onboarding](welcome.md) | Welcome and leave messages, private welcomes, automatic roles or server groups, rules acknowledgement. | `rules` | Free |
| [Server logging](logging.md) | Member, voice and message-deletion events in a log channel. | — | Free |
| [Leveling](leveling.md) | Text and voice XP, level rewards, ranks and leaderboards. | `rank`, `leaderboard`, `xp` | Free, plus Pro features |
| [Tickets](tickets.md) | Support tickets from Discord or TeamSpeak, handled in the Console. | `ticket`, `close` | Free (plan limits) |
| [Role management](roles.md) | Self-assignable roles / server groups and temporary roles. | `roles`, `role`, `temprole` | Free (plan limits) |
| [Custom commands](custom-commands.md) | Text or embed responses with variables, cooldowns and permissions. No scripts. | `tag` | Free (plan limits) |
| [Scheduled announcements](announcements.md) | Recurring, time-zone-aware messages. | — | Free (plan limits) |
| [Community utilities](utilities.md) | Member information, polls and reminders. | `userinfo`, `poll`, `remind` | Free |

**Plan** shows how the module relates to Free and Pro. *Essential* modules are always available. *Plan limits* means
some lists, such as the number of custom commands, are capped by the plan. See [Plans](../plans.md).

## Using commands

- **Discord**: commands are slash commands, for example `/warn`. Discord shows the options as you type.
- **TeamSpeak**: type the command in chat with the connection's prefix (default `!`), for example
  `!warn Alice spamming in lobby`. Separate arguments with spaces, and put multi-word values in `"double quotes"`. The
  last text option, usually the reason, takes the rest of the line. `!help` lists the commands you can use.
- Durations are written with units: `30s`, `10m`, `2h`, `1d`, `1w`, or combined like `1h30m`.
- In the command tables, `<option>` is required and `[option]` is optional.

## Using settings

- Settings are validated when you save. Invalid values are rejected with a message next to the field.
- Every setting has a safe default. Nothing is posted anywhere until you choose a channel.
- **Templates**: texts marked *template* can contain placeholders such as `{user}` and `{server}`. Unknown placeholders
  are shown as written, so a typo like `{usr}` is easy to spot. Each module page lists its placeholders.
- **Pro settings** can be changed only while the workspace has Pro. After a downgrade, they keep their values but are
  inactive, and the module uses the default.
- **Lists capped by your plan** keep every item after a downgrade. Only the first items up to your plan's limit are
  active. Upgrading reactivates the rest.
- Two people editing the same module at once cannot overwrite each other. The second save is refused, and the
  Console asks you to reload.
- Channel, role and server-group pickers list what Yui can see on your connections. On TeamSpeak, "roles" are server
  groups.
- Module settings are **shared by all connections** in the workspace. A channel, role or server group belongs to one
  platform, so a setting that points to one only takes effect on that platform. For example, a Discord log channel
  receives Discord events, and TeamSpeak events are not posted there.

Modules are developed in [Yui-Modules](https://github.com/nimauria/Yui-Modules). Only modules reviewed and approved
by Nimauria run on Yui.
