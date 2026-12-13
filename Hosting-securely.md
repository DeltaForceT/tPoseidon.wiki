# Hosting securely

If only you and your home network play, you can skip this page. Once your server is open to the internet, people you do not know can reach it, and a few of them will try to knock it over. This page is about keeping it up.

## What tPoseidon handles, and what it cannot

Every tPoseidon server runs a **connection guard**. It watches each address that connects and cuts off the ones that misbehave: too many connections, connections that never log in, junk or oversized packets, packet floods and password guessing. Addresses that keep doing it get banned for a while. Normal players never notice it.

The guard cannot stop a volumetric DDoS. That is when someone points a botnet at your address and fills your internet line with garbage. The traffic never needs to reach tPoseidon to hurt you. No program on the PC can fix that, because the damage happens on the wire.

The only real answer is protection in front of your server:

- **A host with DDoS filtering.** Many hosting companies that rent servers filter floods at their network edge. This is the simplest option.
- **A TCP proxy service.** It takes the traffic, filters it, and passes the clean connections on. Your real address stays hidden. Read "Behind a proxy" below.

### Do not host from your home connection

Your home IP ends up in every player's client, so anyone can find it. If someone floods it, your whole household loses its internet. A home address also tends to change, which breaks things for players. Rent a small server instead. A modest machine is enough for a community server.

## Open only the client ports

| Port | Server |
|---|---|
| 9980 | Lobby (login) |
| 10006 | Channel (character select) |
| 13336 | System (chat, friends, party, guild) |
| 22006 | Game server 1 |
| 23006 | Game server 2 |
| 9990 | Item shop and web port, only if the item shop is on |

These are the defaults. `tposeidon status` shows yours. Allow incoming TCP on these ports and block everything else. See [Choosing who plays](Choosing-who-plays) for the steps in Windows Firewall and on your router.

Do not open the Master server port (16646). The Master server and the links between the servers listen on 127.0.0.1 only.

## Keep PostgreSQL local

The database must only be reachable from the PC itself.

- Keep `listen_addresses = 'localhost'` in `postgresql.conf`.
- Do not add `host ... 0.0.0.0/0` lines to `pg_hba.conf`.
- Never open port 5432 in your firewall.
- Use a long password for the `postgres` admin login. tPoseidon's own login can only touch its own database.

To look at the database from another PC, use an SSH tunnel instead of opening the port.

## HTTPS for the web port

The web port (9990 by default) carries the item shop. It also carries the login of players who use the launcher or `tposeidon play --server`. **The player's password travels to this port.** Over plain HTTP, anyone on the path can read it. So when your server is public, serve the web port over HTTPS.

1. Get a certificate for your domain, as a file that the server PC can read.
2. Give the item shop an `https` address in the environment variable `MT_WEBSHOP_URLS`, for example `https://play.example.org:9990`.
3. Give the certificate to the web server with the standard ASP.NET Core settings, as environment variables:
   - `ASPNETCORE_Kestrel__Certificates__Default__Path` = the path of your certificate file
   - `ASPNETCORE_Kestrel__Certificates__Default__Password` = its password
4. Restart the servers.
5. Tell your players the secure address:
   - in the server file: `tposeidon server-file --web-url https://play.example.org:9990`,
   - in `tposeidon play --server <address> --account <name> --web-url https://play.example.org:9990`,
   - in the launcher you build: use the secure web address in the **Connection** step.

The login pass is tied to the address that the web port sees. A proxy that hides the player's real address makes the lobby refuse the pass.

## The connection guard settings

The guard is on by default. Its settings are in the `security` section of `tposeidon.json`, next to the program. tPoseidon writes the whole section with every default filled in each time it saves that file (setup does, and every start does). So you can see and change all of them there.

After you change a setting, restart the servers: `tposeidon stop`, then `tposeidon start`. If a value cannot work (a limit of zero, or a range that is not a range), `tposeidon start` refuses and tells you which one. To go back to the defaults, remove the `security` section.

Loopback (127.0.0.1) is always allowed and never limited. Put other addresses that you trust in `trustedAddresses`, for example an admin's fixed IP or your own LAN. Use a range like `"10.0.0.0/8"` for a whole network.

### Limits

| Setting | Default | What it does |
|---|---|---|
| `enabled` | `true` | Turns the whole guard on or off. |
| `trustedAddresses` | `[]` | Addresses or ranges that are never limited or banned. |
| `maxConnectionsPerAddress` | 32 | Open connections one address may hold on one server. |
| `newConnectionsPerAddressBurst` | 20 | New connections one address may open at once. |
| `newConnectionsPerAddressPerSecond` | 1 | How fast that allowance comes back. |
| `maxConnections` | 4000 | Connections per server in total. |
| `maxPendingHandshakes` | 512 | Connections per server that have not logged in yet. |
| `handshakeTimeoutSeconds` | 30 | A connection that sends nothing valid in this time is closed. |
| `loginTimeoutSeconds` | 120 | A connection that has not logged in by then is closed. |
| `idleTimeoutSeconds` | 600 | A logged-in channel connection that goes silent this long is closed. Game connections have no idle limit. `0` turns it off. |
| `partialFrameTimeoutSeconds` | 15 | A connection that leaves a packet half-sent this long is closed. |
| `maxFrameBytes` | 16384 | Largest packet a client may send. Real ones are under 1 KB. |
| `packetBurst`, `packetsPerSecond` | 400, 60 | Packets per connection at once, and the steady rate. |
| `opcodeBurst`, `opcodePacketsPerSecond` | 60, 10 | The same for any single kind of packet. |
| `opcodeAllowances` | movement, NPC dialog, chat | Packet kinds that players send a lot get more. |

