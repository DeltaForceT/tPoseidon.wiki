# Installing

This page takes you from nothing to a running server. It takes about 15 minutes.

## What you need

| Item | Details |
|---|---|
| Windows | 64-bit (x64). The release packages are for Windows only. |
| PostgreSQL | Version 14 or newer. I test on 16, so pick 16 or 17 if you can. |
| The KR 2014 client | The 2014.01.28 KR client, your own copy. I do not provide it and I do not link to it. |
| A folder you can write to | For example `C:\tPoseidon`. tPoseidon saves its settings, logs and backups next to the program. Do not use `C:\Program Files`. |

## Step 1. Install PostgreSQL

PostgreSQL keeps your accounts and characters. You install it once. tPoseidon creates its own database and its own limited login later, during setup.

### Option A. Windows installer

1. Download the Windows installer from the PostgreSQL website: https://www.postgresql.org/download/windows/
2. Run it and keep the default choices. You can untick "Stack Builder" at the end.
3. When it asks for a password for the `postgres` user, choose one and write it down. This is the admin login for setup.
4. Leave the port at `5432`.

PostgreSQL now runs as a Windows service and starts with Windows. If setup later says that nothing answered on port 5432, press the Windows key, type `services.msc`, open it, find the service whose name starts with `postgresql` and start it.

### Option B. Docker

Use this only if you already use Docker.

1. Make a new empty folder.
2. In that folder, make a file named `compose.yml` with this text. Put your own password in place of `pick-a-password`.

```yaml
services:
  postgres:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: pick-a-password
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - tposeidon-db:/var/lib/postgresql/data

volumes:
  tposeidon-db:
```

3. In that folder, run this command:

```
docker compose up -d
```

In setup, the admin login is `postgres` and the password is the one you wrote in the file. The container can only be reached from this PC. Backups work with Docker too, see [Updating and backups](Updating-and-backups).

### Write down three things

Setup asks for them:

- the host (usually `localhost`),
- the port (usually `5432`),
- the admin login and its password (usually `postgres` and the password you chose).

Setup uses the admin login once. It does not save the admin password.

Never open port 5432 to the internet. Players never need it.

## Step 2. Download tPoseidon

1. Open the Releases page: https://github.com/DeltaForceT/tPoseidon/releases
2. Download the newest Windows package. It is a `.zip` file with a name like `tposeidon-<version>-win-x64.zip`.
3. Unpack it into a folder you can write to, for example `C:\tPoseidon`.

In this folder you will find `tposeidon.cmd` (the command line) and `tposeidon-panel.cmd` (the control panel).

## Step 3. Run setup

You can use the command line or the panel. Both ask the same questions. Pick one.

### Option A. Setup on the command line

1. Open the folder `C:\tPoseidon` in Windows Explorer.
2. Click the address bar at the top, type `cmd` and press Enter. A black window opens in that folder.
3. Type this and press Enter:

```
tposeidon setup
```

If you use PowerShell instead of `cmd`, type `.\tposeidon setup`.

Setup asks these questions, in this order:

1. **Client folder.** The folder where your KR 2014 client is installed. Setup checks it at once and lists what is missing or wrong. It offers to fix what has a known fix. Each fix keeps a backup. See [Client check](Client-check).
2. **Who connects to this server.** Choose "only this computer", "computers on my local network" or "players over the internet". See [Choosing who plays](Choosing-who-plays). For the last two, setup asks for the address and prints the ports to open.
3. **Item shop cash.** Choose `free` (every item costs nothing), `balance` (each account has cash that you hand out with `tposeidon cash`) or `disabled` (the shop can be browsed but not used).
4. **Guild coins.** How many coins a guild earns for each guild game it wins. The default is 100. Use 0 to give none.
5. **Characters each account can have.** A number from 1 to 8. The default is 3.
6. **PostgreSQL host, port and database name.** The defaults are `localhost`, `5432` and the default database name.
7. **PostgreSQL admin login and password.** Setup uses them once to create the database and a login that can only use that database.
8. **Game data.** Setup reads the game data it needs from your client and builds the server data. This runs once.
9. **Database tables.** Setup creates the tables.
10. **Your game account.** Choose a name and a password. This is your own account to play with.
11. **Play logs in with.** The account that the Play function uses. Press Enter to use the account you just made.

