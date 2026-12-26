# 04 — Custom Tech Trees (`ModTechRegistry`)

`PTModdingAPI.ModTechRegistry` lets any mod register a full, vanilla-styled research tab right next to **CPU Tech** inside the in-game **Research** window — complete with:
- 2D drag-to-pan and mouse-wheel zoom (`0.55x–1.50x`)
- Diagonal prerequisite connector lines and padlock overlays
- Off-screen card culling for smooth iGPU performance
- Linear **1%–100%** funding slider (expanding to **500%** with **Innovation Effort**)
- Automatic era seeding on New Game (`n.Year <= curYear`)
- Automatic per-save sidecar persistence (`tech_<TabId>`)
- Financially-aware AI auto-research

---

## 1. Registering a Tech Tab

Call `ModTechRegistry.RegisterTechTab(tab)` during your plugin's `Awake()`:

```csharp
using PTModdingAPI;
using UnityEngine;

var tab = new ModTechTabDef
{
    OwnerGuid = PluginGuid,
    TabId = "vrmlab",
    TabTitle = "VRM Lab",
    Subtitle = "Custom Voltage Regulators & Power Delivery",
    ActionButtonLabel = "VRM Studio",
    OnActionButtonClick = () => VrmStudioWindow.Open(),
    IsModEnabled = () => EnabledConfig.Value,
    GetResearchSpeedMultiplier = () => 1.0f,
    MinUnlockYear = 0, // Set e.g. 2009 to era-lock the entire tab with a banner
    OnNodeResearched = (company, node, isPlayer) =>
    {
        if (isPlayer) MyPlugin.Catalog.InvalidateAutoCache();
    }
};

tab.Branches.Add(new ModTechBranchDef { Id = 0, Name = "Topology", AccentColor = UiFactory.AccentBlue });
tab.Branches.Add(new ModTechBranchDef { Id = 1, Name = "Efficiency", AccentColor = new Color(0.28f, 0.56f, 0.36f, 1f) });

tab.Nodes.Add(new ModTechNodeDef
{
    Id = "vrm_linear",
    ShortName = "Linear",
    Name = "Linear Voltage Regulator",
    Branch = 0,
    Tier = 0,
    Year = 1971,
    BaseDays = 70f,
    MonthlyCost = 400_000f,
    Prereqs = new string[0],
    Description = "Simple series-pass voltage regulation for early CPUs.",
    EffectsSummary = "• Unlocks Linear VRM\n• Baseline power stability"
});

tab.Nodes.Add(new ModTechNodeDef
{
    Id = "vrm_buck",
    ShortName = "Buck PWM",
    Name = "Multi-Phase Buck PWM",
    Branch = 0,
    Tier = 1,
    Year = 1988,
    BaseDays = 115f,
    MonthlyCost = 4_500_000f,
    Prereqs = new[] { "vrm_linear" },
    Description = "High-efficiency switching buck regulator with multi-phase interleaving.",
    EffectsSummary = "• Unlocks Multi-Phase Buck\n• -4% Power · -6% Failure Risk"
});

ModTechRegistry.RegisterTechTab(tab);
```

### `ModTechTabDef` Reference

| Property | Required | Description |
| -------- | -------- | ----------- |
| `OwnerGuid` | Yes | Links tab visibility and daily ticks to `ModApi.SetOwnerEnabled`. |
| `TabId` | Yes | Unique ID used for save sidecar (`tech_<TabId>`) and `OpenResearchTab(tabId)`. |
| `TabTitle` | Yes | Label shown on the top Research tab bar. |
| `Subtitle` | No | Displayed in the tab header. |
| `ActionButtonLabel` | No | Optional shortcut button on the tab (e.g. `"Open Studio"`). |
| `OnActionButtonClick` | No | Callback when the shortcut button is clicked. |
| `Branches` | Yes | List of `ModTechBranchDef` (`Id`, `Name`, `AccentColor`). |
| `Nodes` | Yes | List of `ModTechNodeDef`. |
| `GetResearchSpeedMultiplier` | No | Optional multiplier clamped to `0.2–5.0`. |
| `IsModEnabled` | No | Optional live check returning whether the tab should tick and appear. |
| `MinUnlockYear` | No | Locks all nodes with a clear banner until January of that year (e.g. `2009` in `PTiGPUDesigner`). |
| `SeedAgeOffsetYears` | No | Optional age offset when seeding historical unlocks on New Game (default `0`). |
| `IsAiResearchAllowed` | No | Optional predicate `(ICompany company, ModTechNodeDef node, int curYear) => bool` to restrict AI eligibility per node. |
| `ScoreAiNode` | No | Optional scoring callback `(ICompany company, ModTechNodeDef node, ModCompanyTechState state, int curYear) => float` for custom AI node prioritization. |
| `OnNodeResearched` | No | `(ICompany company, ModTechNodeDef node, bool isPlayer)` fired upon completion. |

