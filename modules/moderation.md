# Moderation

`yui.moderation` · Discord and TeamSpeak · **Free (essential)**, available on every plan

Warnings, timeouts, kicks and bans with **numbered cases**, member history, automatic escalation and a log channel.
Every action, whether it comes from a command, automod or the Console, creates one case with an audit record, so you
always know who did what and why.

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `warn <member> [reason]` | `moderate` | Records a warning. May trigger [escalation](#escalation). |
| `timeout <member> <duration> [reason]` | `moderate` | Times the member out (Discord, up to 28 days). Not available on TeamSpeak. |
| `untimeout <member> [reason]` | `moderate` | Removes a timeout. |
| `kick <member> [reason]` | `kick` | Removes the member from the server. |
| `ban <member> [duration] [reason]` | `ban` | Bans the member, permanently or for `duration` (up to 365 days). |
| `unban <user> [reason]` | `ban` | Lifts a ban. `user` is the Discord user id or TeamSpeak unique identifier. |
| `case <number>` | `moderate` | Shows a case. |
| `history <member>` | `moderate` | Shows the member's last 15 cases. |

*Who* is the staff permission needed. On Discord these are your Discord permissions (Timeout Members, Kick Members, Ban
Members). On TeamSpeak they are the server groups you mapped in the connection settings. Replies are visible only to
you: ephemeral on Discord, a private message on TeamSpeak.

## Safety checks

- Yui refuses to act on itself, and on Discord on anyone whose highest role is at or above the moderator's or Yui's.
- When **Notify members** is on, the member gets a private message *before* a warning, timeout, kick or ban, so it still
  arrives after they are removed. Delivery is best effort, because members can block private messages.
- Temporary bans are lifted automatically when they expire. TeamSpeak expires them natively. On Discord, Yui lifts
  them itself.
- If an action fails (missing permission, member not found), the case is kept with status *failed* and the reason, so
  nothing silently disappears.

## Cases

Each case has a number (`#12`), the action, the member, the moderator (or the automod rule that fired, with its
threshold and observed value), the reason, any evidence, and a status: *applied*, *failed*, *expired* (a temporary
action that ended) or *revoked*.

In the Console, staff can browse and filter cases, take actions, and **revoke** a case that was a mistake, for example a
wrong warning. Revoking marks the record; it does not by itself unban or untime-out. Use `unban` or `untimeout` for
that.

## Escalation

With **Automatic escalation** on, Yui counts a member's **active warnings within the window** (default 30 days) after
each new warning. When the count *equals* a step's threshold, that step's action is applied once, with a case that
explains the escalation.

Default steps (escalation is off until you enable it):

| Warnings | Action | Duration |
| --- | --- | --- |
| 3 | timeout | 1 hour |
| 5 | kick | — |

Up to 5 steps. Actions: `timeout`, `kick`, `ban`. A ban step with a duration is a temporary ban. On TeamSpeak, use
`ban` or `kick` steps, because timeouts are not available there.

## Settings

### Notifications

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Notify members | on | | Private message to the member about actions taken against them. |
| Notification text | `You received a {action} in {server}: {reason}` | 500 characters; template | |
| Moderation log channel | not set | | Every case is posted here as it happens. |
| Require a reason | off | | Refuse moderation commands without a reason (unban/untimeout excepted). |

### Escalation

| Setting | Default | Limits |
| --- | --- | --- |
| Automatic escalation | off | |
| Count warnings within | 30 days | 1 hour – 365 days |
| Escalation steps | 3 → timeout 1h; 5 → kick | up to 5 steps; warnings 1–50; duration 0 – 365 days |

### Placeholders for the notification text

| Placeholder | Value |
| --- | --- |
| `{action}` | `warn`, `timeout`, `kick` or `ban` |
| `{reason}` | The reason given, or "No reason given." |
| `{server}` | Server name |
| `{user}`, `{user.name}` | The member's name |

## Permissions Yui needs

Discord: Timeout Members, Kick Members, Ban Members as used, plus Send Messages and Embed Links for the log channel.
TeamSpeak: kick and ban permissions for Yui's query login. See
[Discord permissions](../reference/discord-permissions.md) and
[Connect TeamSpeak](../getting-started/connect-teamspeak.md#permissions-yui-needs).
