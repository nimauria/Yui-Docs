# Leveling: XP, rewards and seasons

This guide explains how levels are calculated and how to manage leveling in the Console. For commands and settings see
the [Leveling module](../modules/leveling.md).

## Levels

Going from level *n* to level *n + 1* takes **5n² + 50n + 100 XP**:

| Level | XP from the previous level | Total XP to reach it |
| --- | --- | --- |
| 1 | 100 | 100 |
| 2 | 155 | 255 |
| 3 | 220 | 475 |
| 5 | 380 | 1,150 |
| 10 | 955 | 4,675 |
| 20 | 2,855 | 23,850 |
| 50 | 14,555 | 268,375 |

Members start at level 0. With the default text settings (15–25 XP per message, at most once per minute), a member who
chats steadily earns about 20 XP per minute of activity. With default voice settings, a member earns 5 XP per minute in
a voice channel with others.

## Fair XP

- **Cooldown**: text XP is awarded at most once per cooldown per member, even when messages arrive at the same time.
- **No farming**: very short messages and repeated identical messages earn nothing. In voice, members need company, and
  by default they earn nothing while muted, deafened or (on TeamSpeak) idle.
- **Exclusions**: no XP in excluded channels or for excluded roles or groups. Bots never earn XP.
- **Multipliers** (Pro): roles or groups can earn more (or less) XP, for example 1.5× for supporters. A member with
  several multipliers gets the highest one.

## Leaderboards

Each connection has its own leaderboard: your Discord server and TeamSpeak server rank separately. Members see the top
10 per page with `/leaderboard`, and the Console shows the full board.

## Managing XP in the Console

Owners and administrators can:

- **Adjust XP** for a member, adding or removing it with a required reason. Members with the `manage_server` staff
  permission can do the same with the `xp` command. Adjustments are audited, and reaching a new level grants its rewards.
- **Start a new season**, which resets the leaderboard for a connection. Previous seasons are kept for historical
  statistics.
- **Export** the current season's standings (member id, XP) as JSON.
- **Import** standings, for example when moving from another bot: up to 50,000 entries of member id and XP. An import
  **never lowers** anyone's XP. If a member already has more XP, they keep the higher value.

## Rewards

Level rewards give a role or server group when a member reaches a level. If a member jumps several levels at once
(for example after an import or an adjustment), they receive every reward they qualify for. With **Keep only the
highest reward**, only the highest is kept and the lower reward roles are removed.

On Free, a limited number of reward levels are active. See [Plans](../plans.md). Rewards beyond the limit are kept and
become active again on Pro.
