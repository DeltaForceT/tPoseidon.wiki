# Making your own launcher

Instead of asking players to add your server by hand, you can build a launcher that is yours. It has your server's name, logo and colours. It shows your news. It updates your players' clients with your own content: maps, clothes, items and everything else you made under [Making your own content](Making-your-own-content).

You need:

- a tPoseidon release package. The launcher pieces are in the `launcher-kit` folder next to the panel.
- the server set up for LAN or internet (see [Choosing who plays](Choosing-who-plays)), with the item shop on. Everything is served by the web port (9990 by default), so there is nothing new to open.

## Build the launcher

1. Open the control panel.
2. Press **Launcher** and open the page **Build a launcher**.
3. Go through five steps.

| Step | What you set |
|---|---|
| 1 Identity | Your server's name, the text in the launcher's title bar, and your logo (a PNG). The shortcut and window icon are made from the logo. |
| 2 Look | A background picture (optional) and an accent colour. A live preview on the right shows what your players will see. |
| 3 Connection | Your public address and web port. Press **Check connection**. It fetches `/launcher/manifest.json` from them. A server that only accepts players on this PC is refused, because nobody else could use the launcher. |
| 4 Links and text | Your website, your Discord, a welcome note and the default client language. |
| 5 Build | Choose a folder and press **Build launcher...**. |

You get two things in that folder:

- `<Server name> Setup.exe`, an installer to give to your players,
- `<server>-launcher-<version>.zip`, the same launcher unpacked.

Press **Open the folder** on the last page to see them.

### Try it first

Tick **Use the tPoseidon look (test)** at the top of the wizard. It fills in the logo, background, colours, title and icon with tPoseidon's own. You can build and test a launcher without any pictures and change it later.

If you cannot give a launcher to other people yet, press **Build a test launcher for this computer**. It works on this PC only. The panel and the command line warn you if you try to hand it out. Do not give a test launcher to players.

## What your players get

- The installer needs no administrator rights. It installs into `%LOCALAPPDATA%\Programs\<Server name>`. It adds Start menu and desktop shortcuts with your server's name and icon, and an uninstaller in Windows' installed apps. It does not install over a launcher that is running.
- The launcher is locked to your server. Players cannot add servers or change the look. They choose their game client folder, log in, and open **Options**.
- **Options** are the settings of the original client's setup tool: resolution (800 x 600 or 1024 x 768), full screen, effects and map effects, sound off, sample rate, bits, channels, screen shot format (BMP or JPG) and JPG quality. They apply the next time the game starts. They cannot be saved while the game runs.
- After login the launcher downloads the updates you published. Updates are required: **Play** unlocks only when every file is installed and checked.

Do not rename your server when you rebuild the launcher. The program file is named after the server, and shortcuts keep pointing at the old file.

## The updates folder

Your own content goes into the `updates` folder next to the program. To print its path:

```
tposeidon launcher folder
```

| Path | What it does |
|---|---|
| `client/` | Files copied into the player's client folder, with the same relative path. `client/data/item/coat.nri` becomes `data/item/coat.nri` in the client. |
| `packs/<name>/` | The same as `client/`, but tagged with the pack name, so a custom pack (for example a fashion pack) can be added or removed as a unit. |
| `news/` | One `.txt` file per news post. The first line is the title and the rest is the text. A file named `2026-10-29 anything.txt` is dated 2026-10-29. A picture with the same name and a `.png` or `.jpg` ending is shown inside the post. At most 20 posts are shown, pinned ones first. |
| `banner.png` or `banner.jpg` | The picture at the top of the launcher, up to 2 MB. |
| `channel.json` | Optional. Name, colour, a maintenance message and the launcher version. |
| `launcher/`, `launcher.json` | The launcher you hand out as an update. The panel creates them. Do not edit. |

Only publish your own files. Never publish the original game files, and never publish files from a client you got elsewhere. The launcher refuses `Trickster.bin` and `Trickster.exe`. tPoseidon does not ship, host or check any original game content. You are responsible for what you put in the folder.

## Edit news and updates in the panel

