# FAQ

## General

**Is Yui available yet?**
Not yet. Yui is in development (version 0.1). Its features are implemented and tested against platform simulators,
but they have not yet run on live Discord or TeamSpeak servers. Follow
[Yui-Community](https://github.com/nimauria/Yui-Community) for news.

**How much does it cost?**
Pricing has not been announced. There will be a Free plan that always includes essential moderation and protection,
and a Pro plan. See [Plans](plans.md).

**Can I host Yui myself?**
No. Yui is a hosted service operated only by Nimauria. The SDK and official modules are open source so you can see how
Yui works and contribute, but the Yui core is not available for self-hosting.

**Which platforms are supported?**
Discord, plus TeamSpeak 3 and TeamSpeak 6. One workspace can connect several servers on both platforms. The number
depends on your plan.

**What does "Yokoso" mean?**
*Yōkoso* (ようこそ) is Japanese for "welcome".

## Discord

**Why doesn't Yui ask for Administrator?**
Administrator lets a bot do anything in your server. Yui only asks for what its features use. See
[Discord permissions explained](reference/discord-permissions.md).

**Yui says it is missing a permission, or "Yui lacks the Discord permission for this".**
Check two things: that the permission is granted to the Yui role, and that the **Yui role is above** the roles and
members it should manage. Channel overrides can also remove permissions. See
[Connect a Discord server](getting-started/connect-discord.md#after-connecting).

**Slash commands don't appear.**
Commands are registered for the modules enabled in your workspace. Enable the module, then give Discord a moment to
refresh. Restarting the Discord app helps.

## TeamSpeak

**Yui can't connect to my TeamSpeak server.**
Yui connects over SSH query (port 10022) from the internet. On TeamSpeak 6 the query interface is off by default and
must be enabled. On TeamSpeak 3, `ssh` must be enabled in the query protocols. Check your firewall too. See
[Connect a TeamSpeak server](getting-started/connect-teamspeak.md).

**Can I use port 10011 (raw query)?**
No. Raw query is unencrypted, so your query password would cross the internet in plain text. Yui uses SSH only.

**Can I use the serveradmin login?**
Please don't. It gives full control of your whole server instance. Create a dedicated query login with only the
permissions Yui needs.

**Why doesn't Yui react to messages in my channel?**
On TeamSpeak, a query client only receives chat from the channel it is in. Set Yui's **home channel** in the
connection settings, or talk to Yui in a private message.

**Why is there no timeout on TeamSpeak?**
TeamSpeak has no timeout feature. Use a temporary ban, or a server group without talk power.

## Features

**Does Yui use AI to moderate?**
No. Automod uses deterministic, documented rules, and every action records which rule fired and why. See
[Automod rules and safeguards](guides/automod.md).

**Can automod ban my whole server by mistake?**
A safeguard stops automated punishments when too many happen in a short period, and posts a notice for your staff.
Raid detection only ever alerts.

**Does Yui read or store our messages?**
Yui processes messages to apply the rules you enable. It only stores message content for automod evidence and ticket
conversations. See [Privacy and your data](privacy.md).

**Can I move XP from another leveling bot?**
Yes. Owners and administrators can import standings (member id and XP) in the Console. Imports never lower anyone's
XP. See [Leveling](guides/leveling.md#managing-xp-in-the-console).

**Can I write my own module?**
You can propose one. Modules are reviewed and approved by Nimauria before they run on Yui. Customers cannot upload
code. See [For module developers](developers.md).

## Account and data

**How do I link my TeamSpeak identity?**
Send `!link` to Yui in a private message on TeamSpeak and enter the code in the Console. See
[Account linking](guides/account-linking.md).

**How do I export or delete our data?**
The workspace owner can do both under **Privacy & data** in the Console. See [Privacy and your data](privacy.md).

**How do I report a security problem?**
Privately, never in a public issue. See the [security policy](https://github.com/nimauria/Yui-SDK/blob/dev/SECURITY.md).
