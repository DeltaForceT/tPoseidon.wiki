# Game master tools

Game master (GM) tools let you find players, move them, give items, kick or block them, spawn monsters, send notices, run events and look after guilds.

You can use them in three ways:

1. the control panel's **GM** window,
2. the command line, `tposeidon gm <command>`,
3. chat commands in the game that start with `@`.

## Step 1. Make a GM character

A GM is a normal character that you register. One character per account can be the GM character.

1. Log in to the game and create the character. For example, call it `Boss`.
2. On the server PC, run this. The servers may keep running.

```
tposeidon gm register --character Boss
```

`tposeidon gm --character Boss` means the same.

The answer says that the character is now the GM character of its account. GM login is allowed from `127.0.0.1` (the server PC itself), with the account's password.

To allow GM login from another address:

```
tposeidon gm register --character Boss --permit-ip 192.168.1.20
```

To see the registered GM characters, or take GM away again:

```
tposeidon gm list
tposeidon gm unregister --character Boss
```

In the panel: **Security**, page **GM accounts**. Type the character name and press **Register** or **Unregister**.

## Step 2. Use the GM window

1. Start the servers.
2. Press **GM** in the panel's top bar.
3. Connect your GM: click **GM: not connected** at the bottom of the main window, or the line at the bottom of a page that needs it. Type your GM character and the password of its account. You do this once, every page uses it.

**Find a function** above the pages searches every tab and button. Type `kick`, `teach` or `invisible` and press Enter to go there.

On **Players** and **Blocks and penalties** you choose the player once, at the top. Type part of a character or account name, press **Find** and pick one. Every tab then works on that player.

| Page | What you can do |
|---|---|
| **Players** | See where everyone is, teleport, give items (also to the cash box and to My Camp), teach a skill, give or remove a guardian, set the level and the TM level, send a memo, give membership, kick, close a player's My Camp, shop or chat room. |
| **Blocks and penalties** | Block a character for some minutes (normal, chat, trade, move, My Camp, shop, chat room), or penalize an account for a length of time. |
| **Guilds** | Move guild members, send memos, block or dissolve a guild, open or close guild games. |
| **Spawns** | Summon monsters and NPCs by name from a picker. Remove monsters. |
| **Events** | Plan EXP events and ability events, run the OX quiz, switch Jump Up. |
| **Announcements** | Send a notice or a megaphone notice to everyone. |
| **Map tools** | Tools for the map your GM stands on, such as the music. |
| **My GM** | Log your GM in as GM in the game, flying form, speed, immortal, invisible. |

The panel shows what the server answered. Actions that you cannot take back ask you to confirm first.

For Halloween, Christmas and other seasonal events, use **Tools**, **Events**. See [Making your own content](Making-your-own-content).

All commands are also listed in the panel under **Help**, **GM commands**.

## Step 3. Turn your GM on in the game

Log in to the game with your GM character. Then do one of these:

- In the GM window, open the page **My GM** and log your GM in as GM.
- On the command line: `tposeidon gm game-flag on --gm Boss`.
- In the game chat, type `@login <password>` with the account password.

The GM flag shows the GM eagle and enables the `@` commands. While it is on, the character's class skills are replaced by the GM skills. Turning it off gives the class skills back.

For the flying form of the eagle: `tposeidon gm fly on --gm Boss`. Set the GM flag first.

## Run tool commands from the command line

```
tposeidon gm <command> [arguments] --gm <character> [--password <secret>] [--host <address>] [--port <number>]
```

- `--gm` is the registered GM character. It is required.
- The password of the account is asked for when you do not give it.
- `--host` is `127.0.0.1` by default. The tool connection is local-only by default, so run the commands on the server PC.
- The servers must be running. The commands log in as the GM character through the system server.
- `tposeidon gm --help` prints the full list.

Examples:

