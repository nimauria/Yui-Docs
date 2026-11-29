# Working with tickets

Tickets give your community one support inbox across Discord, TeamSpeak and the Console. A ticket belongs to the
**workspace**. A Discord private thread is only the place where its conversation can happen, never the ticket itself.
To set up how members open tickets, see the [Tickets module](../modules/tickets.md).

## Where tickets come from

| Source | How |
| --- | --- |
| Discord | A member runs `/ticket`, and Yui opens a private thread for it. |
| TeamSpeak | A member types `!ticket <subject>`. |
| Console | Staff create a ticket themselves, for example for a request that arrived elsewhere. |

Each ticket gets a number (`#42`), a subject, a status, a priority and optionally a category and an assignee.

## Statuses and priorities

| Status | Meaning |
| --- | --- |
| **open** | Needs staff attention. |
| **pending** | Waiting for the member or a third party. |
| **closed** | Done. It can be reopened by changing the status. |

Priorities: **low**, **normal** (default), **high**, **urgent**.

## In the Console

Staff with ticket access (owner, administrator, moderator, support) can:

- filter tickets by status and open a ticket to see its full conversation;
- **reply**: on Discord, the reply is posted into the ticket thread as *Name (staff)*. The Console shows whether it was
  delivered;
- add **internal notes**, which only staff can see and which are never sent to the platform;
- change the **status**, **priority** and **category**, and **assign** the ticket to a workspace member;
- close a ticket with a reason;
- download a **transcript** as a text file, with or without internal notes.

Viewers can read tickets but not change them. Every change is recorded in the audit log.

## On Discord

- Messages in the ticket thread are copied to the Console when *Copy thread messages to the dashboard* is on.
  Attachments are counted, not stored.
- The member, staff (members with Timeout Members, or one of the ticket staff roles) can close the ticket with the
  **Close ticket** button or `/close [reason]` inside the thread.

## On TeamSpeak

TeamSpeak has no threads. In Yui 0.1, `!ticket` records the ticket for staff, and staff follow up with the member
directly, for example by private message in TeamSpeak. Replies written in the Console stay on the ticket and are not
relayed to TeamSpeak.

## Limits

- *Open tickets per member* (default 2) stops a member from opening many tickets at once.
- The number of **categories** depends on your plan. See [Plans](../plans.md).

## Data

Ticket conversations are stored so staff can work on them. They are part of the workspace's data export and are
deleted with the workspace. See [Privacy and your data](../privacy.md).
