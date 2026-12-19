# Making your own content

Everything on this page is in the panel under **Tools**. Each tool opens in its own window. The bigger ones offer to show you around the first time, and the **?** button starts the tour again.

You need a finished setup with your client folder set, because the pictures and the game data come from your own client. Nothing in your client is changed while you edit.

> Try new things on a server without players first. Back up `server-data` together with your database.

## How it fits together

What you make is saved as a **content pack** in `server-data/content`. A pack holds your own rows and drawings, never game files.

1. You edit and save.
2. **Apply to test server** puts NPCs, monsters, portals and blocked cells into the running world. New maps, items, monsters and quests need a restart of the servers.
3. When you press **Play**, your own client gets your packs, so you see what players will see.
4. **Publish** sends it to your players through the launcher. The launcher builds the changes on each player's PC from that player's own client. See [Making your own launcher](Making-your-own-launcher).

## Map editor

1. Choose a map in the list on the left.
2. Drag an NPC, a monster spot or a portal to move it. Take new ones from the **Library** on the right and drop them on the map.
3. Use **Block cells** and **Free cells** to change where players can walk.
4. Use the **Tiles** tab to paint the ground, and the **Objects** tab to place objects from the map's own art.
5. Press **Save pack**, then **Apply to test server**.

Undo and redo work for everything.

**Map music.** Press **Map music** in the bar above the map. The window shows the music the open map has now (or that it has none) and the original music, and lists the music files in your client's `data/music` folder. Pick a file and press **Use for this map**; the map plays it in the game from then on. If the panel can play the file type (mp3 and wav on Windows), **Preview** plays the first seconds, and if it cannot, there is no preview. **No music** removes the music from a map that has other sounds, and **Back to the original** undoes your choice for that map. The window also lists every map whose music you changed. The choice goes into the same game pack as the Game data editor: it is written into your client files and the server copy, kept in the pack's backups, sent to players by the launcher like any other pack change, and it stays after you run the client translator. The game server does not read map music, so it needs no restart. If the game client is running, close it and choose again so the files can be written.

**Day and night music (1.3.0).** The top of the Map music window has a choice. **Same music all day** is the default and works as above. **Day and night** gives the map one track for the day and one for the night; like the original game, the day track also plays at evening and dawn, a little softer. **Each time of day** gives daytime, evening, night and dawn a track of their own. In the two longer modes, pick a time in the list, pick a file, and press **Use for this time of day**; **No music at this time** leaves that time silent (a map needs at least some sound, so the last time can only be silenced if the map has other sounds). Maps that already have day and night music in the original open in the right mode, with each time showing its track. The panel writes the rows the same way the original's day and night maps are written, one row per track with the times it plays at, so **Back to the original** restores everything.

**A new map.** Press **New map...**, choose a map to start from, and give it a number, a name and a file name. It opens with the art and walls of the old map and without its NPCs and monsters. The window also has an optional **Background music** box, so the new map can start with music; you can change it later with **Map music**. Add a portal that leads there, and one that leads back. Save, and restart the game servers.

## NPC dialogues

Click an NPC on the map. You see its picture and a preview of what it says.

