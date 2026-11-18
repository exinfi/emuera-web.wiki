# Resource Packs

## Brief Primer: How Emuera loads a game

An Emuera game is a folder. The engine reads what it needs from fixed places inside that folder, and the path of a file decides what the engine does with it:

| Folder | What the engine takes from it |
| --- | --- |
| `ERB/` | the game's scripts (`.ERB`, `.ERH`) |
| `CSV/` | data tables and settings (`.csv`, `.erd`, `.config`) |
| `resources/` | images, and the tables that describe them (`.csv`) |
| `sound/` | sound files |
| `font/` | fonts (`.ttf`, `.otf`) |
| `dat/` | text-like files the scripts read while running (`.txt`, `.xml`, `.json`, `.ini`, `.tsv`, `.html`) |

Anything outside these places, or of another file type, is ignored (usually). Folder and file names are not case sensitive.

## What a resource pack does

A resource pack is an extra zip file that is laid over the game's own files when the game loads. If a file in a resource pack is already present in the game, the resource pack will replace it. If a file is new, it is added. The original game itself is never permanently modified, just overlayed on. Use a pack for mods, patches, replacement or additional images, translated data, or anything else you would normally copy into the game folder.

Packs are added in the control panel, under **Resource packs → Add pack zip…** (or by dropping the zip on the page), and they are stored in your browser. They are not tied to one game: the same list applies to whatever game you load next.

- **Order matters.** When two packs contain the same path, the later one in the list wins, and packs always win over the base game. You can reorder packs.
- **Enable or disable** a pack without removing it. Each entry shows its size and whether it carries scripts (ERB) or data (CSV).
- Changes apply the next time a game loads. **Apply: reload game** reloads the open game with the current list.

## How a pack is structured

Build the pack the way the game folder is built. Put any of the folders from the table above (`ERB/`, `CSV/`, `resources/`, `sound/`, `font/`, `dat/`) at the top of the zip, or inside one wrapper folder. The page finds them either way.

```
mypack.zip
  pack.txt            (optional, see below)
  resources/
    Title.png
  CSV/
    Chara5.csv
```

If the page cannot find any of the expected folders, it tells you and does not add the pack.

> **Warning: packs can add code.** Script files in a pack's `ERB/` folder run as part of the game, with the same access any game script has. Only add packs from people you trust, as you would with any mod, and be aware that a pack written for one version of a game may stop working, or break the game, after the game updates. The pack list marks packs that contain scripts.

## Optional pack information: pack.txt

A plain text file named `pack.txt` can be added for pack information next to the base folders in your zip. This will display in the pack list but won't be loaded in the game.

Lines of the form `Key: value` fill in these fields (the key can be written in any letter case, and `:` or the full-width `：` both work): `Name`, `Author`, `Version`, `Game` (or `For`), `URL`, `Description`.

Unkeyed text is read as Description, so if all you want is a brief blurb you can just write what you want as plain text with no key.

```
Name: Example pack
Author: Someone
Version: 1.2
Game: eraGame
URL: https://example.com/mypack
Description: Replaces the title image and adds two custom portraits.
```
