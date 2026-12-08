# Project Zomboid Character Editor

A single-file, offline editor for Project Zomboid (Build 42) character saves. Open `pz-character-editor.html` in any modern browser, drop in your `players.db`, fix your character, and download the result. There is nothing to install, and your save never leaves your computer.

## What it does

- **Revive and heal** a dead character: clears the death flag, restores every body part, and removes bites, wounds, bleeding and the zombie virus.
- **Edit body parts**: set health per part and clear individual wounds.
- **Edit stats**: hunger, thirst, fatigue, endurance, stress, pain and more.
- **Edit skills**: skill levels and XP.
- **View traits** (read-only).
- Works with both single-player (`localPlayers`) and multiplayer (`networkPlayers`) saves, and lets you pick a character when there are several.
- Handles any text encoding inside the database (UTF-8, UTF-16), so non-Latin names such as Cyrillic or Chinese read correctly.
- Interface in English and Russian, with light and dark themes.

## How to use

1. Close the game.
2. Find `players.db` in `Zomboid/Saves/<mode>/<save name>/`.
3. Drag it onto the page, make your changes, and click **Download players.db**.
4. Replace the old file with the new one. Keep a backup. The page has a button to download a copy of the original.
5. If `players.db-journal` or `players.db-wal` sit next to it, delete them while the game is closed.

## How it stays safe

- Only numbers inside the file are edited. The file size never changes, and every other byte is left untouched.
- The editor locates the character data by its structure and refuses to edit anything it does not recognise.
- Before download, the result is re-read and checked: file size, character structure, and that only known fields changed.
- The page makes no network requests. The code is a single HTML file you can read.

## Compatibility

| Version | Status |
|---|---|
| Build 42, world version 253 (42.23.0-RC-2) | Verified |
| Other Build 42 versions (about 249 and later) | Expected to work, not verified |
| Build 41 and older | Not supported; the editor refuses to open them |

Revive and heal were confirmed to work in-game. Stat and skill edits have not been tested in-game, so try them on a copy first.

## Limitations

No teleporting, renaming, adding or removing traits, or inventory editing. These would change the file size or use formats that have not been verified.

## Reporting problems

If a save is not recognised, open an issue and attach `players.db` (or say which game and world version it came from).

## Disclaimer

Always back up your saves. Use at your own risk.

## License

Add a license of your choice (for example MIT) before publishing.
