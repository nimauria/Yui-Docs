# Welcome & onboarding

`yui.welcome` · Discord and TeamSpeak · **Free**

Welcome and leave messages, private welcomes, automatic roles or server groups for new members, and a rules
acknowledgement that grants a role.

## How it works

**Discord**

- When a member joins, Yui posts the **welcome text** in the welcome channel. Only the new member is pinged.
- With **Private welcome** on, the member also receives the private welcome text as a direct message (if their privacy
  settings allow it).
- **Automatic roles** are given on join.
- With **Rules acknowledgement** on and a role chosen, `/rules` shows the rules with an **I accept the rules** button.
  Clicking it grants the role. This is a simple way to gate channels behind accepting the rules.

**TeamSpeak**

- Welcomes are always **private messages**: the welcome text, or the private welcome text if *Private welcome* is on.
  The welcome channel is not used.
- **Automatic server groups** are added on join.
- `!rules` shows the rules as text. There is no accept button, so use automatic groups instead.

Leave messages work on both platforms when a leave channel is set. Bots are ignored.

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `rules` | everyone | Shows the community rules (privately). |

## Settings

### Welcome

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Welcome message | on | | |
| Welcome channel | not set | | Discord only. Nothing is posted until set. |
| Welcome text | `Welcome to {server}, {user}! 🌸` | 1500 characters; template | |
| Send as embed | on | | Discord. |
| Private welcome | off | | Also send a private message. |
| Private welcome text | `Welcome to {server}! Type /rules (or !rules) to read the rules.` | 1500 characters; template | |

### Leave

| Setting | Default | Limits |
| --- | --- | --- |
| Leave message | off | |
| Leave channel | not set | |
| Leave text | `{user.name} has left {server}.` | 1000 characters; template |

### Roles and rules

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Automatic roles / server groups | none | up to 10 | Given to every new member. |
| Rules acknowledgement | off | | |
| Rules | three example rules | 3000 characters | Shown by `rules`. |
| Role granted on accepting the rules | not set | | Discord (needs buttons). |

### Placeholders

| Placeholder | Value |
| --- | --- |
| `{user}` | Mention on Discord, nickname on TeamSpeak |
| `{user.name}` | Display name |
| `{user.id}` | Discord user id / TeamSpeak unique identifier |
| `{server}`, `{server.name}` | Server name |

## Permissions Yui needs

Discord: Send Messages, Embed Links, and Manage Roles with Yui's role above the roles it assigns. Join and leave events
need Discord's server-members access, which Nimauria configures for Yui. TeamSpeak: send private messages, and add
clients to the chosen server groups.
