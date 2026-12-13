# Updating and backups

Your accounts and characters live in your own PostgreSQL database. There are no wipes. What can change between versions is how the data is stored. This is why you back up before every update.

## Make a backup

The servers must be stopped, so the backup is consistent.

```
tposeidon stop
tposeidon backup
```

In the panel: stop the servers and press **Back up** in the main window. If the servers still run, the panel says "Stop the servers before a backup."

The backup is a file in the `backups` folder inside your tPoseidon folder. Its name looks like `tposeidon-20261031-120000.dump`. The panel and the command print the full path.

Next to it the backup copies your launcher signing key (`tposeidon-<time>.launcher-signing-key.json`), if you have one. Keep these files private. Your own content is in the `server-data` folder. Copy that one too, the database backup does not include it.

Copy the `backups` folder to another disk or another PC now and then. A backup on the same disk does not help if the disk dies.

### How the backup works

Backups use `pg_dump`.

1. If `pg_dump` is on your PATH, or in the usual PostgreSQL folders (on Windows, `C:\Program Files\PostgreSQL\<version>\bin`), tPoseidon uses it. The PostgreSQL installer puts it there.
2. Otherwise, tPoseidon looks for a running Docker container that publishes the database host and port from your setup (for example `127.0.0.1:5433->5432/tcp`). It runs `pg_dump` inside that container and writes the file into the same `backups` folder.

So you do not need `pg_dump` on the PC if your PostgreSQL runs in Docker. For this, Docker must run, the container must be started, and its published port must be the one from your setup.

If neither way works, the message tells you what is missing. To start the servers anyway:

```
tposeidon start --no-backup
```

In the panel, choose **Start without a backup**.

## Update to a new version

Read the release notes first. They list the changes. A release that changes the database says so at the top.

### The easy way: Update now

The panel looks for a new release when it starts and every six hours after that. When there is one, a bar appears at the top of the panel.

1. Click **Update now**.
2. The panel downloads the release and checks its signature. If anything does not match, it stops there and nothing is changed.
3. If a GM is connected, your players get a notice with a countdown.
4. The servers stop and the database is backed up.
5. The program is replaced, and everything starts again.

If the new version does not start, the panel puts the old version and your backup back.

You choose how this works in **Settings**, **tPoseidon updates**: only tell me, one click (the default), or automatic at a certain hour. You also set the length of the countdown there.

On Linux, or without the panel:

```
tposeidon update check
tposeidon update install
tposeidon update status
```

If an update was interrupted, for example by a power cut, `tposeidon update recover` puts the old version back.

### With the installer

Download the new `tposeidon-setup-<version>-win-x64.exe`, stop your servers, make a backup, close the panel, and run the installer over the same folder.

### By hand, with the zip

1. Stop the servers: `tposeidon stop`
2. Make a backup: `tposeidon backup`
3. Close the control panel and the launcher.
4. Unpack the new package over the old folder. Say yes to replace files.
5. Start the servers: `tposeidon start`

### What stays

- `tposeidon.json` (your settings)
- `server-data\` (your content, events, drops and shops)
- `updates\` (what your players' launchers download)
- `launcher-signing-key.json`
- `backups\`
- `log\`

Your database is in PostgreSQL, outside the folder. If a setting is renamed or removed in a new version, the release notes say so.

### The first start after an update

If the database was last used by an older version, `tposeidon start` says so and asks "Back up the database first?". Say yes. In the panel, the window asks the same, with **Back up, then start** and **Start without a backup**. In a run without a keyboard, a failed backup stops the start with a message.

Then the servers:

- apply the database changes, once ("Updating the database tables..."),
- rebuild the server's world data from your client, once ("takes a minute"),
- start.

### "This release changes the database"

When the release notes begin with this note, the first start changes how your data is stored. You cannot undo it without the backup.

- Make the backup. Do not skip it.
- Once a newer version has touched your database, do not go back to an older version. The older version may not read the data.
- If you need to go back, restore the backup that you made before the update, and use the older package.

Version numbers look like `1.0.0`: MAJOR.MINOR.PATCH.

- A fix-only release raises PATCH, for example `1.0.1`. It goes straight over the previous version.
- A release with bigger changes raises MINOR. If it changes the database, it says so at the top of its notes.

Only the newest version gets fixes. Security fixes can come out at any time.

### From 0.92 to 1.0

1.0 changes the database, so back up first. Update all your servers together, a 0.92 server and a 1.0 server cannot work side by side. The panel looks different now: the "..." menu is gone, and [The control panel](The-control-panel) says where everything went. If you want the installer to look after your server from now on, run it and choose the folder your server is in.

## Restore a backup

Restoring replaces the data in the database with the data in the backup. Everything newer than the backup is lost.

1. Stop the servers: `tposeidon stop`.
2. Use the same tPoseidon version as the one that made the backup, or older.
3. Restore into the database. With `pg_restore` on the PC (open `cmd` in the `bin` folder of PostgreSQL, or put it on your PATH):

```
pg_restore -h localhost -p 5432 -U postgres -d tposeidon --clean --if-exists C:\tPoseidon\backups\tposeidon-20261031-120000.dump
```

Use your own host, port, database name and file path. It asks for the admin password.

With PostgreSQL in Docker, find the container name with `docker ps`, then run this in `cmd` in your tPoseidon folder:

```
docker exec -i <container> pg_restore -U postgres -d tposeidon --clean --if-exists < backups\tposeidon-20261031-120000.dump
```

4. Start the servers: `tposeidon start`.
5. If you also lost your launcher signing key, copy the file `tposeidon-<time>.launcher-signing-key.json` from the `backups` folder into your tPoseidon folder and rename it to `launcher-signing-key.json`.

Back up before every update, and now and then while you play.

## Check your version

`tposeidon status` prints the version. So does `tposeidon version`. The panel shows it in the title bar.
