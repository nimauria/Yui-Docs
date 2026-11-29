# Role management

`yui.roles` · Discord and TeamSpeak · **Free** (number of self-assignable roles capped by plan)

Let members pick their own roles (Discord) or server groups (TeamSpeak), and give members a role for a limited time.

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `roles` | everyone | Discord: posts a **role panel** with one button per self-assignable role, which members click to add or remove the role. TeamSpeak: lists the self-assignable groups. |
| `role <name>` | everyone | Adds the self-assignable role or group with that label, or removes it if you already have it. |
| `temprole <member> <role> <duration>` | `manage_roles` | Gives the member the role and removes it automatically when the duration ends. |

Only roles listed as self-assignable can be toggled with `role` or the panel. On TeamSpeak, `temprole` takes the
server group id.

Temporary roles are removed by a scheduled job, which is retried if it fails, even if Yui restarts in between.

## Settings

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Self-assignable roles / server groups | none | up to 25 | Each has a **role or group**, a **label** (40 characters, used by `role <name>` and on the button) and a **description** (100 characters). **Capped by plan** (`roles.self-assignable`). |
| Panel title | `Pick your roles 🌸` | 100 characters | Discord. |
| Max temporary roles pending | 100 | 1–10000 | |

A Discord panel shows up to 25 buttons (5 rows of 5).

## Permissions Yui needs

Discord: Manage Roles, with Yui's role **above** every self-assignable or temporary role. TeamSpeak: permission to add
and remove clients to and from those server groups.

Do not make roles with moderation or administrative permissions self-assignable.
