# Updating and backups

Your accounts and characters live in your own PostgreSQL database. There are no wipes. What can change between versions is how the data is stored. This is why you back up before every update.

## Make a backup

The servers must be stopped, so the backup is consistent.

```
tposeidon stop
tposeidon backup
```

In the panel: stop the servers, open the "..." menu and choose **Back up the database**. If the servers still run, the panel says "Stop the servers before a backup."

The backup is a file in the `backups` folder inside your tPoseidon folder. Its name looks like `tposeidon-20261031-120000.dump`. The panel and the command print the full path.

Next to it the backup copies your launcher signing key (`tposeidon-<time>.launcher-signing-key.json`), if you have one. Keep these files private. Copy the `backups` folder to another disk or another PC now and then. A backup on the same disk does not help if the disk dies.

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

1. Read the release notes. They list the changes and the known issues. A release that changes the database says so at the top.
2. Stop the servers:

```
tposeidon stop
```

3. Make a backup:

```
tposeidon backup
```

4. Close the control panel and the launcher.
5. Download the new Windows package from https://github.com/DeltaForceT/tPoseidon/releases and unpack it over the old folder. Say yes to replace files.
6. Start the servers:

```
tposeidon start
```

### What stays when you unpack over the old folder

- `tposeidon.json` (your settings)
- `server-data\`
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

Version numbers look like `0.MINOR.PATCH-beta`, for example `0.75.2-beta`.

- A fix-only release raises PATCH. It goes straight over the previous version.
- A release with database changes raises MINOR and says so at the top of its notes.

During the beta, only the newest version gets fixes. Security fixes can come out at any time.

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
