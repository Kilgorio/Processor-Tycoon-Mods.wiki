# 08 — Cross-Mod Interop & Best Practices

Follow these patterns to keep your mod fast, compatible with other mods in the pack, and resilient across game updates.

---

## 1. Cross-Mod Interop

### Integrating with `PTDieDesigner` (`DieDesignerApi`)
Add `PTDieDesigner` as a **soft dependency** so your mod still works when `PTDieDesigner` is not installed:

```csharp
[BepInDependency("com.processortycoon.moddingapi", BepInDependency.DependencyFlags.HardDependency)]
[BepInDependency("com.processortycoon.diedesigner", BepInDependency.DependencyFlags.SoftDependency)]
```

`PTDieDesigner.DieDesignerApi` provides:
- `GetCurrentStepOneSnapshot()` → returns `StepOneCpuSnapshot` (`Year`, `Package`, `PackageName`, `ArchName`, `CoreCount`, `DieCount`, `DieAreaMm2`, `L1CacheKb`, `L2CacheKb`, `L3CacheKb`, `FrequencyGhz`, `Memory`, `ImcBlockCount`).
- `RegisterIgpuProvider(IIgpuDieProvider)` / `UnregisterIgpuProvider(IIgpuDieProvider)` — lets a graphics mod render hard-macro blocks on the CPU die floorplan and supply validation warnings.
- `SyncHardMacroFromProvider()` / `NotifyExternalChanged()` — refreshes the floorplan and telemetry cache after external updates.

### Playing Nicely with `PTModMenu` (`F10`)
- Use `"Enabled"` or `"ModEnabled"` as your master `ConfigEntry<bool>` key.
- Hook `SettingChanged` to call `ModApi.SetOwnerEnabled(PluginGuid, EnabledConfig.Value)`.
- Close any open modal windows when your mod is disabled live.

### Playing Nicely with `PTOptimizer`
- Never override `Application.targetFrameRate` or `QualitySettings.vSyncCount` unconditionally.
- Avoid forcing `Canvas.pixelPerfect` or camera depth/shadow passes in 2D UI windows.
- If you add a heavy scrollable window, let `PTOptimizer` isolate it or attach a nested `Canvas` only where needed.

---

## 2. Performance Rules

1. **Zero per-frame scene scans:** Never call `FindObjectsOfType` / `FindObjectsByType` inside `Update()`, `LateUpdate()`, or `OnGUI()`. Hook lifecycle events (`OnOpen`, `TriggerTicks`, `SceneManager.sceneLoaded`) instead.
2. **Gate simulation ticks to once per day:** `DateController.TriggerTicks` can fire multiple times per frame at high speed. Track `dayKey = date.Year * 1000 + date.DayOfYear`.
3. **Keep `RegisterCpuStatModifier` allocation-free:** During AI simulation, it runs for multiple companies and candidates. Avoid `LINQ`, string formatting, or `new List<>()` inside that callback.
4. **Cache `FieldInfo` / `MethodInfo`:** Store Harmony `AccessTools.Field(...)` and `AccessTools.Method(...)` lookups in `static readonly` fields.
5. **Respect AI physics caching:** Don't rely on `RegisterCpuStatModifier` side-effects firing every single sample during `IsAiSimulation` — `PTModdingAPI` caches per `(Package, Cores, Dies)` during `SimulateCpus` and always evaluates fresh during `CreateCpu` and Player Creator.

---

## 3. Correctness & Stability Checklist

- **Unity null checks:** Interfaces like `IPackage` or `ICompany` can wrap destroyed `UnityEngine.Object` instances. Guard with:
  ```csharp
  if (pkg == null || (pkg is UnityEngine.Object uo && uo == null)) return;
  ```
- **No `NaN` / `Infinity` / negative costs:** Clamp multipliers (`Mathf.Clamp`), guard denominators (`Mathf.Max(0.01f, denom)`), and keep `FailureRate` in `[0.005f, 0.99f]`.
- **Save formatting:** Always use `SaveCodec` / `CultureInfo.InvariantCulture`. Never write raw `float.ToString()` into save files.
- **Role-aware AI parity:** Give AI companies fair access to your hardware modifiers, but never make pure Foundries pay for CPU-side research or Fabless firms pay for Fab Tech research.
- **Theme compatibility:** Build UI with `UiFactory` role colors so Dark, Mixed/Light, Liquid Glass, and Windows Aero all remain crisp and readable.
- **Direct-Die / Package gates:** Remember `pkg.IsPgaOrLga` excludes `DIP`, `PLCC`, and `BGA`. Don't apply PGA/LGA penalties to packages that have no alternative!
- **Strict compilation:** Compile with `/warn:4` (Roslyn) or `<WarningLevel>4</WarningLevel>` and aim for **0 errors, 0 warnings**.

---

## 4. Debugging Tips

1. Check **`BepInEx/LogOutput.log`** in the game root folder immediately after launching.
2. Verify your plugin loaded line appears (`[Info   : ...] Loaded ...`).
3. Wrap optional UI/reflection callbacks in `try { ... } catch (Exception ex) { Log.LogWarning(...); }` so a single edge case doesn't break the game's daily tick loop.
4. Keep backups of player saves before testing persistence changes; inspect sidecars in:
   - Windows: `%USERPROFILE%\AppData\LocalLow\<Developer>\Processor Tycoon\PTModAPI_Saves\`
   - Linux: `~/.config/unity3d/<Developer>/Processor Tycoon/PTModAPI_Saves/`
   - macOS: `~/Library/Application Support/<Developer>/Processor Tycoon/PTModAPI_Saves/`

---

Back to **[Home](Home)** · Previous: **[07 — Complete Example Mod](07-Complete-Example-Mod)**
