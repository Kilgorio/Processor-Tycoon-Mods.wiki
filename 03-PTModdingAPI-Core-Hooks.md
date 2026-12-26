# 03 — `PTModdingAPI` Core Hooks

`PTModdingAPI.ModApi` is the central entry point for integrating cleanly with Processor Tycoon's physics, CPU/Socket creation, manufacturing, contracts, market ratings, and Inspector.

---

## 1. Owner Scoping & Live Enable/Disable

Almost every `ModApi.Register*` method accepts an optional trailing `string ownerGuid = null`.

**Always pass your `PluginGuid`!** When `PTModMenu` (or your own config listener) calls:

```csharp
ModApi.SetOwnerEnabled(PluginGuid, false);
```

`PTModdingAPI` automatically:
1. Marks your `ownerGuid` disabled (`ModApi.IsOwnerEnabled(ownerGuid)` returns `false`).
2. Skips **every** physics modifier, cost adder, listener, fab modifier, market rating modifier, Inspector provider, slot, menu button, and tech tab owned by that GUID.
3. Marks Creator slots dirty, refreshes Research tabs, and refreshes open `CreatorCpu` / `CreatorSocket` windows.

---

## 2. CPU & Package Physics Hooks

### `ModApi.RegisterCpuStatModifier(Action<CpuPhysicsContext, CpuPhysicsMods> fn, string ownerGuid = null)`
Called during `CpuMath.Ipc`, `CpuMath.Consumption`, `CpuMath.Temperature` (prefix & postfix), `CpuMath.FailureRate`, and `CpuMath.MaterialCost` for **Player Creator**, **AI Simulation**, and **AI Creation**.

#### `CpuPhysicsContext` Fields

| Field | Type | Description |
| ----- | ---- | ----------- |
| `Company` | `ICompany` | Active company (`Player.Instance.Company` or AI company). |
| `Package` | `IPackage` | Selected CPU package (`IsPgaOrLga`, `IsDipOrPlcc`, `IsBga`, `IsServer`). |
| `ProcessNode` | `ProcessNode` | Selected lithography node (may be `null` in some calls). |
| `Memory` | `Memory` | Selected memory type (may be `null` in non-IPC calls). |
| `ExistingCpu` | `Cpu` | Existing CPU when updating unit cost; `null` in Creator/AI sim. |
| `CoreCount` | `int` | Core count (`>= 1`). |
| `DieCount` | `int` | Die count (`>= 1`). |
| `Frequency` | `float` | Clock frequency in MHz (as passed to `CpuMath`). |
| `BaseConsumption` | `float` | Raw wattage before mod scaling (`0` outside `Consumption`). |
| `BaseTemperature` | `float` | Raw °C before mod scaling (`0` outside `Temperature` postfix). |
| `DieAreaMm2` | `float` | Die area in mm². |
| `L1CacheKb` / `L2CacheKb` / `L3CacheKb` | `int` | Cache sizes in KB. |
| `Year` | `int` | Current in-game year (defaults to `1971`). |
| `CompanyCash` | `float` | `Company.MoneyAmount`. |
| `IsAiSimulation` | `bool` | `true` inside `AIBehaviourCreation.SimulateCpus`. |
| `IsAiCreation` | `bool` | `true` inside `AIBehaviourCreation.CreateCpu`. |
| `IsMobileMarket` | `bool` | `true` for BGA / mobile AI target segments. |
| `IsServerMarket` | `bool` | `true` for server packages / server AI target segments. |

#### `CpuPhysicsMods` Fields

| Field | Default | How It Applies |
| ----- | ------- | -------------- |
| `IpcMultiplier` | `1f` | Multiplies `CpuMath.Ipc` result (`*=`). |
| `PowerMultiplier` | `1f` | Multiplies `CpuMath.Consumption` result (`*=`). |
| `FailureMultiplier` | `1f` | Multiplies `CpuMath.FailureRate` result (`*=`, clamped `0.005–0.99`). |
| `TemperatureMultiplier` | `1f` | Scales temperature delta above 35°C: `35 + (T - 35) * mult`. |
| `ThermalEffBonus` | `0f` | Added to package thermal efficiency (capped at `min(2.22, orig + 0.32)`). |
| `SafeTempBonus` | `0f` | Safe temperature bonus delta (combine with `RegisterPackageSafeTemperatureModifier` for Player UI). |
| `ExtraPowerWatts` | `0f` | Added after `PowerMultiplier` (`max(0.05, cons * mult + extra)`). |
| `BomExtraCost` | `0f` | Added to `CpuMath.MaterialCost` during AI simulation/creation. |

> **Performance Note (AI Simulation Cache):** Inside `AIBehaviourCreation.SimulateCpus` (`IsAiSimulation && !IsAiCreation && ExistingCpu == null`), `PTModdingAPI` caches the resulting `CpuPhysicsMods` snapshot per `(Package, CoreCount, DieCount)` to eliminate redundant cross-mod callbacks across `Ipc`/`Consumption`/`Temperature`/`FailureRate`/`MaterialCost`. Final `CreateCpu` and Player Creator calls are **always evaluated fresh**.

### Package-Level Modifiers (Player Creator Only)
These run on `Package` and `CustomSocket` getters when `InPlayerCreatorContext` is true:

