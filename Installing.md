# Installing

This page takes you from nothing to a running server. It takes about 15 minutes.

## What you need

| Item | Details |
|---|---|
| Windows or Linux | Windows 10 or 11 (64-bit), or Linux x64. |
| PostgreSQL | Version 14 or newer. I test on 16, so pick 16 or 17 if you can. |
| The KR 2014 client | The 2014.01.28 KR client, your own **unmodified** copy, straight from the original installer or archive. A client changed by another server or tool (translated files, a patched program, other data files) breaks tPoseidon in ways that are hard to see. I do not provide it and I do not link to it. |
| A folder you can write to | tPoseidon saves its settings, logs and backups next to the program. Do not use `C:\Program Files`. |

## Step 1. Install PostgreSQL

PostgreSQL keeps your accounts and characters. You install it once. tPoseidon creates its own database and its own limited login later, during setup.

### Option A. Windows installer for PostgreSQL

1. Download the Windows installer from the PostgreSQL website: https://www.postgresql.org/download/windows/
2. Run it and keep the default choices. You can untick "Stack Builder" at the end.
3. When it asks for a password for the `postgres` user, choose one and write it down. This is the admin login for setup.
4. Leave the port at `5432`.

PostgreSQL now runs as a Windows service and starts with Windows. If setup later says that nothing answered on port 5432, press the Windows key, type `services.msc`, open it, find the service whose name starts with `postgresql` and start it.

On Linux, install the `postgresql` package of your distribution and set a password for the `postgres` user.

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

Open the Releases page: https://github.com/DeltaForceT/tPoseidon/releases

| File | For |
|---|---|
| `tposeidon-setup-<version>-win-x64.exe` | Windows. The installer, and the easiest way. |
| `tposeidon-<version>-win-x64.zip` | Windows. The same program as a plain folder. |
| `tposeidon-<version>-linux-x64.tar.gz` | Linux. |
| `tposeidon-launcher-<version>-win-x64.zip` | Your friends. They do not need the server. See [Playing and the launcher](Playing-and-the-launcher). |

### The installer

1. Open `tposeidon-setup-<version>-win-x64.exe`. It needs no administrator rights.
2. Windows may show a blue window that says it protected your PC, because the installer has no paid certificate. Click **More info**, then **Run anyway**.
3. Pick a language and a folder.
4. The setup of your server opens by itself. Go on with step 3.

It adds its shortcuts, and you can remove it in the installed apps of Windows. Your settings and backups stay unless you tick the box to delete them. Your database and your game client are never touched.

### The zip

Unpack it into a folder you can write to, for example `C:\tPoseidon`. Open `tposeidon-panel.cmd`. The setup opens by itself the first time.

### Linux

Unpack the `.tar.gz` in your home folder, open a terminal there and run `./tposeidon setup`. On this page, read `./tposeidon` where it says `tposeidon`.

## Step 3. Run setup

It takes about five minutes. Go through the pages with **Next** and **Back**.

| Page | What to do |
|---|---|
| Welcome | Press **Get started**. |
| Game client | Press **Browse...** or paste the folder path, then press **Check folder**. The scan lists what is missing. Press **Fix** to repair what can be repaired. See [Client check](Client-check). |
| Who will play | Choose **Only this computer**, **Friends on my network** or **Anyone on the internet**. For the last two, type the address. See [Choosing who plays](Choosing-who-plays). |
| Database | Type the host, port, database name, admin login and admin password. Press **Test connection**. |
| Ports | Keep the defaults. Change a port only if another program already uses it. |
| Your game account | Type an account name and a password twice. Choose which account Play logs in with. |
| Server rates | EXP, TM, Galder and item drops. 1 is the original game. |
| Item shop cash | **Free**: everything costs nothing. **Balance**: each account has cash that you hand out. **Disabled**: the shop can be browsed but not used. |
| Guild coins | The coins a guild earns for each guild game it wins. The default is 100. |
| Character slots | How many characters each account can have, 1 to 8. The default is 4. |
| Preparing your server | The setup builds the game data and the database. If it fails, press **Try again**. |
| You're all set | Leave the box ticked and press **Finish**. Your servers start and the panel opens. |

Setup saves your settings in `tposeidon.json` in the tPoseidon folder. This file holds the database password. Keep it private. The admin password of PostgreSQL is used once and not saved.

### Setup on the command line

Use this on Linux, on a server without a screen, or if you prefer it. Open a terminal in the tPoseidon folder and run:

```
tposeidon setup
```

If you use PowerShell, type `.\tposeidon setup`. It asks the same questions, except for the rates. Those start at 1x, and you change them in the panel under **Settings**, **Rules**.

You can add options to skip questions. They are all optional. Example:

```
tposeidon setup --client "D:\Games\Trickster" --audience lan --public-ip 192.168.1.20
```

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

## Step 4. Start the servers

In the panel, press the green start icon in the top bar. On the command line:

```
tposeidon start
tposeidon status
```

`tposeidon status` shows what is running, the ports and where the logs are.

To stop everything, press the stop icon or run `tposeidon stop`. PostgreSQL keeps running.

## Step 5. Play

Press **Play** in the panel, or run:

```
tposeidon play
```

This starts your client pointed at your server and logs in with your Play account. More about this on [Playing and the launcher](Playing-and-the-launcher).

## If setup fails to connect to PostgreSQL

| Message | What it means |
|---|---|
| Nothing answered on localhost:5432 | PostgreSQL is not installed, not running, or uses another port. Start the service, or give setup the right port. |
| Rejected the password | Wrong password for that login. |
| Refused the login from this computer | PostgreSQL does not allow password logins from this PC. Check `pg_hba.conf`. |
| Too old | Install PostgreSQL 14 or newer. |

More fixes are on [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Change your settings later

Everything setup asked can be changed in the panel under **Settings**. You can also run the setup again from **Settings**, **Maintenance**, or with `tposeidon setup`.