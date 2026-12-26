# 06 — Timed Projects & Save Persistence

`PTModdingAPI` gives you native side-window R&D projects and crash-safe per-save sidecar persistence — plus `DesignerKit` helpers so you don't rewrite boilerplate.

---

## 1. Native Timed Projects (`TimedProjectEngine`)

Run a real timed R&D project in Processor Tycoon's right-hand Side Window with daily bank-credit billing:

```csharp
var handle = ModApi.StartTimedProject(
    projectId: "vrmlab_design",
    title: "VRM Mk II",
    subtitle: "VRM R&D",
    days: 90,
    totalCost: 2_500_000f,
    onComplete: () =>
    {
        Catalog.Items.Add(pendingSpec);
        Catalog.InvalidateAutoCache();
        ModApi.MarkCreatorSlotsDirty();
        ModApi.RefreshCreatorCpu();
    },
    initialProgress: 0f);
```

Check or cancel an active project:
```csharp
ActiveModProjectHandle active = ModApi.GetActiveProject("vrmlab_design");
if (active != null && active.IsActive)
{
    float pct = active.Progress * 100f;
}
ModApi.CancelTimedProject("vrmlab_design");
```

---

## 2. Sidecar Save Persistence (`SidecarSaveManager`)

Register your mod once in `Awake()` — `PTModdingAPI` automatically saves, loads, and clears your data in sync with `SaveHandler.Save`, `SaveHandler.Load`, and `Player.InitializeAsNewGame`:

```csharp
ModApi.RegisterSaveParticipant(
    modId: "vrmlab",
    serialize: () => SerializeMyState(),
    deserialize: data => DeserializeMyState(data),
    clear: () => ClearMyState());
```

- **Storage path:** `Application.persistentDataPath/PTModAPI_Saves/<SanitizedSaveName>__<SanitizedModId>.txt` (UTF-8 text).
- **Load order:**
  1. `ClearAllSidecars()` runs during `DuringLoad` (and on New Game) to prevent cross-save leakage.
  2. Each participant's `deserialize(data)` runs once the game finishes deserializing its own objects (`""` if no sidecar exists for that save yet).
- **Formatting rule:** Always serialize numbers with `CultureInfo.InvariantCulture` (via `SaveCodec`) so comma-decimal locales (e.g. German/French Windows) never corrupt saves!

---

## 3. `DesignerKit` Helpers

`PTModdingAPI` ships five small, battle-tested helpers used across `PTCoolerDesigner`, `PTMotherboardDesigner`, `PTMicroarchDesigner`, `PTDieDesigner`, `PTFabTech`, `DynamicISA`, and `PTiGPUDesigner`:

### `SaveCodec`
```csharp
string safe = SaveCodec.CleanField(userName);     // strips |, \r, \n
string fStr = SaveCodec.FormatFloat(1.234f);      // round-trip InvariantCulture
float fVal  = SaveCodec.ParseFloat(parts[2], 1f); // safe fallback
int iVal    = SaveCodec.ParseInt(parts[3], 0);    // safe fallback
```

### `CpuBomTracker`
Automatically snapshots BOM extra costs from CPU Creation (`RegisterCpuStartedListener`) onto completed CPUs (`RegisterCpuCompletedListener`), injects them during `CpuMath.MaterialCost`, and serializes/deserializes `PEND|` and `CPU|` lines:

```csharp
var bom = new CpuBomTracker();
bom.RegisterHooks(
    isEnabled: () => EnabledConfig.Value,
    getActivePreviewBom: () => GetSelectedVrm()?.BomCost ?? 0,
    ownerGuid: PluginGuid,
    onlyPgaOrLga: true); // Pass false to apply BOM across DIP/PLCC/BGA/PGA/LGA

// Inside Serialize():
bom.WriteLines(sb);

// Inside Deserialize():
if (bom.TryReadLine(parts)) continue;
```

### `CpuRecordTracker<TRecord>`
Generic tracker for any per-CPU snapshot (used across `PTDieDesigner`, `PinLayoutEngine`, `PTCoolerDesigner`, `PTMotherboardDesigner`, `PTMicroarchDesigner`, and `PTFabTech`). It manages pending records keyed by `cpu.Name` while developing, promotes them to `cpu.SaveID` on completion (with optional AI fallback builder), and serializes/deserializes with any custom save tags you choose:

```csharp
var tracker = new CpuRecordTracker<MyCpuSnapshot>();

// On CPU started:
tracker.RecordPending(cpu.Name, BuildSnapshot(cpu));

// On CPU completed (fallbackBuilder is optional for AI CPUs):
tracker.Commit(cpu, c => BuildSnapshot(c));

// On Inspector / physics lookup:
if (tracker.TryGetCommitted(cpu.SaveID, out var snap)) { /* use snap */ }

// Inside Serialize():
tracker.WriteLines(sb, "MSNAP_P", "MSNAP_C",
    s => $"{SaveCodec.CleanField(s.Name)}|{SaveCodec.FormatFloat(s.Mult)}");

// Inside Deserialize():
if (tracker.TryReadLine(parts, "MSNAP_P", "MSNAP_C", minColumns: 4,
    (arr, idx) => new MyCpuSnapshot { Name = arr[idx], Mult = SaveCodec.ParseFloat(arr[idx + 1], 1f) }))
    continue;
```

### `DesignCatalog<TSpec>`
Manages `"NONE"`, `"AUTO"`, and player-created item IDs with automatic caching for `"AUTO"` builds:

```csharp
var catalog = new DesignCatalog<VrmSpec>(s => s.Id);
string mode = "AUTO";

// Cycle < or >: NONE -> AUTO -> Item0 -> Item1 -> ...
mode = catalog.CycleMode(mode, dir);

// Resolve active spec (cached until unlocked tech count changes or InvalidateAutoCache() is called)
VrmSpec active = catalog.Resolve(ref mode, "vrmlab", st => BuildAutoSpec(st));
```

### `PersistentDesignProject<TSpec>`
Wraps `ModApi.StartTimedProject` with save/load resumption so in-progress R&D projects survive saving & reloading:

```csharp
var project = new PersistentDesignProject<VrmSpec>("vrmlab_design");

project.Start(spec, spec.Name, "VRM R&D", days, cost, initialProgress: 0f, () =>
{
    catalog.Items.Add(spec);
    activeMode = spec.Id;
    catalog.InvalidateAutoCache();
    ModApi.MarkCreatorSlotsDirty();
});

// Inside Serialize():
project.WritePendingLine(sb, s => FormatSpec(s));

// Inside Deserialize():
if (project.TryReadPendingLine(parts, minColumns: 8, ParseSpec, defaultDays: 90, defaultCost: 2_500_000f,
    (spec, days, cost, prog) => StartProject(spec, days, cost, prog)))
    continue;
```

---

Next: **[07 — Complete Example Mod](07-Complete-Example-Mod)**
