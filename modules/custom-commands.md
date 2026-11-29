# Custom commands

`yui.custom-commands` · Discord and TeamSpeak · **Free** (number of commands capped by plan)

Create your own commands that answer with text or an embed, such as `!ip`, `!discord` or `!schedule`. Responses can
use placeholders. **There is no scripting**: a custom command can only send its response, so it cannot run code or
take actions.

## Running custom commands

| Platform | How |
| --- | --- |
| Discord | `/tag <name> [args]`, or type the command with the **Discord text prefix** (default `!`), for example `!rules2`. |
| TeamSpeak | Type the command with the connection's prefix, for example `!ip`. Works in Yui's home channel, server chat or a private message to Yui. |

Built-in module commands take precedence. If a custom command has the same name as a module command on TeamSpeak,
the module command runs.

Commands limited to staff (**Who can use it** other than `everyone`) must be run through `tag`: `/tag <name>` on
Discord, `!tag <name>` on TeamSpeak. That is where Yui checks the member's staff permissions. Typing a staff-only
command directly with the prefix does nothing.

## Settings

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Discord text prefix | `!` | up to 3 characters | Leave empty to use only `/tag` on Discord. |
| Commands | none | up to 500 | **Capped by plan** (`custom-commands.count`). |

Each command has:

| Field | Default | Limits | Notes |
| --- | --- | --- | --- |
| Name | `hello` | 32 characters | Lower-case letters, digits and `-`. |
| Response | `Hello {user}!` | 2000 characters; template | |
| As embed | off | | Discord. TeamSpeak shows plain text. |
| Cooldown per member | 5 seconds | 0 – 1 day | |
| Who can use it | `everyone` | `everyone`, `moderate`, `manage_messages`, `manage_server` | Staff permission required. |
| Platforms | `all` | `all`, `discord`, `teamspeak` | |

### Placeholders

| Placeholder | Value |
| --- | --- |
| `{user}` | Mention on Discord, nickname on TeamSpeak |
| `{user.name}` | Display name |
| `{user.id}` | Platform id |
| `{server}`, `{server.name}` | Server name |
| `{args}` | Text typed after the command (up to 200 characters) |

Example: name `ping-staff`, response `{user.name} needs help with: {args}`.

## Permissions Yui needs

Send Messages (and Embed Links for embeds). Prefix commands on Discord need Discord's message-content access, which
Nimauria configures for Yui. `/tag` works without it.
