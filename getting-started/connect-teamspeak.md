# Connect a TeamSpeak server

Yui supports **TeamSpeak 3** and **TeamSpeak 6** servers. It connects as a ServerQuery client over **SSH** (encrypted,
port **10022** by default), and appears on your server as a query client named *Yui*.

> Yui is in development and has not launched. TeamSpeak support has been implemented and tested against a ServerQuery
> simulator, not yet against live servers.

## What you need

- A TeamSpeak 3 or TeamSpeak 6 server that is **reachable from the internet** on its SSH query port. Yui is a hosted
  service and cannot reach servers on private or local networks.
- **SSH query enabled** on the server (see below).
- A **dedicated query login** for Yui. Do not use `serveradmin`.

### Why SSH and not raw (telnet) query

Raw query sends your query password and all traffic unencrypted across the internet. Yui therefore connects over SSH
only. Raw query is disabled in the hosted service. TeamSpeak 6 does not offer raw query at all.

## Step 1: enable SSH query

### TeamSpeak 6

On TeamSpeak 6 the query interface is **disabled by default**. Enable the SSH query interface with one of the
following, depending on how you run the server:

| Method | Setting |
| --- | --- |
| Command line | `--query-ssh-enable` (and optionally `--query-ssh-port 10022`) |
| Environment variable (for example Docker) | `TSSERVER_QUERY_SSH_ENABLED` (and optionally `TSSERVER_QUERY_SSH_PORT=10022`) |
| `tsserver.yaml` | `query` → `ssh` → `enable`, and `port` |

Then restart the server and allow TCP port 10022 through your firewall (and publish it, if you use Docker). Check the
TeamSpeak 6 server documentation for your version, because option names and accepted values (`1` or `true`) can change
between releases.

### TeamSpeak 3

TeamSpeak 3 servers (3.3 and later) support SSH query, but many installations only enable raw query. Make sure `ssh`
is listed in the server's query protocols. In `ts3server.ini` this is `query_protocols=raw,ssh` (or `ssh` only), with
the SSH port set by `query_ssh_port` (default 10022). The same settings exist as command-line parameters. Restart the
server and allow TCP port 10022 through your firewall.

## Step 2: create a dedicated query login

Yui needs its own query login with only the permissions it uses. Using `serveradmin` gives Yui (and anyone who obtains
the credentials) complete control of your server instance. If you connect with `serveradmin` anyway, the Console warns
you.

A practical way to do it:

1. **Create a server group for Yui**, for example *Yui*, on the virtual server. Give it the permissions in the next
   section and nothing more.
2. **Create a TeamSpeak identity for Yui** in your TeamSpeak client (a separate identity, not your own), connect with
   it and add it to the *Yui* server group.
3. While connected with that identity, **create a ServerQuery login**. In the TeamSpeak 3 client this is
   **Tools → ServerQuery Login**. Choose a username such as `yui`. TeamSpeak shows the generated password once, so copy
   it. A query login created this way acts with the permissions of that identity, which means the *Yui* group.

   Administrators can also create query logins from an administrator query session with the `queryloginadd` command,
   where their server version supports it.

### Permissions Yui needs

Grant only what the features you use require.

| Yui does | Why | Needed for |
| --- | --- | --- |
| View server info, channel list, server group list and client list; look up clients in the database | Show your channels and groups in the Console; resolve members | Everything |
| Register for server, channel and text notifications | Receive joins, leaves, moves and messages | Everything |
| Change its own nickname and join its home channel | Appear as *Yui*; receive channel commands | Everything |
| Send private, channel and server text messages | Replies, welcomes, announcements, logs | Most modules |
| Kick clients from the server | `!kick`, automod | Moderation, Automod |
| Create, list and delete bans | `!ban`, `!unban`, temporary bans | Moderation, Automod |
| Add and remove clients to server groups | Automatic groups, level rewards, self-assignable groups | Welcome, Leveling, Roles |

