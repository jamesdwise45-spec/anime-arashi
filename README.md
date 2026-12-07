# Anime Arashi

A lobby for rollback anime arena fighters on Windows.

**[Download the latest release](../../releases/latest)**: unzip it and run `AnimeArashi.exe`. Nothing else to install.

## Games

| Game | What Anime Arashi does |
|---|---|
| **J-Stars Victory VS+** (J-Stars shadPS4 build) | Live list of open online rooms for your edition and build, one-click start into the game's online lobby, Join copies the room code. Matches run in the game with rollback. |
| **Gens V2** (UNSG V2) | Checks your install file by file and opens V2's launcher. Matches run in V2's own Online Battle. |

Anime Arashi doesn't include or download any game: you need your own copies.

## Getting started

1. Download `AnimeArashi-<version>-win-x64.zip` from [Releases](../../releases/latest) and unzip it anywhere.
2. Run `AnimeArashi.exe`. The app is new and not code-signed, so Windows SmartScreen may warn you: choose **More info**, then **Run anyway**.
3. If a game isn't found automatically, its page shows a **Set up** card: press **Choose folder**.
   - J-Stars: the folder with `shadps4.exe` and `BUILD.json`. Switch Online on once in the J-Stars launcher.
   - UNSG V2: the folder with `UNSG V2 Launcher.exe`.

Each release lists a SHA-256 checksum for the zip. Anime Arashi shows an **Update** button when a newer release is out; it opens this page in your browser and never installs anything by itself.

## Privacy

Anime Arashi saves only the game folders you choose (`%APPDATA%\ArenaLobby\settings.json`). It only talks to the J-Stars lobby server, to read the room list, and to this page's releases, to check for updates. It sends no personal data and never changes game files.

## Notices

Unofficial fan project, not affiliated with or endorsed by the makers or publishers of any game it launches. Fonts: Barlow Condensed, Inter and JetBrains Mono (SIL Open Font License 1.1). Flame swirl icons from the Arashiboards community. See `NOTICE.txt` in the release zip.