Press **Launcher** in the panel. These pages are for your updates.

| Page | What you do |
|---|---|
| News | Add, edit and remove posts (title, date, text, optional picture). Use **Pin** to put a post above the others. Use **Move up** and **Move down** to reorder. |
| Banner | Choose or replace the top picture. PNG or JPG, at most 2 MB. The launcher shows it at 630 x 210. A smaller picture works but looks blurry. |
| Maintenance | A switch and the message that players see. The server then shows **Maintenance** and players cannot start the game. Turn it off and publish again to end it. |
| Client files | Add files or folders with the buttons or by dropping them on the page. Folders keep their structure. A warning appears when a file name matches a file in the original client. It does not block publishing. |
| Publish | Shows what will change, takes an optional short note, and builds the update. |
| History | Every publish with its time, note and counts. |

## Publish

Publish also sends out your content packs, your My Shop goods and the map decorations of a running event. The launcher builds them into the game data on each player's own PC, from that player's own client.

Nothing reaches players until you publish.

1. Put your files in the folders, or use the panel window.
2. Open the page **Publish** and press the button there, or run:

```
tposeidon launcher publish
```

It writes `updates/manifest.json` and `updates/manifest.sig`. They list every file's path, size and checksum, plus the news, banner, name and colour. The web server reads the manifest on every request, so you do not restart anything. If you change a file after publishing, the server refuses it until you publish again. This way players never get a file that does not match its checksum.

Publish again whenever you change anything.

## Update the launcher itself

Branded launchers update themselves. After you rebuild your launcher (new look, new links, a newer tPoseidon):

1. On the last page of the wizard press **Hand it out as an update**. Or, on the **Publish** page, press **Choose a launcher zip...** and pick the zip. The command line does the same: `tposeidon launcher publish --launcher <zip>`.
2. Press **Publish**.

When a player's launcher opens and finds a newer version, it downloads the changed files, checks them, and shows **Restart to update**. Pressing it replaces the files and opens the new launcher. The earlier launcher stays for one step back (**Go back to the earlier launcher** in Options).

To stop handing out a launcher update, run `tposeidon launcher drop-launcher` and publish again.

## The signing key

Every publish is signed. The first publish, or the first launcher you build, creates a signing key in your install folder: `launcher-signing-key.json`.

- Every launcher you build carries your public key. It only accepts a manifest signed with that key. If someone takes over your web address, the launcher says that the updates cannot be trusted and downloads nothing.
- `tposeidon backup` and the panel's backup copy the key next to the database dump.
- **Keep the key private.** Whoever has it can push files to your players.
- If you lose the key, launchers you already handed out refuse your updates. Restore the key file from your backup. If you cannot, build and hand out new launchers.
- If you think someone else may have the key, change it. On the **Publish** page press **Change the signing key...**, or run `tposeidon launcher rotate-key --yes`. The new key is signed with the old one, so launchers you already handed out follow the change at your next publish. Keep the old key's backup until your players have updated. A launcher can follow at most eight changes. After that, hand out a newly built launcher.
- `tposeidon launcher key` prints the public key.

See also [Hosting securely](Hosting-securely).

## Launcher commands

| Command | What it does |
|---|---|
| `tposeidon launcher publish` | Build the signed update from the updates folder. |
| `tposeidon launcher publish --launcher <zip>` | Also hand out the launcher zip the panel built. |
| `tposeidon launcher drop-launcher` | Stop handing out a launcher update. Publish again afterwards. |
| `tposeidon launcher folder` | Print the updates folder. |
| `tposeidon launcher key` | Print the public key. |
| `tposeidon launcher rotate-key --yes` | Make a new signing key. |

## Safety rules

The launcher and the server both enforce these:

- Paths stay inside the client folder. `..`, absolute paths, drive letters and backslashes are rejected.
- At most 20,000 files, 1 GB per file and 8 GB in total.
- The server only serves files listed in the manifest.
- When a file is replaced, the old one is saved first in a `.tposeidon-backup` folder in the client folder. The open launcher's settings have **Undo last update**.
- The launcher never updates while the client is running.
