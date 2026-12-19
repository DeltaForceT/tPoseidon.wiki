# The control panel

The control panel runs your server and holds every tool that comes with tPoseidon.

Open it from the tPoseidon shortcut, or with `tposeidon-panel.cmd` in your tPoseidon folder. The first time, it opens the setup. See [Installing](Installing).

It speaks English, Korean, Simplified Chinese, Japanese and Brazilian Portuguese. The globe button at the end of the top bar changes the language at once.

## The main window

| Button | What it does |
|---|---|
| The start, stop and restart icons | Start, stop or restart all servers. PostgreSQL keeps running. |
| **Play** | Starts your game client, logged in. The arrow beside it holds the account, the client language and the size of the game window. |
| **GM**, **Launcher**, **Security**, **Settings**, **Help** | Each opens a window with a list of pages on the left. |
| **Tools** | A menu. Each tool opens in its own window, so you can have several open. |

Below it is one row for each server, with its port, status, CPU and memory. Each row has its own start, stop, restart and log button. A status is **Up**, **Starting...**, **Stopped**, **Crashed** or **Not set up**. The database row says **Reachable** or **Not reachable**.

Under the list you see the recent activity, with **Logs** (Ctrl+L), **Back up** and **Data folder**. The bar at the bottom shows how many servers run, the GM link, and the CPU and memory use.

When you start the servers and the database was last used by an older version, the panel asks whether to back it up first. Say yes. See [Updating and backups](Updating-and-backups).

## Where everything is

| Window | Pages |
|---|---|
| **GM** | Players, Blocks and penalties, Guilds, Spawns, Events, Announcements, Map tools, My GM |
| **Tools** | Map editor, Fashion, Game data editor, Translation studio, Events, Content packs |
| **Launcher** | Build a launcher, Share server file, News, Banner, Maintenance, Client files, Publish, History |
| **Security** | Connection guard, Player accounts, GM accounts |
| **Settings** | Rules, Network, Game client, tPoseidon updates, Panel and language, Maintenance |
| **Help** | What's new, Changelog history, GM commands, About |

- GM: see [Game master tools](Game-master-tools).
- Tools: see [Making your own content](Making-your-own-content). The bigger tools offer to show you around the first time. The **?** button starts the tour again.
- Launcher: see [Making your own launcher](Making-your-own-launcher).
- Security: see [Hosting securely](Hosting-securely) and [Accounts and character slots](Accounts-and-character-slots).

## Settings

| Page | What you set |
|---|---|
| **Rules** | The EXP, TM, Galder and item drop rates, guild coins for each win, character slots for each account, item shop cash, the level cap, the bank limit, and whether guild members can hurt each other in PvP. |
| **Network** | The database connection, the ports, and who will play with the public address. Stop the servers before you save here. |
| **Game client** | The client folder with its scan, the Play account and the game window. The client language is in **Tools**, **Translation studio**. |
| **tPoseidon updates** | How and when tPoseidon updates itself. |
| **Panel and language** | The language, the bubble, fewer animations, the notes after an update, and the startup intro. |
| **Maintenance** | Back up now, open the data folder, put the original game data back into your client, run the first-time setup again. |

**Level cap.** On the **Rules** page, the **Level cap** card sets the highest level a character can reach. Experience gained at the cap stops there: the bar does not move and nothing is lost or wrapped around. When someone reaches the top level, the whole server gets the original's announcement. The default, 0, follows the highest level in your client's EXP table (the data file `gulim14.fnt2` in the client's data folder), which is 400 in the unmodified client. You cannot set a cap above that table's highest level, because the client could not show it; the card tells you the limit it read. Modified clients with higher level caps carry a longer table, and the limit follows it by itself. The unmodified client's EXP table ends at level 400, so levels above 400 need a client that supports them. The change applies to the running game servers within a moment. A character who is already above a cap you lower keeps their level; they just stop gaining experience. A party of 12 is not possible: the game's party window has 6 slots, so the largest party is 6.

**Guild members in PvP.** At the bottom of the **Rules** page, the **PvP** card has one switch: *Guild members can't hurt each other in PvP*. It is off by default, as in the original game. When you turn it on, a guild member's attacks and harmful skills do nothing to another member of the same guild, in PvP zones and in guild battles. Buffs and heals still work, and duels are not affected, because both players agree to a duel. The servers pick the change up while they run.

Each page has its own **Save** button. It checks what you typed first. If something is wrong, it tells you and keeps the old settings.

### Rates

The rates are multipliers. 1 is the original game, 2 is double, 0.5 is half.

- **EXP**: from monsters and quests.
- **TM**: from drilling, monsters and quests.
- **Galder**: the money monsters drop and quests pay. Shop prices stay the same.
- **Item drops**: the items monsters drop. 20 is the highest.

When you save, players get the new rates right away. No restart is needed. To change what a single monster drops, use **Tools**, **Game data editor**, **Monsters**.

## The bubble

When you minimise the panel, it shrinks into a soap bubble. You can drag it anywhere, and it remembers its place. The ring around it shows your servers:

- green: all running,
- amber: some running,
- grey: stopped,
- red: a server failed.

Click the bubble and it opens three groups: **Servers**, **Panel** and **Play**. **Open the panel** brings the main window back.

When a server stops without you asking, the bubble pulses and shows a short note. Click the note to open the logs.

You can switch the bubble off in **Settings**, **Panel and language**.

## Logs

Press **Logs** or Ctrl+L.

- Choose **All**, one server, or the panel itself.
- Filter with **Info**, **Warn** and **Error**, or search for text.
- **Auto-scroll** keeps the newest line in view.
- **Copy** copies the selected lines, or every visible line.
- Switch on **Hide personal paths** before you copy a log to share it. It replaces your user folder in paths with `~`.

The log files are in the `log` folder of your tPoseidon folder. If the panel itself crashes, it writes `log\panel-crash.log`.

## The same things on the command line

| Panel | Command |
|---|---|
| Start all | `tposeidon start` |
| Stop all | `tposeidon stop` |
| Status | `tposeidon status` |
| Back up | `tposeidon backup` |
| Play | `tposeidon play` |
| Update now | `tposeidon update install` |
| Share server file | `tposeidon server-file` |
| Publish | `tposeidon launcher publish` |
| Security | `tposeidon security` |
| GM | `tposeidon gm ...` |

`tposeidon --help` lists every command. `tposeidon --lang ko` (or `zh-Hans`, `ja`, `pt-BR`, `en`) changes its language.
