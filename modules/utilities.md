# Community utilities

`yui.utilities` · Discord and TeamSpeak · **Free**

Small everyday tools: member information, polls and reminders.

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `userinfo [member]` | everyone | Shows a member's id, account creation and join dates (where the platform provides them) and number of roles or groups. Private reply. Cooldown 3 s. |
| `poll <question> <options>` | everyone | **Discord only.** Starts a poll with 2–5 options separated by `\|`, for example `/poll question:Next game? options:Chess \| Go \| Shogi`. Members vote with buttons, see the current results privately and can change their vote. Cooldown 30 s. |
| `remind <in> <text>` | everyone | Reminds you after a duration, for example `/remind in:2h text:Stream starts`. Cooldown 5 s. |

Reminders are delivered as a private message. If that fails, for example because private messages are closed, Yui
posts the reminder in the channel where you set it. Reminders survive restarts.

Polls and votes are kept for 30 days.

## Settings

| Setting | Default | Limits |
| --- | --- | --- |
| Polls | on | |
| Reminders | on | |
| Longest reminder (days) | 30 | 1–365 |

## Permissions Yui needs

Send Messages and Embed Links.
