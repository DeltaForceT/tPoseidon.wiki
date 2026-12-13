# Client check

The client check scans your game client folder and tells you what the server and Play need. It can repair what has a known fix. Every fix keeps a backup, and you can undo it.

## Where to run it

- **In setup.** Right after you choose the client folder, setup scans it. This happens in the setup wizard (page **Game client**, press **Check folder**) and in `tposeidon setup`.
- **In the panel, any time.** Open **Settings**, **Game client**.
- **On the command line, any time:**

```
tposeidon client check
tposeidon client check --client "D:\Games\Trickster"
```

Without `--client`, it uses the client folder from your setup.

## What the scan checks

| Check | What it looks at |
|---|---|
| Client program | `Trickster.bin` or `Trickster.exe` is in the folder, and it is the KR 2014 build that tPoseidon knows (the 2014.01.28 KR client). |
| Language files | The libconfig, index and font set for the client language mode. See "Client language" on [Playing and the launcher](Playing-and-the-launcher). |
| Charts | `data/gulim14.fnt2` and `data/gulim13.fnt2`. The game server reads its level and stat charts from them. |
| Map folder | `data/map` exists. The server builds its world from it. |
| Address | The server address inside the client. The KR 2014 client always connects to lobby port 9980, so your lobby port must be 9980. |
| Client settings | The client's settings in the Windows registry, read only. It warns if `Use3DEffect` is 0, because warp and portal effects do not show then. Turn it on in the launcher's **Options**. |
| Client running | Warns if the client runs from this folder. Close it before you fix anything. |
| World data | Every portal leads to a map that has an arrival point. Every NPC, shop and skill shop point exists on its map. Monster regions exist on their maps. Every map file has a map table row, and the other way round. Findings are listed by map. |

## How to read the result

On the command line each line starts with a mark:

| Mark | Meaning |
|---|---|
| `[ok]` | Fine. |
| `[note]` | Information. Nothing to do. |
| `[warning]` | Worth a look. The server can still work. |
| `[problem]` | Something is missing or wrong. |

At the end there is a summary and a list of "Fix available" lines. The command ends with an error code when a problem blocks you.

In the panel, findings are grouped. A finding that has a fix has its own **Fix** button.

## The fixes

| Fix name | What it does | Backup |
|---|---|---|
| `address-patch` | Points the client at this server by writing the address into `Trickster.bin`. Play does this by itself too. | `Trickster.bin.tposeidon-original` |
| `libconfig-files` | Makes the missing libconfig, index and font files as copies of the other language set. | Restore removes the files it made. |
| `shadow-sanctuary-rows` | Adds the map rows that the Shadow Sanctuary and Harcon Sanctuary maps need (22 rows) to the client's game data. | `.tposeidon-original` copies of the `.dat` and `.idx` files |
| `referenced-map-rows` | Adds the map rows that the client data points to but does not define. | `.tposeidon-original` copies of the `.dat` and `.idx` files |
| `map-points` | Adds missing map points to a copy of a map file. Findings with no known correct value are only reported, with the reason. | The original map file keeps its name with `.tposeidon-original` added. |

A client that already has the rows is not touched. Nothing is changed while the client is running. The servers rebuild their world data once after the game data changed.

### Apply the fixes

In the panel, press **Fix** at the top of the result to apply every fix that is offered. Or press the **Fix** button of one finding.

On the command line:

```
tposeidon client fix
tposeidon client fix --only address-patch
```

`--only` takes a fix name from the table.

### Restore originals

To undo what the scan changed:

- In the panel, press **Restore originals**.
- On the command line:

```
tposeidon client fix --restore
tposeidon client fix --restore --only map-points
```

The scan remembers the files it made in `tposeidon-client-fixes.json` in the client folder. If that file is damaged, the message tells you to delete it. It only remembers which files the scan created.

**Your own content.** When you press Play, the content packs and events you made are added to your own client too. **Settings**, **Maintenance** has a button that puts the original game data back. See [Making your own content](Making-your-own-content).

## Shared client packs

Some client folders were rewritten by other tools. For example, the double quotes and the spaces in the lines of the game data tables may be different. The check handles these. It does not report present map rows as missing, and its fixes add only what is really missing.

I do not provide client folders and I do not link to them. Every player uses their own KR 2014 client.

## What it never does

- It never downloads anything.
- It never writes to the Windows registry. It only reads it.
- It never changes a file while the client is running.
- It never replaces a file without keeping the original next to it. The one thing it removes on restore is a file the scan itself made.
- tPoseidon contains no game files. The rows it adds are values built into tPoseidon.

## If a fix fails

| Message | What to do |
|---|---|
| The game client is running from this folder | Close the game client, then try again. |
| Could not restore or update a file | Give your Windows account write access to the client folder. |
| A libconfig file is damaged | Use an unmodified client. |
| The packet key table could not be read | Use an unmodified KR 2014 client. |
| There is no Trickster.bin or Trickster.exe in this folder | Choose the folder you installed the game into. |
