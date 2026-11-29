# Create a workspace

A **workspace** is your community in Yui. It owns your platform connections (Discord servers, TeamSpeak servers),
your module settings, moderation cases, tickets, leveling data, staff list and plan. Everything in Yui happens inside
a workspace, and workspaces are fully separated from each other.

## 1. Sign in with Discord

Open the Yui Console and choose **Sign in with Discord**. Yui asks Discord for two things only:

- `identify`: your Discord user id, name and avatar, to create your Yui account;
- `guilds`: the list of servers you are in, so Yui can show which servers you are allowed to connect.

Yui does not read your messages or act as you on Discord. Your Discord identity is how you sign in to Yui, and you
cannot unlink it from your account.

Sessions last up to 30 days and end after 7 days without activity. You can sign out of all devices from your account
page.

## 2. Create the workspace

Create a workspace and give it:

- a **name** (2–80 characters), usually your community's name;
- a **time zone**, used to show times in the dashboard.

You become the workspace **owner**. One account can own up to 10 workspaces.

## 3. Connect your platforms

A workspace can hold several connections, for example a Discord server and a TeamSpeak server for the same community.
The number of connections depends on your [plan](../plans.md).

- [Connect a Discord server](connect-discord.md)
- [Connect a TeamSpeak server](connect-teamspeak.md)

A Discord server or TeamSpeak virtual server can belong to **only one** workspace at a time. To move it, remove it from
the old workspace first.

## 4. Enable modules

Open **Modules**, enable what you need and adjust the settings. Every module works with safe defaults, so nothing
happens until a module is enabled, and most features also need a channel to be chosen. See the
[module reference](../modules/README.md).

Some modules depend on others. The dashboard tells you if one must be enabled first, or if another module still
depends on the one you are disabling.

## 5. Invite your staff

Add moderators and support staff under **Staff & permissions**. See [Staff and roles](../guides/staff-and-roles.md).

## Workspace settings

| Setting | Who can change it |
| --- | --- |
| Name, time zone | Owner, administrators |
| Members and roles | Owner, administrators (only the owner manages administrators) |
| Connections | Owner, administrators |
| Plan and billing | Owner |
| Data export and deletion | Owner |
| Ownership transfer | Owner, to an existing administrator |

If a workspace is suspended, for example after a payment dispute or abuse report, members can still view it but cannot
make changes.
