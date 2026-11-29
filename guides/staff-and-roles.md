# Staff and roles in the dashboard

Yui has two separate kinds of staff permissions:

| | Controls | Set in |
| --- | --- | --- |
| **Workspace roles** | What a person can do in the **Yui Console**: settings, cases, tickets, billing. | Console → **Staff & permissions** |
| **Platform staff permissions** | Who can use staff **commands** on a server, such as `/warn` and `!ban`. | Discord: your Discord permissions. TeamSpeak: server groups mapped in the connection settings. |

A moderator on your Discord server does not automatically get access to the Console, and a Console member does not
gain powers on your servers.

## Workspace roles

| Permission | Owner | Admin | Moderator | Support | Viewer |
| --- | :-: | :-: | :-: | :-: | :-: |
| View the workspace | ✓ | ✓ | ✓ | ✓ | ✓ |
| View moderation cases | ✓ | ✓ | ✓ | | ✓ |
| Take moderation actions, revoke cases | ✓ | ✓ | ✓ | | |
| View tickets | ✓ | ✓ | ✓ | ✓ | ✓ |
| Work on tickets (reply, assign, close) | ✓ | ✓ | ✓ | ✓ | |
| View the audit log | ✓ | ✓ | ✓ | | |
| Configure modules | ✓ | ✓ | | | |
| Manage leveling (adjust XP, seasons, import/export) | ✓ | ✓ | | | |
| Manage connections | ✓ | ✓ | | | |
| Manage members | ✓ | ✓ | | | |
| Change workspace settings | ✓ | ✓ | | | |
| View billing | ✓ | ✓ | | | |
| Manage billing and plan | ✓ | | | | |
| Data export and workspace deletion | ✓ | | | | |

- Each workspace has exactly **one owner**, who is responsible for billing.
- Only the owner can add, change or remove **administrators**.
- The owner can **transfer ownership** to an existing administrator. Subscriptions stay with the workspace.
- To remove the owner, ownership must first be transferred.

## Adding members

1. The person signs in to the Yui Console with Discord **at least once**. Yui only adds people with a verified account
   and never creates accounts or merges identities from an unverified id.
2. An owner or administrator opens **Staff & permissions**, enters the person's **Discord user id** and picks a role.

Members can be removed, or have their role changed, at any time. Every change is recorded in the audit log.

## Platform staff permissions

Staff commands check the member's permissions **on the platform**:

| Staff permission | Discord | TeamSpeak |
| --- | --- | --- |
| `moderate` | Timeout Members | server groups you map to `moderate` |
| `kick` | Kick Members | groups mapped to `kick` |
| `ban` | Ban Members | groups mapped to `ban` |
| `manage_messages` | Manage Messages | groups mapped to `manage_messages` |
| `manage_roles` | Manage Roles | groups mapped to `manage_roles` |
| `manage_channels` | Manage Channels | groups mapped to `manage_channels` |
| `manage_server` | Manage Server | groups mapped to `manage_server` |

On TeamSpeak, open the connection in the Console and map server groups to each staff permission (up to 20 groups per
permission). See [Connect a TeamSpeak server](../getting-started/connect-teamspeak.md#step-4-map-staff-groups-and-set-the-home-channel).

`help` (`/help` or `!help`) shows each person only the commands they are allowed to use.

## Audit log

Every change made in the Console or by a staff action is recorded in the workspace audit log, including settings
changes, connections, members, moderation, tickets, leveling adjustments, data exports and deletion requests. The log
shows the last 30 days on Free and 365 days on Pro. See [Plans](../plans.md).