```
tposeidon gm char-info Friend --gm Boss
tposeidon gm teleport-zone Friend 23 --gm Boss
tposeidon gm kick Friend "spamming" --gm Boss
tposeidon gm present Friend 1001 5 --gm Boss
tposeidon gm set-level Friend 50 --gm Boss
tposeidon gm super-notice 0 "Maintenance at 8" --gm Boss
tposeidon gm summon-monster 2001 3 23 --gm Boss
```

### The main tool commands

Words in `<>` are needed. Words in `[]` are optional. Put text with spaces in quotes.

#### Players

| Command | What it does |
|---|---|
| `char-info <name>` | Shows account, id, zone, level and money of an online character. |
| `zone-counts` | Lists every zone with characters in it and how many. |
| `char-count <zoneId>` | Counts the characters in one zone. |
| `teleport-zone [who] <zoneId>` | Sends a character (default: the GM) to a zone, 1 to 999. |
| `teleport [who] <to>` | Sends a character next to another online character. |
| `kick <name> [reason]` | Disconnects an online character. With a reason, the player reads it first and is disconnected when the client confirms (about 10 seconds). The account is marked sanctioned. |
| `account-block on\|off <name>` | Marks the account of a character as sanctioned, or back to normal. |
| `memo <name> <text>` | Sends a memo. |
| `set-level <name> <level>` | Raises an online character to a level, 1 to 400. A lower level is refused. |
| `set-tm-level <name> <level>` | Raises the TM level of an online character. |
| `learn-skill <name> <skillId> <level>` | Teaches an online character a skill. No TM points are used. |
| `give-guardian <name> <guardian> <grade> <skillPoints> [skill=<skill>:<level> ...] [rune=<slot 1-5>:<rune>\|none ...]` | Gives a character a new guardian, made like a hatched one. The guardian is a type id or name from the guardian table, the grade is `0` or `plain`, or a number or title of the grade table (for example `Legendary`), skill points are 0 to 255, `skill=` puts a skill card skill (id or name) on it at level 1 to 10 (at most 8), `rune=` puts a rune stone in rune slot 1 to 5 by rune skill id or name (`none` leaves the slot empty, a slot left out keeps the default rune). It takes the first free slot inside the character's guardian slots and is refused with a clear message when they are full. An online player sees it at once, an offline character at the next login. |
| `remove-guardian <name> <slot>` | Removes the guardian in a guardian slot of a character, with its skills and rune stones. Slots count from 1, in the order of the guardian window. If it was the guardian that is out, the next one takes its place; if it was the last one, the character is back to before the awakening. An online player sees it at once, an offline character at the next login. |
| `present <name> <itemId> [count]` | Puts items in the bag of a character who is in the game. |
| `present-box <name> <itemId> [count] [hours]` | Puts items in the cash box. Hours is the period of a timed item. |

#### Your own GM character

| Command | What it does |
|---|---|
| `game-flag on\|off` | Logs the GM character in or out as GM in the game. |
| `fly on\|off` | Flying form or walking form of the GM eagle. |
| `speed <1..4>` | Movement speed. |
| `immortal on\|off` | Immortal mode. |
| `invisible on\|off` | Invisible mode. |

#### Blocks

| Command | What it does |
|---|---|
| `block <type> <minutes> <name>` | Blocks a character. Types: 1 normal, 2 chat, 3 trade, 5 move, 6 My Camp, 7 personal shop, 8 chat room. |
| `block-cause <name> <minutes> <cause>` | Normal block with a cause. The player sees the cause. |
| `unblock <type> <name>` | Lifts a block. |
| `block-list [type]` | Lists blocked characters. |

#### Notices

| Command | What it does |
|---|---|
| `super-notice <colour> <text>` | Notice for everyone in the chat lobby. Colour 0 is the default. |
| `megaphone-notice <header> <text>` | Notice on the megaphone bar, as `[header] text`. |

#### Monsters, NPCs and the map

