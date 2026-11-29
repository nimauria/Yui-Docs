# Server logging

`yui.logging` · Discord and TeamSpeak · **Free**

Posts member, voice and message-deletion events to a log channel. Moderation cases are logged by the
[Moderation](moderation.md) module's own log channel. Changes made in the Console are recorded in the workspace
**audit log**.

## What gets logged

| Event | Default | Notes |
| --- | --- | --- |
| Member joined | on | Name and platform id. |
| Member left / removed | on | Says whether they left or were kicked or banned. |
| Voice channel changes | off | Joined, left or moved between voice channels. |
| Deleted messages | off | Discord only. Records *that* a message was deleted, in which channel. **Yui does not store message content**, so the content is not shown. Deletions in the log channel itself are ignored. |

## Settings

| Setting | Default |
| --- | --- |
| Log channel | not set. Nothing is logged until set. |
| Member joins | on |
| Member leaves | on |
| Voice channel changes | off |
| Deleted messages (Discord) | off |

On **TeamSpeak**, Yui can only post channel messages in its home channel, so set the log channel to Yui's home channel.

Module settings are shared by all of a workspace's connections, and a channel belongs to one platform. In a workspace
with both Discord and TeamSpeak, events are logged only on the platform the log channel belongs to.

## Permissions Yui needs

Send Messages and Embed Links in the log channel. Join and leave logging on Discord needs Discord's server-members
access, which Nimauria configures for Yui.