For server groups, Yui's group needs enough **member add/remove power** for every group it should assign, and its
**kick power** must be at least the needed kick power of the members it moderates. Keep administrator groups out of
Yui's reach.

## Step 3: add the connection in the Console

1. In your workspace, open **Platforms** → **Connect a TeamSpeak server**.
2. Fill in:

   | Field | Notes |
   | --- | --- |
   | Host | Your server's public host name or IP address. |
   | Query port | `10022` (SSH query). |
   | Virtual server | The **voice port** of the virtual server (for example 9987), or its server id. |
   | Nickname | How Yui appears (default `Yui`, up to 30 characters). |
   | Query username / password | The dedicated login from step 2. |
   | Command prefix | One or two of `! ? . $ % & + ~ -`. Default `!`. |

3. Choose **Validate connection**. Yui connects once and shows the server name, version (TeamSpeak 3 or 6), the server groups and
   channels it can see, and any warnings (for example, that you used `serveradmin`).
4. Check the **SSH host key fingerprint** shown, then save. Yui remembers the fingerprint and refuses to connect if the
   server's host key changes later, which protects against someone impersonating your server. If you reinstall the
   server or replace its key on purpose, re-validate the connection.

Your query password is stored encrypted, is never shown again in the Console, and is never written to logs. You can
replace the username and password at any time.

## Step 4: map staff groups and set the home channel

TeamSpeak has no built-in equivalent of Discord's moderation permissions, so tell Yui which **server groups** count as
staff. Under the connection's settings, map server groups to each staff permission:

| Staff permission | Allows (examples) |
| --- | --- |
| `moderate` | `!warn`, `!case`, `!history` |
| `kick` | `!kick` |
| `ban` | `!ban`, `!unban` |
| `manage_messages`, `manage_channels` | Custom commands restricted to these |
| `manage_roles` | `!temprole` |
| `manage_server` | `!xp` |

Members not in a mapped group cannot use staff commands.

Set a **home channel** as well. TeamSpeak only delivers channel messages to the channel a client is sitting in, so Yui
joins its home channel and reads and posts channel messages there. Private messages and server-wide messages work
anywhere.

## Using Yui on TeamSpeak

- Commands are typed in chat with the prefix: `!help` lists the commands available to you. Arguments are separated by
  spaces. Put multi-word values in `"double quotes"`. Members can be named by nickname or unique identifier, and
  durations are written like `10m`, `2h`, `1d`.
- Replies meant only for you arrive as private messages.
- Send `!link` to Yui in a **private message** to link your TeamSpeak identity to your Yui account. See
  [Account linking](../guides/account-linking.md).

### What works differently on TeamSpeak

| Feature | On TeamSpeak |
| --- | --- |
| Timeouts | TeamSpeak has no timeout. `!timeout` replies that it is not supported. Use a temporary ban (`!ban <member> 1h`) or a server group without talk power. |
| Message deletion | Not possible: TeamSpeak messages cannot be deleted, so automod acts on the member instead. |
| Embeds, buttons | Shown as plain text, and buttons are not available (for example the role panel and polls). |
| Welcome messages | Sent privately to the member. |
| Tickets | Opened with `!ticket` and handled in the Console. |
| Temporary bans | Native TeamSpeak temporary bans. |

## Troubleshooting

| Problem | Check |
| --- | --- |
| *Connection refused / timed out* | SSH query enabled? Port 10022 open in the firewall and, for Docker, published? Correct public host? |
| *Raw query is disabled* | Use the SSH query port (10022), not 10011. |
| *Login failed* | Username and password of the query login (not your TeamSpeak identity's nickname). |
| *Insufficient permissions* errors | Permissions of Yui's server group (see above). |
| *Host key changed* | Was the server reinstalled? If the change is expected, re-validate the connection. If not, investigate before reconnecting. |
| Channel messages not seen | Set the home channel; Yui only sees chat in the channel it sits in. |