- **Easy**: tick what the NPC offers, write its lines, and add a reward or a quest.
- **My Shop Cash as a reward**: in the block editor, add **Give My Shop Cash** with an amount to an answer, for example after "Reward", and the player gets that much cash in the My Shop. **Take My Shop Cash** takes it back (the balance never goes below 0). The preview shows it, and the player sees a line with the new balance. It works when the item shop of your server keeps a balance (the cash setting is **balance**).
- **Script**: the same dialogue as a script. Mistakes are shown while you type. The [scripting reference](https://github.com/DeltaForceT/tPoseidon/tree/main/docs/scripting) has the language.
- **Flow**: the whole dialogue as a chart. Red boxes need attention.

The original dialogue is never lost. **Use original dialogue** brings it back.

## Quests

Click an NPC and press **Add quest**.

1. Write the title and the text the NPC offers it with.
2. Add requirements if you want: a level, or other quests.
3. Add one or more steps, with monsters to defeat and items to bring.
4. Choose the reward: Galder, EXP, TM and items.
5. Press **Try it** and play the quest inside the editor.

The editor lists every problem before it saves. New and changed quests made here are live after **Apply to test server**.

## Shops

NPC sellers and the My Shop cash shop are now sections of the [Game data editor](Game-data-editor) (**Tools**, **Game data editor**, **Shops** and **My Shop**). They work as before. Publish a launcher update after changing My Shop, so your players get the new list.

## Fashion

A dressing room for your characters.

1. Choose one of your characters, or an animal and a job stage.
2. Click clothes in the **Wardrobe** to put them on. You only see what this character can wear.
3. Under **Colours**, click a colour, pick one from the character, or press **Roll the dice**.
4. Give the piece a name, a level and a price, and press **Save**.

**Draw your own.** Click **Draw a hat**, a cape, a weapon, a shield, a head piece or a face piece. Paint right on the character, turn it around and look at every side. If you like your own paint program better, save the template, paint over it and load it back. Body clothes can only be recoloured, because every animal has its own cut.

**Where players get it.** My Shop, an NPC seller, a prize machine, or a gift at login. You can choose more than one. Restart the servers afterwards.

**Wear it now** restarts the servers, opens your game and puts the clothes in your bag. Players who are online are disconnected, so do it while nobody plays.

More in the [fashion guide](https://github.com/DeltaForceT/tPoseidon/blob/main/docs/tools/fashion.md).

## Drops

What each monster drops is in the [Game data editor](Game-data-editor), **Monsters**, on the monster's own card. What drilling finds on a map, and what every monster on that map drops, is in the **Drops** window of the map editor; it follows the map you have open.

A drop can have a first and a last day, and it can count on every map. **Change** or **Turn off** an original drop, and **Put the original back** when you want it again. Running servers use a change right away.

To make everything drop more, change the rate in **Settings**, **Rules**, or plan a rate event (below).

## Events

Halloween, Christmas, New Year and Valentine's Day come ready-made, with their characters, quests, monsters and drops. Start one by hand, or let it follow the calendar every year. You can change all of it.

Megalopolis can wear its Halloween or Christmas decorations while the event runs. Players get the decorated map through the launcher, so keep the panel open when an event starts by date.

You can also make your own event with your own characters, quests, monsters and rewards.

**Rate events** raise EXP, TM, Galder and item drops, and the chances of compounding, maturing, refining and random drilling spots, for as long as they run. 1 is normal, 2 is double. Every event has these on its **Rates** tab.

**The Planner** shows every event on a calendar by month, week or day. Click a day to plan an event there, or drag an event to move it. Planned events start and end by themselves, with no restart.

## Content packs

**Tools**, **Content packs** lists all your packs and their check result. You can make a pack here by hand, with your own items and monsters:

1. Press **New pack** and choose an id and a name.
2. Let the panel find free numbers for your items or monsters.
3. Add a table and rows. Use an existing item or monster as the template and change what should be different.
4. Fix what the check tells you, then save and restart the servers.

**Switch off** turns a pack off without deleting it. **Remove** deletes it. The panel refuses both while a player still owns an item from the pack, and tells you where the item is.

To use a pack somebody gave you, copy the `.tpack.json` file (and its folder, if it has one) into `server-data/content`. Check it first with `tposeidon content check <file>`.

Every table and every error message is explained in the [content pack guide](https://github.com/DeltaForceT/tPoseidon/blob/main/docs/tools/content-packs.md).

## The Abyss Dungeon

The shipwreck dungeon was planned for the game but never released. It is an option and off by default, because you and your players need files that a 2014 client does not have. The [Abyss Dungeon guide](https://github.com/DeltaForceT/tPoseidon/blob/main/docs/tools/abyss-dungeon.md) lists them.

## Going back

- One pack: **Switch off** or **Remove** it.
- Your own client: **Settings**, **Maintenance** puts the original game data back.
- A player's client: **Options** in the launcher has a button that restores the game data.
