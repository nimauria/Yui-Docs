# Privacy and your data

> **DRAFT: pending legal review.** This page describes how the Yui development release (0.1) handles data, to help
> communities evaluate it. It is **not** Yui's privacy policy, and it is not a contract or a legal commitment. The
> privacy policy, data-processing terms, retention periods and contact details will be published before launch and
> will take precedence over this page.

## What Yui stores

**Your Yui account** (people who sign in to the Console)

- Discord user id, display name and avatar link, from Discord sign-in.
- Linked TeamSpeak identities (unique identifier and nickname at the time of linking), if you link one.
- Sign-in sessions: a shortened IP address prefix and your browser's user-agent, for security.

**Each workspace** (your community)

| Data | Contents |
| --- | --- |
| Members and roles | Who can access the workspace in the Console, and their roles. |
| Connections | Server ids and names, settings, health. TeamSpeak query passwords are stored **encrypted**, never shown again, never exported and never logged. |
| Module settings | Your configuration of each module. |
| Moderation cases | Member id and name, action, reason, moderator, timestamps. For automod actions: the rule that fired and the triggering message (up to 1,000 characters) as evidence. |
| Tickets | Subject, status, priority, category, assignee, the conversation (including internal staff notes) and attachment counts. |
| Leveling | Per member and connection: XP, message count and voice time, and display name. |
| Module working data | For example poll votes (30 days), reminders until they are delivered, and ticket thread mappings. |
| Billing | Plan, subscription status and payment records (amount, currency, status). Card details are handled by the payment provider and are not stored by Yui. |
| Audit log | Who changed what in the workspace, and when. |

## What Yui does not store

- **Message content in general.** Yui reads messages to apply your rules (automod, leveling, custom commands, ticket
  threads), but only keeps content where listed above: automod evidence and ticket conversations. The logging module
  records *that* a message was deleted, never its content.
- Voice audio. Yui only sees who is in which voice channel, mute and deafen state and, on TeamSpeak, idle time.
- Your Discord password or token. Sign-in uses Discord OAuth with the `identify` and `guilds` scopes only.

## Data export

The workspace **owner** can download a full export under **Privacy & data** → **Download export**. It is a JSON file
containing the workspace, members, connections (without credentials), module settings, moderation cases, tickets and
their messages, leveling data, subscriptions, payment records and the audit log. Exports are limited to 3 per hour, and
each export is recorded in the audit log.

Module working data, such as poll votes, is not part of the export in Yui 0.1.

Leveling standings can also be exported separately per connection. See
[Leveling](guides/leveling.md#managing-xp-in-the-console).

## Deleting a workspace

The workspace **owner** can request deletion under **Privacy & data** → **Delete workspace**, confirming by typing the
workspace name. Cancel any paid subscription first. Then:

1. The workspace is **disabled immediately**. Yui stops acting on all its connections, and nobody can make changes.
2. The workspace's data is **permanently deleted** after a retention period. *The retention period will be stated in
   the privacy policy before launch.*

The deletion request is recorded in the audit log. Export your data first if you want to keep it.

Removing a single connection stops Yui on that server and deletes its stored credentials. The workspace's records for
that server (cases, tickets, leveling) stay until the workspace is deleted.

## Your Yui account

You can sign out of all devices and unlink TeamSpeak identities from your account page. *How to delete a Yui account
will be documented before launch.* Until then, contact Nimauria through
[Yui-Community](https://github.com/nimauria/Yui-Community).

## Members of a community

If you are a member of a Discord or TeamSpeak community that uses Yui and want to know what is stored about you, ask
the community's staff first: the community decides which modules it uses. *How members can contact Nimauria
directly about their data will be set out in the privacy policy.*

## Security

- All Console traffic is encrypted, and Yui connects to TeamSpeak only over SSH with a pinned host key.
- Workspaces are separated from each other, and every Console request is checked against your role in that workspace.
- Yui never requests Discord's Administrator permission.

To report a security issue, see the [security policy](https://github.com/nimauria/Yui-SDK/blob/dev/SECURITY.md).
