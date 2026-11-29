# Automod

`yui.automod` · Discord and TeamSpeak · **Free (essential)**, available on every plan

Automatic protection against message floods, repeated messages, mention spam, prohibited words, malicious and
phishing links, invite links and raids. Automod is **deterministic**: every rule is a plain threshold check, and every
action it takes records which rule fired, the threshold and what was observed. There is no AI guessing.

For how the rules interact and how the safeguard protects your community from a misconfigured rule, see the guide
[Automod rules and safeguards](../guides/automod.md).

## Rules at a glance

| Rule | Fires when | Deletes message | Punishes |
| --- | --- | :-: | :-: |
| Mention spam | A message mentions more members and roles than the limit. `@everyone` or `@here` counts as reaching the limit on its own, so any further mention exceeds it. | yes | yes |
| Blocked domain | A link points to a built-in scam domain or one of your blocked domains (including subdomains). | yes | yes |
| Look-alike domain | A link's domain is one or two characters away from Discord or Steam domains (for example `dlscord.com`). | yes | yes |
| Invite link | *Block invite links* is on and a message contains a Discord invite. | yes | no |
| Allow-list | *Links* is `allowlist` and a link's domain is not allowed. | yes | no |
| Prohibited word | A message contains a listed word or phrase, including common disguises such as `h3ll0` and invisible characters. | yes | yes |
| Repeated message | The same message (3+ characters) is sent *Repeats allowed* times within the window. | yes | yes |
| Message flood | More than *Messages allowed* messages within the window. | no | yes |
| Raid detection | More than *Joins* members join within the window. | — | **alert only** |

Rules are checked in this order, and the first rule that fires decides. Bots, private messages, exempt roles and
exempt channels are never checked.

*Punishes* means the configured **Punishment** (`warn`, `timeout`, `kick` or `ban`) is applied through the
[Moderation](moderation.md) case system, with the rule's explanation. With Punishment set to `none`, automod only
deletes messages. Violations that delete nothing (message floods) are posted to the alert channel instead. A member is
punished at most once per minute for one burst. Every deletion is also recorded as a moderation case with the message
as evidence.

On **TeamSpeak**, messages cannot be deleted and there is no timeout, so choose `warn`, `kick` or `ban` as the
punishment there.

## Settings

### General

| Setting | Default | Limits |
| --- | --- | --- |
| Enabled | on | |
| Exempt roles / groups | none | up to 50 |
| Exempt channels | none | up to 100 |
| Alert channel | not set | Where alerts, raid warnings and safeguard notices go. |
| Punishment | `timeout` | `none`, `warn`, `timeout`, `kick`, `ban` |
| Timeout length | 10 minutes | 1 minute – 28 days |

### Floods

| Setting | Default | Limits |
| --- | --- | --- |
| Message flood protection | on | |
| Messages allowed | 6 | 2–50 |
| Within | 5 seconds | 2 seconds – 2 minutes |
| Repeated message protection | on | |
| Repeats allowed | 3 | 2–20 |
| Within | 30 seconds | 5 seconds – 10 minutes |
| Mention spam protection | on | |
| Mentions per message | 5 | 1–50 |

### Content

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Prohibited words | off | | |
| Prohibited words and phrases | none | up to 500 entries, 100 characters each | Single words match whole words only. Phrases with spaces match anywhere. |
| Links | `allow` | `allow`, `allowlist` | `allowlist`: only links to allowed domains are permitted. |
| Allowed domains | none | up to 200 | Subdomains are included. |
| Blocked domains | none | up to 500 | Added to Yui's built-in list of known scam domains. |
| Block invite links | off | | |

### Raids and safeguards

| Setting | Default | Limits |
| --- | --- | --- |
| Raid detection (alerts) | on | |
| Joins | 10 | 3–500 |
| Within | 30 seconds | 5 seconds – 1 hour |
| Max automated punishments | 10 | 1–200 |
| Per period | 1 minute | 10 seconds – 1 hour |

**Safeguard**: if automod would punish more than *Max automated punishments* members within *Per period*, it stops
punishing for the rest of the period, posts one notice in the alert channel and keeps deleting rule-breaking messages.
A rule that is set too strictly therefore cannot mass-punish your community.

**Raid detection never takes automatic action.** It alerts your staff once when the threshold is crossed, so they can
decide, for example, to enable verification or slow mode.

## Permissions Yui needs

Discord: Manage Messages (deletion), plus the permission for the chosen punishment (Timeout, Kick or Ban Members).
Automod's content rules need Discord's message-content access, which Nimauria configures for Yui. TeamSpeak: kick or
ban permissions for Yui's query login, as used.
