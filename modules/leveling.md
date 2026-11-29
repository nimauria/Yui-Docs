# Leveling

`yui.leveling` · Discord and TeamSpeak · **Free**, with Pro features

Members earn XP for chatting and for spending time in voice channels with others. They level up, earn reward roles or
server groups, and compete on a leaderboard. Anti-spam rules make XP hard to farm.

For how XP and levels are calculated, seasons, import/export and managing XP in the Console, see the guide
[Leveling: XP, rewards and seasons](../guides/leveling.md).

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `rank [member]` | everyone | Shows your level, progress to the next level, rank, total XP and voice minutes, or another member's. Cooldown 5 s. |
| `leaderboard [page]` | everyone | Top members, 10 per page, with a link to the full board in the Console. Cooldown 5 s. |
| `xp <member> <amount>` | `manage_server` | Adds XP (or removes it, with a negative amount). Audited. |

## How XP is earned

**Text** (on by default)

- Each qualifying message earns a random amount between the minimum and maximum (default 15–25 XP).
- At most once per **cooldown** (default 1 minute) per member.
- Messages shorter than the minimum length earn nothing (default 3 characters).
- Repeating the same message earns nothing.

**Voice** (on by default)

- Every minute, members in voice channels earn *XP per active voice minute* (default 5).
- By default only when **at least one other person** is in the channel, and not while **muted or deafened**.
- On TeamSpeak, members idle for longer than the idle limit (default 15 minutes) earn nothing.

**Never earning XP**: bots, private messages, excluded channels and members with excluded roles or groups.

Leaderboards are **per connection**: your Discord server and TeamSpeak server rank separately.

## Rewards

Add **level rewards** (level → role or server group). When a member reaches a level, Yui gives the reward. With
**Keep only the highest reward**, lower reward roles are removed when a higher one is earned.

Level-up announcements go to the level-up channel if one is set.

## Settings

### Text

| Setting | Default | Limits |
| --- | --- | --- |
| Text XP | on | |
| Minimum XP per message | 15 | 0–100 |
| Maximum XP per message | 25 | 0–200 |
| Cooldown | 1 minute | 10 seconds – 1 hour |
| Minimum message length | 3 | 0–200 characters |

### Voice

| Setting | Default | Limits |
| --- | --- | --- |
| Voice XP | on | |
| XP per active voice minute | 5 | 0–100 |
| Only with other people present | on | |
| No XP while muted or deafened | on | |
| Idle limit (TeamSpeak) | 15 minutes | 1 minute – 1 day |

### Exclusions

| Setting | Default | Limits |
| --- | --- | --- |
| No XP in channels | none | up to 100 |
| No XP for roles / groups | none | up to 50 |

### Rewards and announcements

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Level-up channel | not set | | No announcements until set. |
| Level-up text | `🌸 {user} reached level {level}!` | 500 characters; template | |
| Level rewards | none | up to 50 entries; level 1–1000 | **Capped by plan** (`leveling.rewards`). |
| Keep only the highest reward | off | | |

### Pro

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| XP multipliers | none | up to 20 entries; multiplier 0–5 | **Pro** (`leveling.multipliers`). Role or server group → multiplier, default 1.5. A member with several gets the highest. |

### Placeholders for the level-up text

| Placeholder | Value |
| --- | --- |
| `{user}` | Mention on Discord, nickname on TeamSpeak |
| `{user.name}` | Display name |
| `{level}` | The new level |

## Permissions Yui needs

Send Messages for announcements, and Manage Roles (Discord) or server group permissions (TeamSpeak) for rewards. Text
XP on Discord needs Discord's message-content access, which Nimauria configures for Yui.
