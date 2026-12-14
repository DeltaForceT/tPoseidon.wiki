# Troubleshooting and FAQ

Find your problem in the lists below. If it is not there, read "Where the logs are" and "How to report a bug" at the end of this page.

## First checks

1. Run `tposeidon status`. It shows the version, the client folder, the database state, every server with its port, and where the logs are.
2. Check that the database says "reachable". If not, start the PostgreSQL service (press the Windows key, type `services.msc`, find the service whose name starts with `postgresql`, start it).
3. Check that every server says "running". "starting or not answering" means that the process exists but its port does not answer yet.

## Setup and start

### Setup cannot connect to PostgreSQL

| Message | Fix |
|---|---|
| Nothing answered on localhost:5432 | PostgreSQL is not installed, not running, or uses another port. Start the service or give setup the right port. |
| Rejected the password | Wrong password for that login. |
| Refused the login from this computer | PostgreSQL does not allow password logins from this PC. Check `pg_hba.conf`. |
| Too old | Install PostgreSQL 14 or newer. |

### Setup says the servers are running

Stop the servers first: `tposeidon stop`, or the stop button in the panel. Then run setup again.

### A server does not start, or "port in use"

Another program may already use one of the ports. Run `tposeidon status` to see the ports. Change the port in **Settings**, **Network**, or close the other program. The client always uses lobby port 9980, so keep the lobby on 9980. Look at that server's log (see below).

### `tposeidon start` refuses and names a setting

A value in the `security` section of `tposeidon.json` cannot work, for example a limit of zero. Fix that value, or remove the `security` section to go back to the defaults.

### `tposeidon start` stops because the backup failed

The backup before an update did not work. The message says what is missing. Install PostgreSQL's tools (`pg_dump`), or make sure your Docker container runs and publishes the database port. To start anyway, run `tposeidon start --no-backup`. See [Updating and backups](Updating-and-backups).

### "The servers are running. Run 'tposeidon stop' first" when I back up

A backup needs stopped servers. Stop them, then back up.

## Players cannot connect

### It works for me, but not for my friends

Check these in order:

1. In setup, the audience must be "friends on my network" or "anyone on the internet", not "only this computer". Run `tposeidon status` and read the "Players" line.
2. The address must be one your friends can reach: your LAN address for a home network, your public address for the internet.
3. The Windows firewall must allow the ports (9980, 10006, 13336, 22006, 23006, and 9990 if the item shop is on).
4. For the internet, your router must forward the same ports to this PC.
5. Ask a friend outside your network to test. Testing your public IP from inside your own network often fails, even when everything is right.

All the steps are on [Choosing who plays](Choosing-who-plays).

### My public address changed

Home addresses can change after a router restart. Change it in **Settings**, **Network**, or use a domain name. Make a new server file and give it to your friends.

### The launcher says "The server's web port is closed" or "cannot be reached"

The launcher logs in through the web port (9990 by default). Open that port in the firewall and on the router. The item shop must be on. Check the address in the server file.

### The launcher says "This is not the KR 2014 client"

The program in the client folder is not the KR 2014 client that tPoseidon knows. Use the 2014.01.28 KR client. The launcher looks for the lobby addresses inside `Trickster.bin`. A modified or different client does not have them. Each player uses their own copy. I do not provide it.

### The launcher says "The server's updates cannot be trusted"

The update signature does not match the key inside the launcher. The server owner may have lost or replaced the signing key. See [Making your own launcher](Making-your-own-launcher).

### Wrong account name or password

Check both. The name and the password can be 19 bytes at most. The owner can set a new password: `tposeidon account password <name>`. After many wrong tries, the account or address is locked for 15 minutes. See [Hosting securely](Hosting-securely).

### "Too many failed logins"

Wait a few minutes. The guard locks an account after 10 wrong logins, and an address after 30, for 15 minutes.

## In the game

### "Already logged in"

The lobby refuses a login when the account is still marked as logged in. This can happen when the game closed while moving between servers, or when a second client with the same account is open.

- Close every client that uses the account.
- Wait one minute and try again. In the "server select" and "joining a game server" states, the mark clears by itself after 30 seconds.
- If it never clears, report it with the `Kr-Lobby.log` and `Kr-Master.log` files.

### The client closes right after Play, or I see `?????` for names

The client language does not match your client's game data.

1. In the panel open the arrow beside **Play** and find **Client language**.
2. Try **English** or **Korean**, or go back to **Automatic (from the game data)**.
3. Restart the servers.
4. Open the panel log and find the line that starts with "Client mode". It says which of `data/libconfig.dat` and `data/libconfig_eng.dat` the client and the servers use.

### Korean text looks wrong

Choose the **Client language** that matches your client (see above). In Korean mode the client loads `data/libconfig.dat` and `data/libconfig.idx`. In English mode it loads `data/libconfig_eng.dat`, `data/libconfig_eng.idx` and `data/tahoma12.fnt`.

### Warp and portal effects are missing

The client setting `Use3DEffect` is 0. Turn it on in the launcher's game settings (**Options**). The client check warns about this. See [Client check](Client-check).

### I cannot make a fifth character

An account holds 4 characters by default. Raise the number of character slots (up to 8). See [Accounts and character slots](Accounts-and-character-slots).

### I changed something in an editor and nothing happened

- New maps, items, monsters and quests from a content pack need a restart of the servers.
- Other players see new clothes, items and maps after you publish a launcher update. See [Making your own launcher](Making-your-own-launcher).
- Look at **Tools**, **Content packs**. A pack with an error is not loaded, and the page tells you what is wrong.

## Client check problems

