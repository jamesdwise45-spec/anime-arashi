# Anime Arashi

A lobby for rollback anime arena fighters on Windows.

**[Download the latest release](../../releases/latest)**: unzip it and run `AnimeArashi.exe`. Nothing else to install.

## Games

| Game | What Anime Arashi does |
|---|---|
| **J-Stars Victory VS+** (J-Stars shadPS4 build) | Live list of open online rooms for your edition and build, one-click start into the game's online lobby, Join copies the room code. Matches run in the game with rollback. |
| **Gens V2** (UNSG V2) | Checks your install file by file and opens V2's launcher. Matches run in V2's own Online Battle. |

## The lobby (0.2)

Pick a name, see who's online for each game, chat, and press ⚔ to challenge someone. When they accept, a match card
walks you both into the game: for J-Stars the challenger's room code goes straight to the other player's clipboard;
for Gens V2 the room name and password arrive with copy buttons. Block and Report are on every name.

Anime Arashi doesn't include or download any game: you need your own copies.

## Getting started

1. Download `AnimeArashi-<version>-win-x64.zip` from [Releases](../../releases/latest) and unzip it anywhere.
2. Run `AnimeArashi.exe`. The app is new and not code-signed, so Windows SmartScreen may warn you: choose **More info**, then **Run anyway**.
3. If a game isn't found automatically, its page shows a **Set up** card: press **Choose folder**.
   - J-Stars: the folder with `shadps4.exe` and `BUILD.json`. Switch Online on once in the J-Stars launcher.
   - UNSG V2: the folder with `UNSG V2 Launcher.exe`.

Each release lists a SHA-256 checksum for the zip. Anime Arashi shows an **Update** button when a newer release is out; it opens this page in your browser and never installs anything by itself.

## Privacy

Anime Arashi saves the game folders you choose (`%APPDATA%\ArenaLobby\settings.json`) and, for the lobby, your name, region, block list and a random key that makes the name yours (`lobby.json`, `identity.dat`, the key encrypted for your Windows user). It talks to the J-Stars lobby server (room list), the Anime Arashi lobby server (your name, region, status and J-Stars build, chat kept 24 hours, a salted hash of your network address for abuse limits) and this page's releases (update check). It never reads J-Stars' install id or tokens and never changes game files.

## Notices

Unofficial fan project, not affiliated with or endorsed by the makers or publishers of any game it launches. Fonts: Barlow Condensed, Inter and JetBrains Mono (SIL Open Font License 1.1). Flame swirl icons from the Arashiboards community. See `NOTICE.txt` in the release zip.
