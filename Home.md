# Processor Tycoon Modding & `PTModdingAPI` Guide

Welcome to the official developer guide for modding **Processor Tycoon** with **BepInEx 5**, **Harmony 2**, and **`PTModdingAPI` v1.2.0** (matching Mod Pack **v0.1.22**).

This guide covers everything from setting up a clean `.NET Framework 4.7.2` build environment and inspecting `Assembly-CSharp.dll` to building full-featured mods with custom tech trees, timed R&D projects, CPU/socket creation slots, physics modifiers, themed UI windows, AI parity, Inspector stats, and per-save persistence.

---

## Architecture at a Glance

```mermaid
flowchart TD
    Game["Processor Tycoon (Unity Mono / Assembly-CSharp.dll)"]
    BepInEx["BepInEx 5.4.x + Harmony 2"]
    API["PTModdingAPI v1.2.0\n(Zero-Content Framework)"]
    Menu["PTModMenu (F10)\nLive Toggles & Config"]
    Mods["Your Mod / Content Mods\n(DynamicISA, PTDieDesigner, PTCoolerDesigner, ...)"]
    Saves["Sidecar Saves\nPTModAPI_Saves/<Save>__<ModId>.txt"]

    Game --> BepInEx
    BepInEx --> API
    BepInEx --> Menu
    API --> Mods
    Menu -. "SetOwnerEnabled()" .-> API
    API --> Saves
```

- **`BepInEx 5.4.x`** loads plugin DLLs from `BepInEx/plugins/` at game startup.
- **`Harmony 2`** lets you safely hook (`Prefix`, `Postfix`, `Finalizer`) methods in `Assembly-CSharp.dll` without modifying game binaries.
- **`PTModdingAPI`** is a zero-content shared framework (`com.processortycoon.moddingapi`) providing owner-scoped hooks, unified 6-tree Research tabs & funding-first AI research controller, daily tick bus, `CreatorWindow` visibility/card bridge, Hardware menu buttons, `UiFactory` theming (Dark, Mixed/Light, Liquid Glass, Windows Aero) with native dropdown cloning, `StudioWindowShell`, `DesignerKit` (`CpuRecordTracker<TRecord>`, `CpuBomTracker`, `SaveCodec`, `DesignCatalog`, `PersistentDesignProject`), native timed projects, Inspector `Mod Stats`, and sidecar save persistence.
- **`PTModMenu`** discovers any `ConfigEntry<bool>` named `"Enabled"` or `"ModEnabled"` and syncs live toggling straight into `ModApi.SetOwnerEnabled(guid, enabled)`.

---

## Guide Index

| # | Page | What You'll Learn |
| - | ---- | ----------------- |
| 1 | [01 — Environment Setup](01-Environment-Setup) | Installing BepInEx 5 (Windows/Linux/macOS), decompiling `Assembly-CSharp.dll`, `.csproj` setup, compiling with `dotnet` or Roslyn `csc.exe`. |
| 2 | [02 — Your First BepInEx Mod](02-Your-First-BepInEx-Mod) | `[BepInPlugin]`, `[BepInDependency]`, `Config.Bind` for `PTModMenu`, and Harmony 2 patching patterns against real game classes. |
| 3 | [03 — PTModdingAPI Core Hooks](03-PTModdingAPI-Core-Hooks) | Complete `ModApi` reference: CPU/package physics, project cost modifier, daily tick bus, `CreatorWindow` bridge, AI simulation caching, fab/contract/market hooks, Inspector `Mod Stats`, and owner scoping. |
| 4 | [04 — Custom Tech Trees](04-Custom-Tech-Trees) | Adding tabs/nodes with `ModTechRegistry`, unified 6-tree research controller, custom AI scoring/seed hooks, funding-first AI research (`500%` / `730`-day ETA gate), and external tabs. |
| 5 | [05 — UI, Menus, Slots & Themes](05-UI-Menus-Slots-and-Themes) | Hardware menu actions, CPU/Socket bottom-bar slots, full `UiFactory` widget reference (including `CloneNativeDropdown` & `SetDropdownOptions`), `StudioWindowShell`, and live 4-theme sync. |
| 6 | [06 — Timed Projects & Save Persistence](06-Timed-Projects-and-Save-Persistence) | Native side-window R&D projects, `SidecarSaveManager`, and `DesignerKit` (`SaveCodec`, `CpuBomTracker`, `CpuRecordTracker<TRecord>`, `DesignCatalog`, `PersistentDesignProject`). |
| 7 | [07 — Complete Example Mod](07-Complete-Example-Mod) | Full, compile-verified **`PTVrmLab`** mod implementing tech tree, Studio UI, timed R&D, CPU slot, physics, AI parity, Inspector stats, and persistence. |
| 8 | [08 — Cross-Mod Interop & Best Practices](08-Cross-Mod-Interop-and-Best-Practices) | `PTDieDesigner` (`DieDesignerApi`), `PTModMenu`, `PTOptimizer`, performance rules, Unity object null checks, AI safety, and debugging. |

---

## Quick Links

- **Mod Pack Repository:** [github.com/Kilgorio/Processor-Tycoon-Mods](https://github.com/Kilgorio/Processor-Tycoon-Mods)
- **Latest Release (`v0.1.21`):** [github.com/Kilgorio/Processor-Tycoon-Mods/releases/tag/v0.1.21](https://github.com/Kilgorio/Processor-Tycoon-Mods/releases/tag/v0.1.21)
- **Reference Mods in `ModsSrc/`:** `PTModdingAPI`, `PTMicroarchDesigner`, `PTCoolerDesigner`, `PTMotherboardDesigner`, `PTFabTech`, `PTDieDesigner`, `PTiGPUDesigner`, `DynamicISA`, `PTSmallChipletSocket`, `PTRandomizer`, `PTOptimizer`, `PTModMenu`.
