# 02 — Your First BepInEx Mod

Every Processor Tycoon mod is a standard BepInEx 5 `BaseUnityPlugin` class compiled into `BepInEx/plugins/<ModName>/<ModName>.dll`.

---

## 1. Plugin Skeleton

```csharp
using BepInEx;
using BepInEx.Configuration;
using BepInEx.Logging;
using HarmonyLib;
using PTModdingAPI;

namespace MyFirstMod
{
    [BepInPlugin(PluginGuid, PluginName, PluginVersion)]
    [BepInDependency("com.processortycoon.moddingapi", BepInDependency.DependencyFlags.HardDependency)]
    public sealed class MyFirstModPlugin : BaseUnityPlugin
    {
        public const string PluginGuid = "com.yourname.myfirstmod";
        public const string PluginName = "My First PT Mod";
        public const string PluginVersion = "1.0.0";

        internal static ManualLogSource Log;
        internal static ConfigEntry<bool> EnabledConfig;
        internal static ConfigEntry<float> BonusScale;

        private Harmony _harmony;

        private void Awake()
        {
            Log = Logger;

            // PTModMenu automatically detects bool entries named "Enabled" or "ModEnabled"
            EnabledConfig = Config.Bind("General", "Enabled", true,
                "Enable or disable this mod live.");
            BonusScale = Config.Bind("Balance", "BonusScale", 1.0f,
                new ConfigDescription("Scales this mod's effect.",
                    new AcceptableValueRange<float>(0.25f, 2.5f)));

            // Sync live toggles with PTModdingAPI so all owner-scoped hooks turn on/off cleanly
            EnabledConfig.SettingChanged += (_, _) =>
            {
                ModApi.SetOwnerEnabled(PluginGuid, EnabledConfig.Value);
            };
            ModApi.SetOwnerEnabled(PluginGuid, EnabledConfig.Value);

            _harmony = new Harmony(PluginGuid);
            _harmony.PatchAll(typeof(MyFirstModPlugin));

            Log.LogInfo($"{PluginName} v{PluginVersion} loaded.");
        }

        private void OnDestroy()
        {
            _harmony?.UnpatchSelf();
        }
    }
}
```

### Important Attributes
- **`[BepInPlugin(guid, name, version)]`** — `guid` must be globally unique (reverse-DNS style like `"com.yourname.modname"`).
- **`[BepInDependency("com.processortycoon.moddingapi")]`** — guarantees `PTModdingAPI` initializes *before* your `Awake()`. Pass `DependencyFlags.SoftDependency` if integration is optional (for example when integrating with `PTDieDesigner`).

---

## 2. Config Binding & `PTModMenu` (`F10`) Integration

`PTModMenu` reads every loaded plugin's `Config` file automatically:
- Any `ConfigEntry<bool>` whose key is **`"Enabled"`** or **`"ModEnabled"`** becomes the mod's master toggle.
- Numeric entries with `AcceptableValueRange<float>` / `AcceptableValueRange<int>` automatically render as sliders in the `F10` Mod Menu.
- Enum, `bool`, `string`, and unconstrained numeric entries also render automatically.
- Always subscribe to `EnabledConfig.SettingChanged` and call `ModApi.SetOwnerEnabled(PluginGuid, EnabledConfig.Value)` so your registered `PTModdingAPI` hooks, research tabs, slots, and Inspector entries toggle live without restarting!

*(Tip: When you do not need custom Harmony patches — only `PTModdingAPI` hooks — you can skip `Harmony` altogether!)*

---

## 3. Harmony 2 Patching Patterns

Harmony lets you intercept vanilla methods cleanly. Always prefer **explicit `AccessTools.Method` / `AccessTools.Field`** calls over fragile reflection inside hot loops.

### Postfix (Read/Modify Return Value)
```csharp
using HarmonyLib;
using ProcessorTycoon.Hardware;
using ProcessorTycoon.TimeSystem;

[HarmonyPatch(typeof(DateController), "TriggerTicks")]
[HarmonyPostfix]
private static void OnTickPostfix()
{
    if (DateController.Instance == null) return;
    // Runs after game simulation ticks. Gate expensive logic to once per in-game day!
}
```

### Prefix (Inspect Before Execution / Skip Original)
```csharp
[HarmonyPatch(typeof(Cpu), nameof(Cpu.Royalties))]
[HarmonyPrefix]
private static bool Cpu_Royalties_Prefix(Cpu __instance, float price, ref float __result)
{
    // Return true to run original method; return false to skip it and return __result.
    return true;
}
```

### Finalizer (Guaranteed Cleanup, Even on Exception)
```csharp
private static int _depth;

private static void Enter_Prefix() => _depth++;
private static void Exit_Finalizer() { if (_depth > 0) _depth--; }
```

### Reading Private Fields & Caching `FieldInfo`
Never call `AccessTools.Field(...)` inside a method that runs every tick. Cache it once as a `static readonly`:

```csharp
private static readonly FieldInfo AiCompanyF =
    AccessTools.Field(typeof(AIBehaviourCreation), "company");

// Later:
var comp = AiCompanyF?.GetValue(instance) as AICompany;
```

### Guarding Patch Registration
When targeting methods that may change across game updates, guard with null checks instead of crashing in `Awake()`:

```csharp
var target = AccessTools.Method(typeof(AIBehaviourCreation), "SimulateCpus");
if (target != null)
{
    _harmony.Patch(target,
        prefix: new HarmonyMethod(typeof(MyPatches), nameof(Sim_Prefix)),
        postfix: new HarmonyMethod(typeof(MyPatches), nameof(Sim_Postfix)));
}
```

---

## 4. When to Use `PTModdingAPI` Instead of Raw Harmony

| Task | Recommended Approach |
| ---- | -------------------- |
| Modify CPU IPC, Power, Failure, Temp, Thermal Eff, Safe Temp, BOM | `ModApi.RegisterCpuStatModifier` (handles Player Creator, AI Sim caching, and AI Creation automatically) |
| Add a tech tree tab under **Research** | `ModTechRegistry.RegisterTechTab` (gives pan/zoom, funding 1–500%, AI auto-research, and sidecar persistence) |
| Add a button in **Create New Hardware** | `ModApi.RegisterHardwareMenuAction` |
| Add a bottom-bar selector in **CPU Creation** / **Socket Creation** | `ModApi.RegisterCreatorCpuSlot` / `ModApi.RegisterCreatorSocketSlot` |
| Run a timed R&D project in the side window | `ModApi.StartTimedProject` / `PersistentDesignProject<T>` |
| Save/load custom per-save data | `ModApi.RegisterSaveParticipant` / `SidecarSaveManager` |
| Show per-CPU stats in **Inspector → Mod Stats** | `ModApi.RegisterInspectorStatsProvider` |
| Change AI bidding/research/pricing or video/AA settings | Raw Harmony 2 patches (see `PTOptimizer` & `PTRandomizer` in `ModsSrc/`) |

---

Next: **[03 — PTModdingAPI Core Hooks](03-PTModdingAPI-Core-Hooks)**