A connection that goes past these limits, or sends a packet that does not decrypt, is closed at once.

### Logins

- After 3 wrong passwords in a row, the server waits before it answers: 1 second, then 2, 4, 8 and at most 16 (`loginFailuresBeforeDelay`, `loginDelayMaxSeconds`).
- 10 failures on one account (`accountLockoutFailures`) or 30 from one address (`addressLockoutFailures`) within 15 minutes (`loginFailureWindowMinutes`) lock that account or address for 15 minutes (`lockoutMinutes`). While locked, the login is refused without checking the password.
- The client sees the same thing it sees for a wrong password.

### Bans

- An address gets strikes when it breaks a limit: 1 for things that can happen by accident, 5 for things a real client never does.
- 10 strikes within 60 seconds (`strikesBeforeBan`, `strikeWindowSeconds`) ban the address for 5 minutes (`banMinutes`).
- Each next ban doubles, up to a day (`banMaxMinutes`). A day without a ban (`banForgetHours`) starts the count over.
- A ban refuses new connections from that address on every server. Players who are already in the game stay in.

### The item shop

The shop has its own limits: 120 requests at once and 20 per second per address (`requestBurst`, `requestsPerSecond`), and request bodies up to 1 MB (`maxRequestBodyBytes`). It shares bans and the allow list with the game servers.

### Logs

Each incident gets one short line in that server's log. At most once per address and kind every 30 seconds, and 20 lines every 10 seconds (`incidentLogIntervalSeconds`, `incidentLogLinesPerTenSeconds`). An attack cannot fill your disk. When lines are skipped, a summary says how many.

## Ban and allow addresses

```
tposeidon security
```

shows what each server's guard sees: connections, what it refused or closed and why, the blocked addresses with how long they are blocked, the allow list and the latest incidents.

```
tposeidon security ban 203.0.113.9
tposeidon security ban 203.0.113.0/24 --minutes 60 --reason "spam bots"
tposeidon security unban 203.0.113.9
tposeidon security allow 198.51.100.4 --reason "admin at home"
tposeidon security disallow 198.51.100.4
```

| Command | What it does |
|---|---|
| `ban <address\|range>` | Blocks an address or range on every server. `--minutes <n>` limits the time. Without it, the ban lasts until you unban. `--reason <text>` keeps a note. |
| `unban <address\|range>` | Lifts manual and automatic bans on that address. It also forgets its strikes and login lockouts. |
| `allow <address\|range>` | The address is never limited or banned. |
| `disallow <address\|range>` | Takes the address off the allow list. |

Running servers pick these up within a few seconds. You do not restart anything.

In the panel, press **Security** and open the page **Connection guard**. It shows the servers, **Blocked addresses** (with an Unban button for each), a box to ban an address (for 1 hour, 1 day, 1 week or until unbanned), **Always allowed** and **Recent incidents**.

The lists are kept in `run/security/bans.json`.

## Behind a proxy

If players connect through a TCP proxy service, every connection reaches tPoseidon from the proxy's addresses, not the players'. The guard then sees a few addresses with hundreds of players behind each. Its per-address limits would hit real players. tPoseidon does not read the original address from the proxy. You have two options:

- Raise `maxConnectionsPerAddress`, `newConnectionsPerAddressBurst`, `maxPendingHandshakes` and `addressLockoutFailures` well above your player count. The guard still checks packets, timeouts and account lockouts, but it cannot tell one player from another. Be careful with bans: banning the proxy's address shuts everyone out.
- Or put the proxy's address ranges in `trustedAddresses`. Trusted connections skip the guard completely. This only makes sense if the proxy does its own per-player filtering.

Either way, set the public address in setup to the proxy's address, because the servers give that address to the client when it moves from the lobby to the channel and game servers. The proxy must forward every client port in the table above.

## Keep your keys and files safe

- **`tposeidon.json`** holds the database password. Keep it to yourself. Do not post it, and remove the password before you share it.
- **The launcher signing key** (`launcher-signing-key.json` in your tPoseidon folder). Whoever has it can push files to your players' launchers. Keep it private. It is copied into your backups, so keep the backups private too. If you think someone has it, change it: `tposeidon launcher rotate-key --yes`. See [Making your own launcher](Making-your-own-launcher).
- **Making accounts from the game** (`TPOSEIDON_OPEN_REGISTRATION=1`) lets anybody who can reach your server make accounts. Leave it off unless you want that.
- **Passwords** of players travel to your web port. Use HTTPS.
- **Updates**: only publish your own files to players, never the original game files.
- **Security problems**: if you find a way to crash a server from outside, read another player's data or log in without the password, do not post it in public. Use the "Report a vulnerability" button in the Security tab of the repository: https://github.com/DeltaForceT/tPoseidon/security

Only the latest version gets fixes, so keep your server updated. See [Updating and backups](Updating-and-backups).
