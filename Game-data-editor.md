# Game data editor

**Tools**, **Game data editor** lets you change the game's own data without touching a file by hand: skills, items, equipment, monsters and their drops, recipes, boxes and level-up gifts, NPC shops, My Shop, set bonuses, pets and growth tables. Pick a section in the list on the left.

## How saving works

- **Your changes live in a change pack.** The original files are never edited in place, so you can always go back.
- **Save does everything.** It backs up every file it is about to change, writes your changes into your client and the server data, and reloads them on your running server. Most changes count right away.
- **Compare and undo.** Every changed value shows the original next to it. **Reset** puts back one field or one entry. **Undo** and **Redo** work in every section.
- **What the pack changes** lists every change, with the old and the new value.
- **Limits are checked** before you can save, so you can't write a value the client or server can't hold.
- **Backups and restore.** Every save keeps a copy of the files it changes, and you can put any of them back.
- **Export and import** writes your changes to one file, or brings in a file made on another server.
- **It works with the translator.** Translating your client keeps your changes. See [Translating your client](Translating-your-client).

Things every section shares:

- **Search and filters** that fit the section, and "Only what I changed".
- **Clone** copies an entry to a free number as a new one (items start at 100000).
- **Change many at once** applies a percentage, an added number or a fixed value to everything in the filtered list.
- **Where is this used** links take you to every place an entry appears.
- **Shared pickers.** Anything one tool makes shows up in every other tool right away.
- **Previews** draw item and skill descriptions and gift mails the way the game's own windows show them.

## The sections

- **Skills.** Four tabs per skill. **Numbers**: mana, delay, range, cooldown and the effect table for every level, Master included. **Formula**: build damage, healing and buff formulas from blocks, with a plain sentence and live numbers against a test dummy. **Master item**: the item and count the skill master asks for. **Name and icon**: rename the skill, change its description and icon.
- **Items.** Every column of every item, with its picture, description and effects. Use your own PNG for an item's icon or pictures. **My Shop Cash when used** (the first row of the item): set an amount above 0 and the item is used up when a player uses it, adding that much My Shop Cash to the account. The player sees the new balance in a line and in the My Shop the next time it opens. Set it back to 0 for a normal item. It needs the item shop cash setting to be **balance**.
- **Equipment.** Weapons, armour, accessories and fashion: stats, look, speed, maturing, and **Element and resistance** (you can add an element row to gear that has none). **Open in the Fashion studio** shows it on a character.
- **Monsters.** Stats, rewards, speed, behaviour (including hits per swing), element and look, and **what it drops** on your server, map by map, with dates if you like. You can give a monster its own look from a drawing sheet.
- **Recipes.** Compounding, mixing, maturing and the other making tables, and which NPC lists offer each recipe.
- **Boxes.** Gift boxes, random boxes and key boxes with every reward and its chance. A switch at the top shows the **Level-up gifts**: the mails characters get at each level, per job.
- **Shops.** The NPC sellers and their goods, on every map.
- **My Shop.** The cash shop goods, with a window preview you can arrange by drag and drop. Publish a launcher update so your players get the new list.
- **Set bonuses.** Equipment and fashion sets: the pieces, and the bonus for wearing the complete set.
- **Pets.** Bonus properties, level up and evolution, feeding and the other pet tables.
- **Growth tables.** EXP per level, TM levels and the other growth tables.
- **Export and import.** Share your changes as one file.

Drilling drops and the drops of every monster on one map are in the **Drops** window of the [map editor](Making-your-own-content#map-editor).
