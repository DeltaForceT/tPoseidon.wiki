# tPoseidon wiki

tPoseidon is a free server emulator for the Trickster Online KR 2014 client. It runs every server the game needs (login, channel, master, system and game) on your own PC. You can play again, and you can host for your friends.

I aim for the original game: the same screens, the same flow, the same mechanics, and 1x rates out of the box. When you want your own world, the control panel has editors for maps, NPCs, quests, clothes and events, a Game data editor for skills, items, monsters, shops and much more, and a translator that turns the client into English, Brazilian Portuguese, Japanese or Simplified Chinese.

The current version is 1.2.0. That does not mean it is free of bugs. See [Troubleshooting and FAQ](Troubleshooting-and-FAQ) when something breaks.

## What you need

1. Windows 10 or 11 (64-bit), or Linux x64.
2. PostgreSQL 14 or newer. It stores accounts and characters. The [Installing](Installing) page shows how.
3. The 2014.01.28 KR game client, unmodified. Every player uses their own clean copy, not one changed by another server or tool. I do not provide it, and I do not link to it.

Nothing else. The release packages carry their own .NET runtime.

## Where to start

Follow the pages in this order.

1. [Installing](Installing): install PostgreSQL, download tPoseidon, run setup, start the servers.
2. [Choosing who plays](Choosing-who-plays): only you, your home network, or the internet. Which ports to open.
3. [Accounts and character slots](Accounts-and-character-slots): make an account for every player.
4. [Playing and the launcher](Playing-and-the-launcher): start the game, and let friends join from their own PCs.

Then, when you need them:

- [The control panel](The-control-panel): the main window, every page, the bubble and the logs.
- [Translating your client](Translating-your-client): play in English, Brazilian Portuguese, Japanese or Simplified Chinese, and change any wording you like.
- [Making your own content](Making-your-own-content): maps, NPC dialogues, quests, clothes, events and content packs.
- [Game data editor](Game-data-editor): skills, items, equipment, monsters and drops, recipes, boxes, shops, My Shop, sets, pets and growth.
- [Game master tools](Game-master-tools): make a GM character and use the GM window and commands.
- [Making your own launcher](Making-your-own-launcher): a launcher with your server's name and look, news and updates.
- [Client check](Client-check): scan and fix the client folder.
- [Updating and backups](Updating-and-backups): update to a new version without losing data.
- [Hosting securely](Hosting-securely): HTTPS, the connection guard and keeping your keys safe.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ): common problems, where the logs are, how to report a bug.

## What works

[SYSTEMS.md](https://github.com/DeltaForceT/tPoseidon/blob/main/docs/beta/SYSTEMS.md) lists every system and says whether I have seen it work in play. Things listed as not built are not bugs.

What changed in each version is in the [changelog](https://github.com/DeltaForceT/tPoseidon/blob/main/CHANGELOG.md).

## The rules in short

- tPoseidon is free software under the [GNU GPL, version 3 or later](https://github.com/DeltaForceT/tPoseidon/blob/main/LICENSE). Run it, change it, host it and share it. If you give a changed version to others, give them the source too.
- There are no wipes. Your accounts and characters live in your own database. Back up before every update.
- Never share client or game files in this project's spaces. They do not belong to me and the license does not cover them.
- Put your version in every bug report, for example `1.2.0`. The command `tposeidon status` prints it.

## Help and community

Join the Discord server: https://discord.gg/7nvdKhMhE

- `#announcements`: every new release.
- `#help-setup`: questions about installing and hosting.
- `#bug-reports`: report a problem.
- `#suggestions`, `#general` and `#screenshots`.

Game files and client files are not allowed on the Discord server. Posts that share or ask for them are removed.

Downloads: https://github.com/DeltaForceT/tPoseidon/releases
