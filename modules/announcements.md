# Scheduled announcements

`yui.announcements` · Discord and TeamSpeak · **Free** (number of announcements capped by plan)

Recurring messages: every few hours, daily at a set time, or weekly on a set day, in the time zone you choose. Each
scheduled run is sent **at most once**, even if Yui restarts or runs on several machines.

## Settings

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Announcements | none | up to 50 | **Capped by plan** (`automation.announcements`). |
| Skip if more than this late (minutes) | 30 | 1–720 | If Yui was unavailable at the scheduled time, a daily or weekly announcement is still sent if it is no more than this late. Otherwise that run is skipped. |

Each announcement has:

| Field | Default | Limits | Notes |
| --- | --- | --- | --- |
| Name | `announcement` | 40 characters | Give each announcement a **unique** name: it identifies the schedule. |
| Enabled | on | | |
| Channel | not set | | TeamSpeak: leave empty for a server-wide message, or use Yui's home channel. |
| Message | empty | 2000 characters; template | Empty messages are never sent. |
| As embed | off | | Discord. |
| Repeat | `daily` | `interval`, `daily`, `weekly` | |
| Every (minutes, interval mode) | 60 | 5–10080 | |
| Time (HH:MM) | `18:00` | 24-hour clock | Daily and weekly modes. |
| Weekday (weekly mode) | `monday` | | |
| Timezone | `Europe/London` | IANA name, for example `Europe/Berlin` or `America/New_York` | Daylight saving time is handled. An unknown time zone means the announcement never runs. |

**Interval** announcements use fixed time slots of *N* minutes, counted in UTC rather than from when you saved the
setting. A 60-minute interval posts once in every clock hour (UTC), usually right at the start of the hour. The first
post can come shortly after you enable the announcement, because the current slot has not been used yet.

### Placeholders

| Placeholder | Value |
| --- | --- |
| `{server}`, `{server.name}` | Server name |

## Permissions Yui needs

Send Messages (and Embed Links for embeds) in the chosen channels.
