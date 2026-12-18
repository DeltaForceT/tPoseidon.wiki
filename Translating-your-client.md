# Translating your client

The KR 2014 client is in Korean. tPoseidon can turn it into English, Brazilian Portuguese, Japanese or Simplified Chinese for you, built from your own unmodified client. You don't need any other files or tools.

Everything to do with the client language lives in **Tools**, **Translation studio**. The arrow beside **Play** opens it too.

## One click: Client language

1. Open **Tools**, **Translation studio**. **Client language** is the first section.
2. Check the banner at the top. It tells you whether your client is an unmodified KR 2014.01.28 client. If no client folder is set, set it in **Settings**, **Game client** first.
3. Pick a language and press **Apply**. A bar shows how far it is.
4. Restart the servers, so NPC names and talk follow the new language too.

That's it. About 92% of the game text is translated in every language, including everything you meet while playing. Words drawn inside pictures (window titles, buttons, map names, banners) are redrawn in the new language as well.

- **Status** says which language the game starts in and how many lines are translated.
- **Restore original** puts your client back exactly as it was. Picking Korean and pressing Apply does the same.
- Your original files are kept. Every file tPoseidon changes is listed on [What tPoseidon changes in your game client](https://github.com/DeltaForceT/tPoseidon/blob/main/docs/client-changes.md).
- Changes you made in the [Game data editor](Game-data-editor) are kept when you translate, and the other way round.

Please don't edit `libconfig_eng.dat` (or the Japanese and Chinese files) by hand or with other tools. The translator rebuilds those files, so hand edits get lost. Make your changes in the Game data editor instead.

## Don't like my wording? Change it

Somewhere in more than 100,000 lines there's a line you'll read and think "who wrote this?" (It was me. Sorry.) The other sections of the Translation studio let you change any of it. Pick the language you are editing in the **Language** box at the top. Your wording is saved in your own tPoseidon data folder and wins over mine. Only the lines you changed are kept.

### Lines

Every line of game text in one list: the Korean, my wording and yours.

- **Search** by the Korean, the current wording or where it is used.
- **Filter** by All lines, My lines, No wording yet or Lines with problems.
- **Filter by type:** NPC names, NPC dialogue, monster names and notes, item names, item descriptions, skill names, skill descriptions, quests, maps and places, UI and windows, system messages, or Other.
- Pick a line, write your own wording and press **Save line**. **Back to built-in** gives you mine again.
- A line is refused, with the reason, when its tags, `%` codes, backslash codes or line breaks differ from the Korean, when Korean letters are left in it, or when the language can't show one of its characters. The studio also warns you when a text may not fit its box in the game.

### Windows

The studio draws the game's windows the way the client does, from your own client, in the game font: Equipment, Items, Quests, Skills, Party, Party information, Create party, Friends, Options, Chat bar, Bottom bar, My View and My Shop.

- Click a text to pick it and edit its line.
- Drag a text to move it, or drag its right edge to make its box wider.
- The list under the window shows every label in red when it doesn't fit.
- **Restore this window's layout** puts one window back.

### Test and share

- **Apply and test** writes your wording and layout into the client. Close the game first, then start it again to look.
- **Export my wording** saves your lines to a file you can share.
- **Import wording** loads a file someone else made. It says how many lines it took and why it refused any.

## Coming next

A **Pictures** section, so you can change the words drawn inside images yourself.
