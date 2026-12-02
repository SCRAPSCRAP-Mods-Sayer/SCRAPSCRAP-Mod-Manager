# Add an On/Off switch

Use Mod Manager 0.3.0 or later.

1. [Create the manifest](manifest.md) beside your DLL.
2. Reference ScrapScrap.ModManager.dll in your C# project. Players install Mod Manager as a separate plugin.
3. Add the dependency and register your callback in Load().

```csharp
using BepInEx;
using BepInEx.Unity.IL2CPP;
using ScrapScrap.ModManager;

[BepInPlugin(Id, "Example Mod", "1.0.0")]
[BepInDependency("scrapscrap.modmanager", "0.3.0")]
public sealed class ExampleMod : BasePlugin
{
    private const string Id = "example.scrapscrap.demo";

    public override void Load()
    {
        if (!ModManagerApi.TryRegisterToggle(Id, SetEnabled))
            SetEnabled(true);
    }

    private void SetEnabled(bool enabled)
    {
        if (enabled)
        {
            // Start your mod here.
        }
        else
        {
            // Stop features and release anything the mod is using.
        }
    }
}
```

## When the callback runs

- During Load(), the callback receives the saved setting. Mods default to On. Handle Off even if your features have never started.
- With requiresRestart set to false, the manager also calls it immediately when the player changes the switch.
- With requiresRestart set to true, the manager saves the choice and waits for the next game launch to call the callback.
- TryRegisterToggle returns false if the manager cannot find a valid manifest. The fallback in the example starts the mod in that case.

Register once per plugin GUID. Put feature startup inside SetEnabled so that a saved Off setting can take effect at launch. The manager writes preferences to BepInEx/config/scrapscrap.modmanager.cfg.
