# tPoseidon wiki

tPoseidon is a free server emulator for the Trickster Online KR 2014 client. It runs every server the game needs (login, channel, master, system and game) on your own PC. You can play again, and you can host for your friends.

I aim for the original game: the same screens, the same flow, the same mechanics, and 1x rates out of the box.

tPoseidon is in beta. You can make a character and play a good part of the game, but you will find bugs and missing systems. See [Troubleshooting and FAQ](Troubleshooting-and-FAQ) when something breaks.

## What you need

1. A Windows PC (64-bit). Releases are Windows x64 only for now.
2. PostgreSQL 14 or newer. It stores accounts and characters. The [Installing](Installing) page shows how.
3. The 2014.01.28 KR game client. Every player uses their own copy. I do not provide it, and I do not link to it.

Nothing else. The release packages carry their own .NET runtime.

## Where to start

Follow the pages in this order.

1. [Installing](Installing): install PostgreSQL, download tPoseidon, run setup, start the servers.
2. [Choosing who plays](Choosing-who-plays): only you, your home network, or the internet. Which ports to open.
3. [Accounts and character slots](Accounts-and-character-slots): make an account for every player.
4. [Playing and the launcher](Playing-and-the-launcher): start the game, and let friends join from their own PCs.

Then, when you need them:

- [The control panel](The-control-panel): the main window, the "..." menu, the quick-access bubble and the logs.
- [Client check](Client-check): scan and fix the client folder.
- [Making your own launcher](Making-your-own-launcher): a launcher with your server's name and look, news and updates.
- [Game master tools](Game-master-tools): make a GM character and use the GM commands.
- [Updating and backups](Updating-and-backups): update to a new version without losing data.
- [Hosting securely](Hosting-securely): HTTPS, the connection guard and keeping your keys safe.
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ): common problems, where the logs are, how to report a bug.

## What works

The list of what works, what needs testing and what is not built yet is in the repository: [SYSTEMS.md](https://github.com/DeltaForceT/tPoseidon/blob/main/docs/beta/SYSTEMS.md). Read it before you start. Things listed as not built are not bugs.

## Beta rules in short

- During the beta I offer downloads and take bug reports and suggestions. Code contributions and forks open at version 1.0.
- You can download it, run it, and host it for yourself and your community. Do not publish modified builds or forks, and do not re-upload the packages.
- There are no wipes. Your accounts and characters live in your own database. Back up before every update.
- Never share client or game files in this project's spaces.
- Put your version in every bug report, for example `0.75.2-beta`. The command `tposeidon status` prints it.

## Help and community

Join the Discord server: https://discord.gg/RAfSMmBm7

- `#announcements`: every new release.
- `#help-setup`: questions about installing and hosting.
- `#bug-reports`: report a problem.
- `#suggestions`, `#general` and `#screenshots`.

Game files and client files are not allowed on the Discord server. Posts that share or ask for them are removed.

Downloads: https://github.com/DeltaForceT/tPoseidon/releases
