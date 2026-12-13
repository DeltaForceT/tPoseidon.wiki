# Playing and the launcher

This page has two parts. Part 1 is for you, on the server PC. Part 2 is for friends who play from other PCs.

## Part 1. Play on the server PC

1. Start the servers: press the start icon in the panel, or run `tposeidon start`.
2. Press **Play** in the panel, or run:

```
tposeidon play
```

tPoseidon starts your client, points it at your server, and logs in by itself with your Play account. You do not type a password.

The arrow beside **Play** holds the account, the client language and the size of the game window (800 x 600, 1024 x 768 or full screen).

### Switch the Play account

```
tposeidon play --account player1
```

The account must exist. The choice is remembered. In the panel, open the arrow beside **Play** and pick another one.

### How the login works

The original game logged you in through a website, and the client never knew your password. tPoseidon does the same job itself.

1. When you press Play, tPoseidon leaves a one-time login pass for your Play account in the database.
2. The client logs in with a built-in placeholder password.
3. The lobby accepts that only if a pass is waiting for that account from that address.

Rules for the pass:

- You must use a new pass within 5 minutes.
- After you used it, the pass stays valid for that same account from that same address for 12 hours after the last login. This is why **Move to starting screen** in the game works.
- A new Play or launcher login replaces the pass.
- Everyone else still needs the real password.

### What Play does to your client

Play changes your own client folder in these ways. Every change keeps the original next to it.

- It writes your server's address into the client program `Trickster.bin`. The original stays as `Trickster.bin.tposeidon-original`.
- It adds the map rows that the Shadow Sanctuary and Harcon Sanctuary maps need to the client's game data. The originals stay as `.tposeidon-original` files. A client that already has the rows is not touched.
- It adds the content packs and events you made, so you see what your players see. See [Making your own content](Making-your-own-content).
- If the language mode needs files that your client does not have, it makes copies from the other set. Existing files are not replaced.

Nothing is changed while the client is running. See [Client check](Client-check) for the full list.

### Client language

The panel has the **Client language** behind the arrow beside **Play**, and in **Settings**, **Game client**. The choices are **Automatic (from the game data)**, **Korean** and **English**.

- **Automatic** looks at the client's own game data. It starts the client in English mode when the text is translated, and in Korean mode when it is Korean.
- English mode uses `data/libconfig_eng.dat`, `data/libconfig_eng.idx` and `data/tahoma12.fnt`.
- Korean mode uses `data/libconfig.dat` and `data/libconfig.idx`.
- You do not need both sets. If the chosen mode lacks its files, Play makes copies of the other set.

After you change the language, restart the servers so they read the matching game data. Play uses the new language from its next start.

The panel log has a line that starts with "Client mode". It says which mode was chosen and why.

If the client closes right after Play, or you see `?????` instead of names, change **Client language** and look at that log line.

## Part 2. Friends who play from other PCs

Friends do not need the server package, PostgreSQL or the command line. They need:

- their own KR 2014 client (the 2014.01.28 KR client),
- an account on your server (see [Accounts and character slots](Accounts-and-character-slots)),
- the player launcher, and your server file.

### What you do

1. Choose "Friends on my network" or "Anyone on the internet" in setup. See [Choosing who plays](Choosing-who-plays).
2. Open the ports, including the web port 9990. The item shop must be on. The launcher logs in through the web port.
3. Make a server file (see below) and give it to your friend.
4. Give your friend the launcher:
   - the open launcher from the Releases page: `tposeidon-launcher-<version>-win-x64.zip`, or
   - your own launcher, see [Making your own launcher](Making-your-own-launcher).
5. If your server is public, put the web port behind HTTPS. The password travels to that port. See [Hosting securely](Hosting-securely).

### Make the server file

In the panel:

1. Press **Launcher**.
2. Open the page **Share server file**.
3. Check **Name**, **Web address**, **Note** (optional) and **Colour** (optional, like `#3B82F6`).
4. Press **Save server file...** and choose where to save it.

On the command line:

```
tposeidon server-file
tposeidon server-file --name "My server" --note "Welcome" --color "#E0457B" --web-url https://play.example.org:9990 --output C:\Share\players.tposeidon-server
```

All options are optional. Without `--output`, the file is `players.tposeidon-server` in the tPoseidon folder.

The file holds your server's name, its public address, the web address that players log in through, an optional colour and an optional note. It holds no password and no secret, so you can post it in a chat.

It needs these:

- the audience is set to LAN or internet,
- the item shop is on,
- the web port is reachable from your friends' computers.

The web address is `http://<your address>:9990` unless you give another one with `--web-url`, for example your `https://` address.

### What your friend does

1. Unpack `tposeidon-launcher-<version>-win-x64.zip` and open `tposeidon-launcher.cmd`.
2. Click the gear in the corner to open **Settings**.
3. Under **Game client**, choose the folder that holds their KR 2014 client (the folder with `Trickster.bin` and a `data` folder). The launcher says "The client folder looks right" or what is wrong.
4. Under **Servers**, press **Import file...** and choose your server file. Or press **Add...** and type the server address.
5. Press **Done**.
6. Type the account name and the password, then press **Log in**.
7. If you published an update, the launcher downloads it. Wait for the progress bar.
8. When the button says **Play**, press it.

The launcher shows the server's banner, name, colour, status (**Online**, **Offline** or **Maintenance**) and the news. **Play** stays locked until every update file is installed and checked. If a download fails, the launcher says why and shows **Retry**. It never starts a half-updated client.

The launcher remembers the client folder, the servers, the last account and the language. It never saves the password.

Opening a server file with the launcher also imports it.

### Without the launcher: the command line

A friend who has the tPoseidon package can run:

```
tposeidon play --server <your address> --account <their account> --client <their client folder>
```

It asks for their password, checks it with your server's web port, and starts their client pointed at your server. If your web port uses HTTPS, add `--web-url https://play.example.org:9990`.

### Launcher messages

| Message | What to do |
|---|---|
| Wrong account name or password | Check both. |
| Too many failed logins | Wait a few minutes. |
| The server cannot be reached | Check the address, the internet connection, and that the server runs. |
| The server's web port is closed | Open port 9990 (or your web port) on the server PC and router. |
| This is not the KR 2014 client | Use the 2014.01.28 KR client. |
| The client folder cannot be changed | Give your Windows account write access to the client folder. |
| The game client is already running | Close it, then press Play again. |
| The server's updates cannot be trusted | The update signature does not match. Tell the server owner. |
| The server is in maintenance | The owner turned maintenance on. Wait. |

More on [Troubleshooting and FAQ](Troubleshooting-and-FAQ).
