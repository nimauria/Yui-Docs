# Linking your TeamSpeak identity

Your Yui account is based on your **Discord** sign-in. If you also use TeamSpeak, you can link your TeamSpeak identity
to the same Yui account. Yui will then know that the Discord user and the TeamSpeak user are the same person.

Yui never links accounts by matching names. A link is only made when you prove that you control the TeamSpeak
identity, using a one-time code that Yui sends you privately in TeamSpeak.

## How to link

1. On the TeamSpeak server where Yui is connected, open a **private chat with Yui** (double-click Yui in the channel
   tree) and send:

   ```text
   !link
   ```

   (Use the server's command prefix if it is not `!`.) If you send `!link` in a channel, Yui asks you to send it
   privately instead, so your code stays private.

2. Yui replies privately with a **link code**, valid for **10 minutes**.
3. Sign in to the Yui Console with Discord, open **Your account**, and enter the code.
4. Your TeamSpeak identity now appears under your account's linked identities.

**Never share your code.** Anyone who enters it while signed in to their own account would link *your* TeamSpeak
identity to *their* Yui account. Nimauria staff will never ask for it.

## Good to know

- You can request up to 3 codes within 10 minutes. Each code works once.
- What is linked is your TeamSpeak **identity** (its unique identifier) on that server, not your nickname. If you use
  a different identity, link that one too.
- A TeamSpeak identity can be linked to only one Yui account. If it is already linked to another account, that link
  must be removed first.
- You can **unlink** a TeamSpeak identity from your account page at any time. Your Discord identity cannot be unlinked,
  because it is how you sign in.
- Linking and unlinking are recorded in the audit log.

## What linking is used for

In Yui 0.1, linking records that your Discord and TeamSpeak identities belong to the same Yui account. Leaderboards
stay separate per platform. Features that use linked identities will be documented on this page.

## Privacy

Linking stores your TeamSpeak unique identifier and the nickname you had when you linked, together with your Yui
account. See [Privacy and your data](../privacy.md).
