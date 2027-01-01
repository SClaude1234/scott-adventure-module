# Scott's Adventure Module

Personal Foundry VTT scenes with walls, doors, lighting and, where the map needs them, several levels. Made for Foundry VTT v14 (build 364). Free and unofficial.

## Install

1. On the Foundry setup screen, open **Add-on Modules** and select **Install Module**.
2. Paste this link into **Manifest URL**:
   `https://github.com/SClaude1234/scott-adventure-module/releases/latest/download/module.json`
3. Open your world and turn on "Scott's Adventure Module" in **Manage Modules**.
4. Open its compendium and import the scenes you want.

Keep the module turned on. The scenes load their images from it.

## Updates

Use **Update** on the Foundry setup screen. An update refreshes the compendium, but it does not change scenes that are already in your world. Import a scene again to get its changes.

Version 1.2.0 added 25% padding around every map. It moves the map inside the scene, so do not copy walls, lights or tokens by position from a scene that you imported from an earlier version.

Scenes imported from an older version of this module under a different name still load their images from it. Keep it installed until you have replaced those scenes.

## Reset a scene

Each scene has a **Reset Scene** button on the map, in the empty space above the top left corner. Only GMs see it. It asks before it does anything, and you cannot undo it.

- **It restores:** walls, doors, lights, tiles, regions, levels, grid, darkness, weather and vision settings. It also clears the explored fog for all players.
- **It keeps:** tokens, notes, drawings, sounds, and the scene's name and permissions. Delete your test token yourself.
- **Items that you added:** they stay, unless you tick the box in the dialog. Spell areas left on the map can count as added regions.
- **After a module update:** the button restores the scene to the newly installed version of the map.

The button needs a scene imported from version 1.2.0 or later.

## If the compendium does not open

Create an empty scene, right-click it, choose **Import Data** and pick a file from the module's `fallback` folder.

## Credits

Maps by Matt "Double King" Shiffler. They are not my work. The originals are a [free download here](https://nimblerpg.com/pages/start).

The map images remain the property of their owners. This module is independent and unofficial.
