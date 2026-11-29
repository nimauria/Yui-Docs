# Automod rules and safeguards

Automod protects your community around the clock. Automatic punishment can also go wrong, for example when a word list
is too broad or a threshold too low. Yui's automod is designed so that you can always see **why** it acted, and so
that a mistake cannot get out of hand. For the full list of settings see the [Automod module](../modules/automod.md).

## Principles

1. **Deterministic rules.** Every rule is a plain, documented threshold, such as "more than 6 messages in 5 seconds"
   or "a link to a blocked domain". There is no opaque scoring.
2. **Every action is explained.** Each deletion or punishment creates a [moderation case](../modules/moderation.md#cases)
   that records the rule, its threshold, the observed value and the message as evidence. Staff see it in the Console and
   in the moderation log channel.
3. **Proportionate by default.** Invite links and links outside an allow-list are only removed, never punished. Raid
   detection only alerts. The default punishment is a 10-minute timeout, not a ban.
4. **A safeguard against mass punishment.** See below.

## How a message is checked

Messages from bots, exempt roles and exempt channels, and private messages to Yui, are skipped. Every other message is
checked against the enabled rules in this order:

1. **Mention spam**: too many member and role mentions in one message.
2. **Links**: for each link, in this order: blocked or known scam domain → look-alike of Discord/Steam domains → invite
   link (if blocked) → domain not on the allow-list (if *Links* is `allowlist`).
3. **Prohibited words**: after normalising the text (case, character width and compatibility forms, invisible
   characters, common character swaps like `0` → `o`, `3` → `e`, `@` → `a`).
4. **Repeated messages**: the same text sent too often within the window.
5. **Message flood**: too many messages within the window.

The first rule that fires decides what happens:

| Outcome | Rules |
| --- | --- |
| Delete the message **and** apply the punishment | Mention spam, blocked/scam domain, look-alike domain, prohibited word, repeated message |
| Delete the message only | Invite link, link not on the allow-list |
| Apply the punishment only (nothing to delete) | Message flood |

The punishment is the one you choose: `warn`, `timeout`, `kick`, `ban`, or `none` to only delete. A member is punished
at most **once per minute**, so one burst of spam leads to one action, not ten.

## The safeguard

**Max automated punishments** (default 10) per **period** (default 1 minute) is a circuit breaker for the whole
community:

- When automod would exceed the limit, it **stops punishing** for the rest of the period.
- It posts **one** notice in the alert channel: *Safeguard engaged … Review the rules.*
- It **keeps deleting** rule-breaking messages, so a real spam wave is still contained.

A real raid may trip the safeguard. That is intended: a human should look at a situation in which many members are
being punished at once. If your community is large and busy, raise the limit carefully.

## Raids

**Raid detection never punishes anyone.** When more than *Joins* members (default 10) join within the window (default
30 seconds), Yui posts one alert so staff can respond, for example by enabling Discord verification or slow mode. Mass
joins can have innocent causes, such as a stream shout-out, so the decision stays with people.

## Tuning tips

- Start with **Punishment: warn** or **none** for a few days, and watch the alert channel and cases before switching to
  timeouts.
- Add staff and trusted roles to **Exempt roles**, and bot or spam channels to **Exempt channels**.
- Use **phrases** (with spaces) in the word list for multi-word matches. Single words match whole words only, so
  `ass` does not match `class`.
- Automod warnings count as active warnings for [Moderation escalation](../modules/moderation.md#escalation).
  Escalation steps are checked when a moderator issues a warning.
- On **TeamSpeak**, messages cannot be deleted, so automod acts on the member. Choose `warn`, `kick` or a short `ban`.
  `timeout` is not available there.

## If automod made a mistake

Find the case in the Console, **revoke** it and, if needed, lift the action with `unban` or `untimeout`. Then adjust the
rule that fired. The case shows which rule it was.
