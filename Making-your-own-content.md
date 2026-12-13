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

**A new map.** Press **New map...**, choose a map to start from, and give it a number, a name and a file name. It opens with the art and walls of the old map and without its NPCs and monsters. Add a portal that leads there, and one that leads back. Save, and restart the game servers.

## NPC dialogues

Click an NPC on the map. You see its picture and a preview of what it says.

- **Easy**: tick what the NPC offers, write its lines, and add a reward or a quest.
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

**Tools**, **Shops** shows every NPC seller on every map with its goods. Add or remove an item, change the price rate, mark it as out of stock, or add a seller. **Save and apply** tells you when the servers use it. The game sorts NPC goods by price, cheapest first.

**Tools**, **My Shop** is the cash shop. Search for an item, set a price and press **Save and put on sale**. The panel shows the shop window the way players will see it. Publish a launcher update so your players get the new list.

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

Decide what monsters drop and what drilling finds.

1. Choose a map, then a monster or **Drilling**.
2. The list shows every item with its chance for one kill or one find.
3. Search for an item, set the chance and the count, and press **Add**.

A drop can have a first and a last day, and it can count on every map. **Change** or **Turn off** an original drop, and **Put the original back** when you want it again. Running servers use a change right away.

To make everything drop more, change the rate in **Settings**, **Rules** instead.

## Events

Halloween, Christmas, New Year and Valentine's Day come ready-made, with their characters, quests, monsters and drops. Start one by hand, or let it follow the calendar every year. You can change all of it.

Megalopolis can wear its Halloween or Christmas decorations while the event runs. Players get the decorated map through the launcher, so keep the panel open when an event starts by date.

You can also make your own event with your own characters, quests, monsters and rewards.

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
