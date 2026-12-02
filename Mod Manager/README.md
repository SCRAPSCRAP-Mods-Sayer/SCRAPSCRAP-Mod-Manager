# SCRAPSCRAP Mod Manager

Version 0.3.1 for the Windows Steam build of SCRAPSCRAP.

## Install

1. Install BepInEx 6 for Windows x64 Unity IL2CPP in SCRAPSCRAP and launch the game once.
2. Close the game. In Steam, open **SCRAPSCRAP → Manage → Browse local files**.
3. Copy the included BepInEx folder into the folder containing scrapscrap.exe. Allow it to replace older Mod Manager files.
4. Launch SCRAPSCRAP and click **Mods** at the bottom left of the title screen.

The panel lists installed plugins with a valid manifest. If a mod provides a switch, your choice is saved across launches. A mod that requires a restart shows a reminder when you change it.

Use the mouse wheel or drag the scrollbar when the list has more than five entries.

To try the list with 50 sample entries, close the game and set `ShowDummyMods = true` under `[Preview]` in `BepInEx/config/scrapscrap.modmanager.cfg`. Set it back to `false` to hide them.

## For mod creators

- [Write your manifest](docs/manifest.md) to list your mod and its restart requirement.
- [Add an On/Off switch](docs/api.md) with a short C# example.