Setup saves your settings in `tposeidon.json` next to the program. This file holds the database password. Keep it private.

You can add options to skip questions. They are all optional. Examples:

```
tposeidon setup --client "D:\Games\Trickster" --audience lan --public-ip 192.168.1.20
```

All setup options:

| Option | Meaning |
|---|---|
| `--client <folder>` | Game client folder |
| `--audience local\|lan\|internet` | Who connects |
| `--public-ip <address>` | Address players connect to |
| `--db-host <host>`, `--db-port <port>`, `--db-name <name>` | PostgreSQL location and database name |
| `--db-admin-user <login>`, `--db-admin-password <secret>` | Admin login, used once to create the database and its login |
| `--db-user <login>`, `--db-password <secret>` | Use a login you already made |
| `--admin-user <name>`, `--admin-password <secret>` | Your game account |
| `--play-account <name>` | The account Play logs in with |
| `--cash free\|balance\|disabled`, `--cash-start <amount>` | Item shop cash |
| `--guild-coins <amount>` | Guild coins for each guild game win |
| `--character-slots <1-8>` | Characters each account can have |
| `--home <folder>` | The tPoseidon folder, if you are not in it |
| `-y`, `--yes` | Accept the defaults and do not ask |

### Option B. Setup in the control panel

1. Double-click `tposeidon-panel.cmd`.
2. The first time, the panel opens the setup wizard by itself. Later you can open it again from the "..." menu, **Run first-time setup...**. You cannot run it while the servers are running. Stop them first.
3. Go through the pages. Use **Next** and **Back**.

| Page | What to do |
|---|---|
| Welcome | Press **Get started**. |
| Game client | Press **Browse...** or paste the folder path, then press **Check folder**. The scan lists what is missing. Press **Fix** to repair what can be repaired. See [Client check](Client-check). |
| Who will play | Choose **Only this computer**, **Friends on my network** or **Anyone on the internet**. For the last two, type the address. |
| Database | Type the host, port, database name, admin login and admin password. Press **Test connection**. |
| Ports | Keep the defaults. Change a port only if another program already uses it. |
| Your game account | Type an account name and a password twice. Choose which account Play logs in with. |
| Item shop cash | Choose **Free**, **Balance** or **Disabled**. |
| Guild coins | Type the coins for each guild game win. |
| Character slots | Type a number from 1 to 8. |
| Preparing your server | The wizard builds the game data and the database. Wait for "Everything is ready". If it fails, press **Try again**. |
| You're all set | Press **Start servers** or **Open panel**. |

## Step 4. Start the servers

On the command line:

```
tposeidon start
tposeidon status
```

`tposeidon start` checks the database and starts every server. `tposeidon status` shows what is running, the ports and where the logs are.

In the panel: press the green start-all button in the top bar ("Start all servers, one by one").

To stop everything:

```
tposeidon stop
```

PostgreSQL keeps running. Your system manages it.

## Step 5. Play

```
tposeidon play
```

This starts your client pointed at your server and logs in with your Play account. More about this on [Playing and the launcher](Playing-and-the-launcher).

In the panel you can press **Client** ("Launch the game client").

## If setup fails to connect to PostgreSQL

| Message | What it means |
|---|---|
| Nothing answered on localhost:5432 | PostgreSQL is not installed, not running, or uses another port. Start the service, or give setup the right port. |
| Rejected the password | Wrong password for that login. |
| Refused the login from this computer | PostgreSQL does not allow password logins from this PC. Check `pg_hba.conf`. |
| Too old | Install PostgreSQL 14 or newer. |

More fixes are on [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Change your settings later

Run `tposeidon setup` again whenever you want to change something. Your settings are in `tposeidon.json`.