```csharp
ModApi.RegisterPackageThermalEfficiencyModifier((pkg, curEff) => curEff + 0.06f, PluginGuid);
ModApi.RegisterPackageSafeTemperatureModifier((pkg, curSafeC) => curSafeC + 1.5f, PluginGuid);
ModApi.RegisterPackageConsumptionModifier((pkg, curMult) => curMult * 0.96f, PluginGuid);
```

*(Note: `ThermalEffMods` output is collectively capped at `Mathf.Min(2.22f, orig + 0.32f)` so cooling mods cannot clamp CPUs permanently to 35°C.)*

### Material / BOM Cost Adders
```csharp
// Package-only BOM addition
ModApi.RegisterMaterialCostAdder((pkg, curCost) => pkg.IsPgaOrLga ? 4f : 0f, PluginGuid);

// CPU-aware BOM addition (recommended for per-CPU snapshots; see DesignerKit.CpuBomTracker)
ModApi.RegisterCpuMaterialCostAdder((cpu, pkg, curCost) =>
{
    if (cpu != null) return SavedBomById.TryGetValue(cpu.SaveID, out int b) ? b : 0f;
    return GetActivePreviewBom();
}, PluginGuid);
```

---

## 3. Lifecycle, Fab, Contract & Market Hooks

| Method | Signature | When It Fires |
| ------ | --------- | ------------- |
| `RegisterDailyTickListener` | `Action<DateTime>` | Fires once per unique in-game day (deduplicated from `DateController.TriggerTicks`, guarded during save load, skips disabled `ownerGuid`). Eliminates duplicate `TriggerTicks` Harmony patches across mods. |
| `RegisterProjectCostModifier` | `Func<CpuPhysicsContext, float, float>` | Adjusts `CpuMath.ProjectCost` return value (e.g., process node refinement dev-cost discounts). |
| `RegisterCpuStartedListener` | `Action<Cpu>` | Player or AI starts developing a new CPU (`DataConverter.CpuToSaveProject` postfix). Snapshot pending preview specs keyed by `cpu.Name` here! |
| `RegisterCpuCompletedListener` | `Action<Cpu>` | CPU completes and receives a valid `cpu.SaveID > 0` (deduplicated per `SaveID`). Promote pending snapshot to `CommittedBySaveId[cpu.SaveID]`. |
| `RegisterSocketCreatedListener` | `Action<CustomHardware>` | Player finishes creating a custom socket in `CreatorSocket`. |
| `RegisterCreatorPackageChangedListener` | `Action<IPackage>` | Player changes selected package in CPU Creation. |
| `RegisterFabModifier` | `Action<ICompany, int, FabMods>` | Adjusts fab `ThroughputMultiplier`, `YieldBonus`, and `MultiDieFailureReduction` (`0..1`). Second arg is `dieCount`. |
| `RegisterContractPowerModifier` | `Func<Contract, Cpu, float, float>` | Returns multiplier applied temporarily to `Contract.MaxPowerConsumption` during `Contract.FailsAtAnyRequirement` (restored in Finalizer). |
| `RegisterMarketRatingModifier` | `MarketRatingModifier` | `(Cpu cpu, MarketType mt, Segment seg, ref float rating)` — adjusts `cpu.Ratings.Overall` in `Market.CalculateRatings`. Guard against `NaN`/`Infinity`/`< 0`! |

### Inspector `Mod Stats` Provider
```csharp
ModApi.RegisterInspectorStatsProvider((cpu, entries) =>
{
    if (cpu == null || !HasSnapshot(cpu)) return;
    entries.Add(new ModInspectorEntry
    {
        ModName = "My Mod",
        Summary = "Custom Component Mk II",
        Details = "IPC +4%   |   Power -3%   |   BOM: +$12"
    });
}, PluginGuid);
```

Whenever the player clicks **Mod Stats** in the Inspector, `InspectorModStatsUI` collects entries from all enabled providers and renders them with a closest-peer CPU comparison header.

---

## 4. UI, `CreatorWindow` Bridge & Refresh Helpers

```csharp
IPackage pkg = ModApi.CurrentCreatorPackage;
ModApi.MarkCreatorSlotsDirty();   // Rebuild bottom-bar slots on next update
ModApi.RefreshCreatorCpu();       // Re-run CreatorCpu calculations/UI
ModApi.RefreshCreatorSocket();    // Re-run CreatorSocket calculations/UI
ModApi.OpenResearchTab("my_tab"); // Open Research window straight to your tab
ModApi.RefreshResearchTabs();     // Rebuild top Research tab bar

// Unified CreatorWindow lookup & visibility events (eliminates duplicate CreatorWindow patches)
CreatorWindow cpuWin = ModApi.GetCreatorWindow(CreatorWindow.Type.Cpu);
Transform cpuCard    = ModApi.GetCreatorWindowCard(CreatorWindow.Type.Cpu);
bool isVisible       = ModApi.IsCreatorWindowVisible(CreatorWindow.Type.Cpu);

ModApi.RegisterCreatorWindowVisibilityListener(CreatorWindow.Type.Cpu, (vis, card, win) =>
{
    MyOverlay.SyncVisibility(vis, card, win);
}, PluginGuid);
```

`PTModdingAPI` automatically monitors both `CreatorWindow` open/close/show/hide events and `CanvasGroup.alpha` fade transitions, firing your listener only when visibility actually changes.

---

Next: **[04 — Custom Tech Trees](04-Custom-Tech-Trees)**