| Command | What it does |
|---|---|
| `summon-monster <monsterType> [count] [mapId]` | Summons monsters (type 2000 to 3434). |
| `spawn-monsters <monsterType> <count> <radius> [mapId [x y]]` | Summons monsters over a circle. |
| `remove-my-monsters` | Removes the monsters this GM summoned. |
| `remove-monsters` | Removes every monster on the GM's map. |
| `summon-npc <npcType> [line ...]` | Puts an NPC at the GM's position. |
| `set-music <fileName>` | Plays a music file for everyone on the GM's map. |
| `ox-question <text>`, `ox-answer <0..255>`, `ox-give-item <itemId> <count>` | Run an OX quiz. |

#### Player shops, camps and chat rooms

`remove-shop <name>`, `remove-camp <name>`, `remove-camp-id <characterId>`, `remove-chat <name>` close what a player opened.

#### Guilds

| Command | What it does |
|---|---|
| `guild-info <guild>` | Shows id, name, master, creation date and online members. |
| `guild-teleport-zone <guild> <zoneId>` | Sends every online member to a zone. |
| `guild-teleport <guild> <character>` | Sends every online member next to a character. |
| `guild-memo <guild> <text>`, `guild-memo-grade <grade> <guild> <text>`, `guild-memo-all <text>` | Memos to a master, to members up to a grade, or to every master. |
| `guild-block <type> <minutes> <guild> [reason]` | Blocks every online member. |
| `guild-dissolve <guild>` | Dissolves a guild. |
| `guild-games [on\|off\|0..255]` | Shows or sets the flag that lets guilds make and join guild game rooms. |

#### Events

Times look like `2026-10-24T20:00` (your local time) or Unix seconds.

| Command | What it does |
|---|---|
| `exp-reserve <exp%> <tm%> <start> <end>` | Plans an EXP event. |
| `exp-list`, `exp-delete <exp%> <tm%> <start> <end>` | Shows or deletes EXP events. |
| `exp-now <exp%> <tm%>` | Sets extra EXP now, until the next change. `0 0` turns it off. |
| `exp-get` | Shows what `exp-now` set. |
| `ability-reserve <stat> <percent> <start> <end>` | Plans an ability event for a stat (`ap`, `ac`, `dx`, `mp`, `ma`, `md`, `wt`, `da`, `lk`, `hp`, `dp`, `hv`). |
| `ability-list`, `ability-delete <stat> <percent> <start> <end>` | Shows or deletes ability events. |

Example: double EXP for two hours.

```
tposeidon gm exp-reserve 100 0 2026-10-24T20:00 2026-10-24T22:00 --gm Boss
```

## Commands that change the database

These do not need a GM login. PostgreSQL must run. They work while the game servers are stopped.

| Command | What it does |
|---|---|
| `tposeidon gm register --character <name> [--permit-ip <address>]` | Makes a GM character. |
| `tposeidon gm unregister --character <name>` | Takes GM away. |
| `tposeidon gm list` | Lists GM characters. |
| `tposeidon gm member <account> on\|off` | Gives or removes membership (20 percent more walk, run and chase speed, and the PC-room EXP and TM rates). It starts at the next login or zone change. |
| `tposeidon gm member list` | Lists member accounts. |
| `tposeidon gm penalty-kind <code> <name> [kind]` | Adds or renames a penalty kind. The player sees the name at the lobby. |
| `tposeidon gm penalty-time <code> <count> <hours>` | Sets the length of the count-th penalty of a kind. |
| `tposeidon gm penalty <account> <code> ["note"]` | Blocks an account from logging in. |
| `tposeidon gm penalty-release <account>` | Ends an account's running penalties. |
| `tposeidon gm penalty-list` | Lists penalty kinds and running penalties. |

Other server-owner commands:

