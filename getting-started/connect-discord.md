# Connect a Discord server

> Yui is in development and has not launched. These steps describe the planned flow. It has been tested against a
> Discord simulator, not yet against live Discord.

## Before you start

- You need the **Manage Server** permission in the Discord server, or you must own it.
- Sign in to the Yui Console with the **same Discord account** you will use to add the bot.
- The server must not already be connected to another Yui workspace.

## Add Yui to the server

1. In your workspace, open **Platforms** and choose to connect a Discord server.
2. Discord's authorisation screen opens. Pick the server and review the permissions. Yui asks for a fixed list of
   permissions and **never for Administrator**. See [Discord permissions explained](../reference/discord-permissions.md).
3. Confirm. You return to the Console, and the server appears under **Platforms**.

Yui then registers slash commands in the server for the modules you have enabled. Commands appear and disappear as you
enable or disable modules.

## After connecting

### Role position

Discord only lets a bot manage members and roles **below its own highest role**. In **Server Settings → Roles**, drag
the Yui role:

- **above** every role Yui should assign (automatic roles, level rewards, self-assignable roles, temporary roles);
- **above** the roles of members it should be able to time out, kick or ban.

Yui cannot act on the server owner or on members whose highest role is at or above its own. Staff using moderation
commands also need a highest role above the member they act on.

### Channel permissions

Channel overrides can take permissions away from Yui. Make sure Yui can **view** and **send messages** (and embed links)
in every channel you pick in module settings, such as log channels, welcome channels and the ticket channel.

### Missing permissions

The Console shows, for each connected server, which requested permissions Yui is missing and which features are
affected. Features that need a missing permission are unavailable on that server until it is granted. For example,
without **Manage Messages**, automod cannot delete messages.

## Who can use staff commands on Discord

Moderation and management commands check the member's **Discord permissions** in that server:

| Command needs | Discord permission |
| --- | --- |
| `moderate` (`/warn`, `/timeout`, `/case`, `/history`) | Timeout Members (Moderate Members) |
| `kick` (`/kick`) | Kick Members |
| `ban` (`/ban`, `/unban`) | Ban Members |
| `manage_roles` (`/temprole`) | Manage Roles |
| `manage_server` (`/xp`) | Manage Server |

Dashboard access is separate: see [Staff and roles](../guides/staff-and-roles.md).

## Disconnecting

Remove the server under **Platforms**, or kick Yui from the server. Removing the connection stops Yui from acting
there. Your workspace keeps its records (cases, tickets, leveling) unless you delete the workspace. See
[Privacy and your data](../privacy.md).