| Message | Fix |
|---|---|
| There is no Trickster.bin or Trickster.exe in this folder | Choose the folder you installed the game into. |
| The packet key table could not be read | Use an unmodified KR 2014 client. |
| The KR 2014 client always connects to lobby port 9980, but this server has its lobby port on ... | Set the lobby port back to 9980 in `tposeidon.json`, or run `tposeidon setup` again. |
| There is no data folder / no data/map folder | The folder is not a full client. Choose the right folder. |
| The game client is running from this folder | Close the game client, then try again. |
| Could not restore or update a file | Give your Windows account write access to the client folder. |

The full list is on [Client check](Client-check).

## Panel and launcher crashes

If the panel closes by itself, it writes the error to `log\panel-crash.log` in your tPoseidon folder. If the player launcher closes by itself, it writes `launcher-crash.log` in `%APPDATA%\tPoseidon`. To open that folder, press the Windows key and R, type `%APPDATA%\tPoseidon`, and press Enter. Send the file when you report the problem.

## Where the logs are

Each server writes its own log in the `log` folder inside your tPoseidon folder.

| File | Server |
|---|---|
| `log\Kr-Lobby.log` | Lobby (login) |
| `log\Kr-Channel.log` | Channel (character select) |
| `log\Kr-Master.log` | Master |
| `log\Kr-System.log` | System (chat, friends, party, guild) |
| `log\Kr-Game1.log`, `log\Kr-Game2.log` | Game servers |
| `log\Kr-Shop.log` | Item shop |
| `log\panel-crash.log` | The panel, if it crashed |
| `log\dmp\` | Crash dumps of the servers |

`tposeidon status` prints these paths. In the panel, press **Logs** (Ctrl+L) to read them. Each server row also has a button that opens that server's log.

## How to report a bug

If I can make the bug happen on my own server, I can usually fix it. I need the version, the steps, what you expected, and the logs.

1. **Check that it is new.** Run `tposeidon status` to see your version and make sure you have the latest release. Look at the known issues in the release notes and search the GitHub issues. If someone already reported it, add your details there.
2. **Try to make it happen again.** Write every step, starting from somewhere easy to get back to. For example: log in, first character, warp to town, talk to the shop NPC, buy one potion. If it happened only once, report it anyway and say so.
3. **Get the logs.** Copy from a few minutes before the problem to just after it. In the panel, switch on **Hide personal paths** in the log window before you copy. Then remove real names, passwords and IP addresses.

| Problem | Send |
|---|---|
| setup or start fails | What `tposeidon setup` or `tposeidon start` printed, and your PostgreSQL version |
| can not log in, empty server or channel list | Kr-Lobby, Kr-Channel, Kr-Master |
| creating, picking or deleting characters | Kr-Channel, Kr-Master |
| anything in the game | Kr-Game1 (Kr-Game2 if you were on the second game server), Kr-Master |
| item shop | Kr-Shop, Kr-Game1 |
| a server crashed | Its log and the newest file in `log\dmp\` |
| the panel or launcher crashed | `log\panel-crash.log` or `launcher-crash.log` |

4. **Add a screenshot** of the error or the wrong text. For movement, animation or timing, a short video is better.
5. **Send one bug per report.**
   - On Discord, post in `#bug-reports` with the template in the channel: https://discord.gg/7nvdKhMhE
   - Or use the GitHub form: https://github.com/DeltaForceT/tPoseidon/issues/new?template=bug_report.yml

Always write your **version** (for example `1.0.0`), your Windows or Linux version, and how you installed PostgreSQL (the installer or Docker).

### Security problems

If a bug lets someone crash a server from outside, change another player's data, or get into an account without the password, do not post it in public. Use "Report a vulnerability" in the Security tab of the repository: https://github.com/DeltaForceT/tPoseidon/security

## FAQ

**Is it free?** Yes. tPoseidon is free software under the [GNU GPL, version 3 or later](https://github.com/DeltaForceT/tPoseidon/blob/main/LICENSE). You can run it, host it, change it and share it. If you give a changed version to others, give them the source too.

**Does it come with the game?** No. Every player needs their own unmodified KR 2014 client (the 2014.01.28 KR client). Clients from other servers often have changed data files or a patched program, and tPoseidon then shows wrong text, wrong items or crashes. Start from a clean copy; tPoseidon makes its own changes and keeps a backup of every file it changes. Do not ask for client files in the project's spaces. Posts that share or ask for them are removed.

**Does it run on Linux or macOS?** Linux x64, yes: the servers and the `tposeidon` command work there. The panel on Linux has had less testing than on Windows, and the game client needs Wine. There is no macOS package, because I cannot test it.

**Can I change the rates?** Yes. **Settings**, **Rules** in the panel has EXP, TM, Galder and item drops. What a single monster drops is in **Tools**, **Drops**.

**Can I add my own maps, quests or clothes?** Yes, without code. See [Making your own content](Making-your-own-content).

**Can I host for many players?** Yes, but read [Hosting securely](Hosting-securely) first. Do not host strangers from your home connection.

**Will I lose my characters when I update?** No. There are no wipes. Your data lives in your PostgreSQL database. Back up before every update. See [Updating and backups](Updating-and-backups).

**Where is my password stored?** Your database password is in `tposeidon.json`. Keep that file private. Player passwords are checked by the server.

**What works and what does not?** See [SYSTEMS.md](https://github.com/DeltaForceT/tPoseidon/blob/main/docs/beta/SYSTEMS.md) for what works, what needs testing, and what is not built yet.

**Where can I ask a question?** In `#help-setup` on Discord: https://discord.gg/7nvdKhMhE
