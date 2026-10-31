# The control panel

The control panel is a window that does what the commands do: setup, start, stop and backup. It also shows every server's log and has tools for game masters and for your launcher.

Open it with `tposeidon-panel.cmd` in your tPoseidon folder. The first time, it opens the setup wizard. See [Installing](Installing).

## The main window

### The top bar

| Button | What it does |
|---|---|
| Start (green) | "Start all servers, one by one". |
| Stop | "Stop all servers. Postgres keeps running". |
| Restart | "Stop and start all servers". |
| **Logs** | Show or hide the log window. Shortcut: Ctrl+L. |
| **Security** | The connection guard window. See [Hosting securely](Hosting-securely). |
| **GM** | The game master tools. See [Game master tools](Game-master-tools). |
| **Client** | "Launch the game client". It starts your client on this PC. |
| Account name | The account that Play logs in with. Click it to pick another one. |
| **...** | The settings menu (see below). |
| **Bubble** | Turns the quick-access bubble on or off. It is on by default. |

### The server list

One row for each service, with these columns: **Service**, **Port**, **Status**, **CPU**, **Memory**.

Status can be:

- **Up** with how long it has been running,
- **Starting...**,
- **Stopped**,
- **Crashed**,
- **Not set up**.

The database row says **Reachable** or **Not reachable**.

Each row has three small buttons: start or stop that one server, restart it, and open its log.

At the bottom you see the CPU and memory use, and "Recent activity" with a link **Open logs**.

When you press start-all and the database was last used by an older version, the panel asks "Back up the database first?" with two choices: **Back up, then start** and **Start without a backup**. Always back up. See [Updating and backups](Updating-and-backups).

## The "..." menu

| Item | What it does |
|---|---|
| **Run first-time setup...** | Opens the setup wizard again. Stop the servers first. |
| **Back up the database** | Writes a backup into the `backups` folder. The servers must be stopped. |
| **Share a server file for friends...** | Makes the file that friends open in the launcher. See [Playing and the launcher](Playing-and-the-launcher). |
| **Launcher** | A sub-menu with **Make a launcher for your players...**, **Edit launcher news and updates...** and **Publish launcher update**. See [Making your own launcher](Making-your-own-launcher). |
| **Client language** | **Automatic (from the game data)**, **Korean** or **English**. The tick shows the current choice. Restart the servers after you change it. |
| **Guild coins per win...** | How many coins a guild earns for each guild game it wins. |
| **Character slots per account...** | How many characters an account can have, 1 to 8. See [Accounts and character slots](Accounts-and-character-slots). |
| **Open the data folder** | Opens your tPoseidon folder in Windows Explorer. |
| **Reduce animations** | Turns the panel's animations down. |
| **Replay startup splash** | Plays the start picture again. |
| **Exit tPoseidon** | Closes the panel. |

Most items are greyed out until setup is done.

## The quick-access bubble

When you minimise the panel, it shrinks into a soap bubble in the middle of the screen. You can drag the bubble anywhere. It remembers its place.

The ring around the bubble shows the servers at a glance:

- green: all running,
- amber: some running,
- grey: stopped,
- red: a server failed.

Click the bubble to unfold four groups of round buttons.

| Group | Buttons |
|---|---|
| **Servers** | Start all, stop all, restart all, logs |
| **Game** | Game master tools, client language, launch the game client |
| **Players** | Share a server file, make a launcher, edit launcher news and updates, publish launcher update |
| **Panel** | Open the panel, security, back up the database, open the data folder, exit |

Each tool opens in its own window. Press the button again to bring that window to the front.

Press **Open the panel** (or the panel's button in the taskbar) to bring the panel back. The bubble goes away.

When a server stops without you asking, or fails to start, the bubble pulses and shows a short note. Click the note to open the logs.

The bubble does not appear during first-time setup.

When the bubble is on, the panel itself keeps only start, stop and restart all, the game master tools and the client button. The other tools are in the bubble. Switch the **Bubble** toggle off and they come back to the panel. The tools for your launcher are always in the panel's **Launcher** menu.

## Logs

Press **Logs** (or Ctrl+L). The window is called "Server logs".

- Choose a source: **All** (every server in one list, in order), one server, or the panel itself.
- Filter by level with **Info**, **Warn** and **Error**.
- Use **Search** to find text.
- **Auto-scroll** keeps the newest line in view.
- **Copy** copies the selected lines, or every visible line. **Clear** clears the view.
- Switch on **Hide personal paths** before you copy a log to share it. It replaces your user folder in paths with `~`.

The log files themselves are in the `log` folder inside your tPoseidon folder, one file for each server. If the panel itself crashes, it writes `log\panel-crash.log`. See [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## The same things on the command line

| Panel | Command |
|---|---|
| Start all | `tposeidon start` |
| Stop all | `tposeidon stop` |
| Status | `tposeidon status` |
| Back up the database | `tposeidon backup` |
| Client | `tposeidon play` |
| Share a server file | `tposeidon server-file` |
| Publish launcher update | `tposeidon launcher publish` |
| Security | `tposeidon security` |
| GM | `tposeidon gm ...` |