| Command | What it does |
|---|---|
| `tposeidon cash --account <name> [--grant <amount>]` | Shows or changes item shop cash. |
| `tposeidon cash --account <name> --take <amount>` | Takes item shop cash away. The balance never goes below 0. |
| `tposeidon camp --character <name> --give <camp item id> [--count <n>]` | Adds My Camp items to the account's new items. |
| `tposeidon camp --character <name> --all-matching <text>` | Adds every My Camp item whose name or id matches the text, once each. |
| `tposeidon guild-depot --guild <name> [--tabs <0-10>]` | Shows or sets how many depot tabs a guild has. |
| `tposeidon guild-coins --guild <name> [--add <amount>]` | Shows a guild's coins, or adds some. |

## GM chat commands in the game

The KR 2014 client has no GM chat of its own. The server reads GM commands from normal chat lines that start with `@`. The line is never shown to other players.

Log in first with `@login <password>`, or turn the GM flag on from the GM window. The GM character must be registered, and GM login must be allowed from your address.

| Command | What it does |
|---|---|
| `@login <password>` | Log in as GM. |
| `@logout` | Log out of GM mode. |
| `@teleportselftochr [who] <to>` | Send yourself, or `who`, next to another online character. |
| `@teleportchrtozone [who] <zoneId>` | Send yourself, or `who`, to a zone. |
| `@kick <name> ["reason"]` | Disconnect a character. |
| `@speed <1..4>` | Your movement speed. 1 is normal. |
| `@immortal on\|off` | Immortal mode. |
| `@invisible on\|off` | Invisible mode. |
| `@fly on\|off` | Flying or walking form of your GM eagle. |
| `@learnskill <skillId> <level> [name]` | Teach yourself, or the named online character, a skill. |
| `@level <level> [name]` | Raise yourself, or the named character, to a level (up to 400). |
| `@tmlevel <level> [name]` | Raise your own TM level, or the named character's. |
| `@giveguardian <name> <guardian> <grade> <skillPoints> [skill=<skill>:<level>] [rune=<slot 1-5>:<rune>\|none]` | Give a character a new guardian, made like a hatched one (same words as `give-guardian`). |
| `@removeguardian <name> <slot>` | Remove the guardian in a slot of a character (same words as `remove-guardian`). |
| `@color on\|off` | Show your chat lines in the GM colour. |
| `@content reload` | Load your content packs again without a restart. |
| `@script reload` | Load your scripts again without a restart. |
| `@memo <name> "text"` | Send a memo. |
| `@rmvplayershop <name>`, `@rmvmycamp <name>`, `@rmvmychat <name>` | Close a player's shop, My Camp or chat room. |
| `@supernotice [colour] "text"` | Notice to everyone in the chat lobby. |
| `@block <name> <days> ["reason"]` | Normal block for days. 0 lifts it, -1 blocks for 15 days. |
| `@chatblock`, `@moveblock`, `@tradeblock <name> <minutes>` | Block chat, movement or trading. 0 lifts it, -1 blocks for 15 days. |
| `@blockmycamp`, `@blockmyshop`, `@blockmychat <name> <minutes>` | Block My Camp, personal shop or chat room. |
| `@chatblocklist`, `@moveblocklist`, `@tradeblocklist` | List blocked characters. |
| `@summonmonster <monsterType> [count]` | Summon monsters where you stand. |
| `@item <itemId> [count] [name]` | Put an item in your bag, or in the named character's bag. |
| `@cashitem <itemId> [count] [hours] [name]` | Put an item in the cash box. |
| `@campitem <campItemId> [count] [name]` | Add a My Camp item to the account's new items. |
| `@member <name> on\|off` | Give or remove membership for the character's account. |
| `@commandhelp` | Print the help lines of the client data. |

If a command is not understood, the answer tells you to type `@commandhelp`.

## Scripts

The map editor makes NPC dialogues and quests without code, see [Making your own content](Making-your-own-content). You can also write them yourself as plain text script files (`.tscript`). The commands `tposeidon scripts check`, `tposeidon scripts reload` and `tposeidon scripts folder` check them, reload them and print their folder. The script language is described in the repository: https://github.com/DeltaForceT/tPoseidon/tree/main/docs/scripting
