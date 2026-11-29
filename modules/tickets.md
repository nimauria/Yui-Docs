# Tickets

`yui.tickets` · Discord and TeamSpeak · **Free** (number of categories capped by plan)

Members open support tickets from Discord or TeamSpeak. Staff handle every ticket in one place, the Yui Console,
whatever platform it came from. A ticket belongs to your workspace. A Discord thread is only where the conversation
happens.

For the staff side (statuses, priorities, assignment, internal notes, transcripts) see the guide
[Working with tickets](../guides/tickets.md).

## Commands

| Command | Who | What it does |
| --- | --- | --- |
| `ticket [subject]` | everyone | Opens a ticket. Cooldown 30 s. |
| `close [reason]` | staff, or the person who opened it | Closes the ticket. Use it inside the ticket thread. |

## How it works

**Discord**

1. A member runs `/ticket I can't access the events channel`.
2. Yui opens a **private thread** `ticket-<number>` in the ticket channel, adds the member, pings the staff roles you
   chose and posts the opening message with a **Close ticket** button.
3. Messages in the thread are copied to the ticket in the Console when **Copy thread messages** is on. Staff can reply
   from the thread or from the Console, and Console replies are posted into the thread.
4. Staff (members with Timeout Members, or one of the staff roles) or the opener close the ticket with the button or
   `/close`. The transcript stays in the Console.

If no ticket channel is set, or Yui cannot create the thread, the ticket is still recorded and visible in the Console.

**TeamSpeak**

- A member types `!ticket <subject>`. The ticket is recorded for staff in the Console.
- TeamSpeak has no threads, so in Yui 0.1 the conversation does not continue in TeamSpeak chat through Yui. Staff
  follow up with the member directly. Replies written in the Console are kept on the ticket but are not relayed to
  TeamSpeak.

Each member can have at most *Open tickets per member* open at once (default 2).

## Settings

| Setting | Default | Limits | Notes |
| --- | --- | --- | --- |
| Ticket channel (Discord) | not set | | Tickets open as private threads here. |
| Staff roles to notify | none | up to 10 | Pinged in new tickets, and allowed to close tickets. |
| Categories | none | up to 25, 40 characters each | Assigned by staff in the Console. **Capped by plan** (`tickets.categories`). |
| Open tickets per member | 2 | 1–20 | |
| Opening message | `Thanks {user}! Staff will be with you shortly.` | 1000 characters; template | |
| Copy thread messages to the dashboard | on | | Discord. |

### Placeholders for the opening message

| Placeholder | Value |
| --- | --- |
| `{user}` | Mention of the member |
| `{user.name}` | Display name |
| `{number}` | Ticket number |

## Permissions Yui needs

Discord: Create Private Threads, Send Messages in Threads, Manage Threads and Embed Links in the ticket channel.
Copying thread messages needs Discord's message-content access, which Nimauria configures for Yui.

## Privacy

Ticket messages are stored so staff can work on them and keep a transcript. They are included in workspace data
exports and removed with the workspace. See [Privacy and your data](../privacy.md).
