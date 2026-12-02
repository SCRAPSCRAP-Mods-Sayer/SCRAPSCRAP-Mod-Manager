# Write a mod manifest

Make a JSON file beside your mod DLL in BepInEx/plugins. Name it after your BepInEx plugin GUID, followed by .scrapscrap-mod.json.

This is the file layout for a mod with the GUID example.scrapscrap.demo.

```text
BepInEx/plugins/ExampleMod/
  ExampleMod.dll
  example.scrapscrap.demo.scrapscrap-mod.json
```

Use the JSON below and replace the example values.

```json
{
  "id": "example.scrapscrap.demo",
  "name": "Example Mod",
  "version": "1.0.0",
  "description": "A short description of what the mod does.",
  "requiresRestart": false
}
```

| Field | What to put in it |
| --- | --- |
| id | The exact GUID from your BepInPlugin attribute. It must also match the first part of the filename. |
| name | The name players see in the Mods panel. |
| version | Your release version as text, such as "1.0.0". |
| description | A few sentences describing what players can do. |
| requiresRestart | Use false to apply switches immediately or true to apply them on the next launch. Leave the boolean unquoted. |

Restart SCRAPSCRAP after adding or editing the manifest. If the mod is missing from the panel, check the filename, GUID, and JSON syntax. Mod Manager logs invalid manifests in BepInEx/LogOutput.log.

A valid manifest adds the listing. [Register a callback](api.md) to give players an On/Off switch.