---

## 2. Querying Tech State

```csharp
ICompany comp = ctx.Company;

// Simple check (safe even when comp == null)
bool hasBuck = ModTechRegistry.IsUnlocked("vrmlab", comp, "vrm_buck");

// Full state for player or any AI company
bool exists = ModTechRegistry.HasCompanyState("vrmlab", comp);
ModCompanyTechState st = ModTechRegistry.GetState("vrmlab", comp);
ModCompanyTechState playerSt = ModTechRegistry.GetPlayerState("vrmlab");

if (playerSt != null)
{
    bool unlocked = playerSt.IsUnlocked("vrm_buck");
    float progress = playerSt.GetProgress("vrm_buck"); // 0f..1f
    string activeId = playerSt.ActiveNodeId;
    float fundingPct = playerSt.FundingPct;          // 1f..500f
    bool innovation = playerSt.InnovationEffort;
}

// Check prerequisites, ETA, and cost
bool canStart = ModTechRegistry.ArePrereqsMet(tab, st, node);
int daysLeft = ModTechRegistry.EstimateDaysLeft(tab, node, st, comp, curYear);
float monthly = ModTechRegistry.EstimateMonthlyCost(node, st);
bool lockedByEra = ModTechRegistry.IsTabEraLocked(tab, curYear);
```

### How Ahead-of-Time Research Speed Works
`ModTechRegistry.EffectiveSpeed` calculates speed matching vanilla conventions:
- Years early: `earlyPenalty = 1.85 ^ max(0, node.Year - year)`
- Years late (catch-up): `catchupBonus = 1 + min(1.5, (year - node.Year) * 0.15)`
- Base era speed floors at `0.005f` *before* applying the funding ratio (`ResearchSpeed(funding) / ResearchSpeed(1.0)`), so enabling **Innovation Effort (up to 500%)** visibly accelerates even ahead-of-time techs.

---

## 3. Built-In Unified AI Auto-Research Rules

All 6 built-in modded tech trees (`ISA Tree`, `Cooling`, `Fab Tech`, `iGPU`, `Microarch`, `Platform`) share one unified controller inside `ModTechRegistry` with funding-first decision making:
1. **Role filtering:**
   - **Fabless AIs** skip `fabtech` (0 factory lines).
   - **Pure Foundries** (`ai.IsFoundry && !ai.IsCpuCompany`) only research `fabtech` and skip CPU-side trees.
2. **Cash runway guard:** Pauses AI spending (preserving earned `Progress`) if `MoneyAmount < $2.5M`, if losing money with `MoneyAmount < $15M`, or if `MoneyAmount < 8 * monthlyCost`.
3. **Concurrent tab limit:** `0` tabs when broke/distressed, `1` under `$15M`, `2` under `$80M`, all tabs above `$80M`.
4. **Funding-first selection (up to `500%` with `InnovationEffort`) & 2-year (`730`-day) ETA gate:** AI companies choose their sustainable funding level first (enabling `InnovationEffort` up to `500%` when cash runway supports it), then evaluate candidate nodes finishing within `730` days at that chosen funding level (optionally ranked by `ScoreAiNode`).

---

## 4. Custom External Research Tabs

If you want to render your own custom Unity UI inside a Research tab (like `DynamicISA`'s `IsaResearchTabUI`), register an `ExternalResearchTabDef`:

```csharp
ModApi.RegisterExternalResearchTab(new ExternalResearchTabDef
{
    OwnerGuid = PluginGuid,
    TabId = "my_custom_tab",
    Title = "My Custom Tree",
    IsVisible = () => EnabledConfig.Value,
    OnAttach = researchWindow => BuildMyCustomPanel(researchWindow),
    OnSelect = () => ShowMyPanel(true),
    OnHide = () => ShowMyPanel(false),
    OnRefresh = () => RefreshMyPanel(),
    OnResetSession = () => ResetMyPanel()
});
```

---

Next: **[05 — UI, Menus, Slots & Themes](05-UI-Menus-Slots-and-Themes)**
