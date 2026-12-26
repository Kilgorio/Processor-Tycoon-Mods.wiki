# 05 — UI, Menus, Slots & Themes

`PTModdingAPI` provides clean UI entry points so your mod blends naturally into Processor Tycoon across all four supported themes: **Dark**, **Mixed/Light**, **Liquid Glass**, and **Windows Aero**.

---

## 1. Hardware Menu Actions (`Create New Hardware`)

Add a button inside the desktop **Create New Hardware** menu:

```csharp
ModApi.RegisterHardwareMenuAction(new HardwareMenuButtonDef
{
    OwnerGuid = PluginGuid,
    Id = "vrmlab_new",
    Label = "New VRM",
    IsVisible = () => EnabledConfig.Value,
    OnClick = () => VrmStudioWindow.Open()
});
```

---

## 2. CPU Creation & Socket Creation Bottom-Bar Slots

Add compact `< [ Current Selection ] > [ Edit ]` selectors along the bottom bar of **CPU Creation** or **Socket Creation**:

```csharp
ModApi.RegisterCreatorCpuSlot(new CreatorCpuSlotDef
{
    OwnerGuid = PluginGuid,
    SlotId = "vrmlab_slot",
    Label = "VRM",
    IsVisible = () => EnabledConfig.Value,
    IsInteractable = () => true,
    GetDisplayText = () => CurrentVrmLabel(),
    GetBadgeColor = () => UiFactory.AccentBlue,
    OnPrev = () => CycleVrm(-1),
    OnNext = () => CycleVrm(1),
    OnOpenStudio = () => VrmStudioWindow.Open()
});
```

For Socket Creation, call `ModApi.RegisterCreatorSocketSlot(...)` with the same `CreatorCpuSlotDef`.

> **Tip:** Whenever your selection changes (from your Studio window, `<`/`>` buttons, or a tech unlock), call `ModApi.MarkCreatorSlotsDirty()` and `ModApi.RefreshCreatorCpu()` so both the slot label and CPU stats update immediately.

---

## 3. Standalone Modal Windows (`UiFactory.CreateModalWindowRoot`)

Always host custom studio/designer windows on their own `ScreenSpaceOverlay` Canvas so they never get trapped *behind* CPU Creation or softlock vanilla menus:

```csharp
var (overlay, window) = UiFactory.CreateModalWindowRoot(
    canvasName: "MyMod_Overlay",
    windowName: "MyMod_Window",
    width: 840f,
    height: 580f,
    sortingOrder: 460,
    onBackdropClick: () => overlay.SetActive(false));
```

Call `UiFactory.EnsureEventSystem()` if you open UI early or outside standard desktop scenes.

### `UiFactory` Widget Reference

| Helper | Purpose |
| ------ | ------- |
| `CreatePanel(name, parent, bgColor, raycast, outline, rounded)` | Rounded (or flat) sliced `Image` panel tagged for automatic live theme switching. |
| `CreateText(name, parent, text, fontSize, align, color, style)` | `TextMeshProUGUI` using the game's native font asset, ellipsis overflow, and theme tagging. |
| `CreateButton(name, parent, label, bgColor, onClick, fontSize, style)` | Rounded clickable button with auto-contrasting label text. |
| `CreateSwatchButton(name, parent, label, swatchColor, onClick, fontSize, style)` | Vanilla `#444648` button with a crisp left-edge color stripe (great for block palettes). |
| `CreateCloseButton(name, parent, onClick, fontSize)` | Clean header `"X"` button matching vanilla windows. |
| `CreateInputField(name, parent, placeholder, fontSize)` | Masked `TMP_InputField` styled in `BgDarker`. |
| `CreateSlider(name, parent, min, max, cur, onChanged, wholeNumbers)` | Vanilla-styled slider with blue fill track and circular handle. |
| `CreateCheckbox(name, parent, label, fontSize, onChanged)` | Checkbox using procedural checkmark sprite (`fontSize` defaults to `13f`, `onChanged` optional). |
| `CreateScrollView(name, parent, bgColor, spacing, padding)` | Returns `(ScrollRect scroll, RectTransform content)` with `VerticalLayoutGroup`, `ContentSizeFitter`, and auto-hide scrollbar. |
| `CloneNativeDropdown(name, parent)` | Clones a vanilla `DropdownUI` `TMP_Dropdown`, strips `Themeable*` hooks, applies current theme colors, and falls back to a self-contained `TMP_Dropdown` if no template is loaded. |
| `SetDropdownOptions(dd, options, selectedIndex)` | Replaces options on a `TMP_Dropdown`, clamps index, refreshes caption text/color without firing `onValueChanged`. |
| `SetButtonColors(btn, bgColor)` | Alias for `SetButtonBg(btn, bgColor)` — updates button background and auto-contrasts label text. |
| `MakeDraggable(dragHandle, targetWindow)` | Lets players drag windows by their header bar and brings them to front. |
| `SetAnchorStretch(minX, minY, maxX, maxY, padL, padB, padR, padT)` | Fluent `RectTransform` extension using **positive** inward padding on all 4 sides (`offsetMax = (-padR, -padT)`). |
| `SetTopAnchored(topOffset, height, hPad)` | Anchors a row cleanly from the top of a container using positive `topOffset` and `hPad`. |
| `FormatMoney(val)` / `FormatMoneyShort(val)` | Uses vanilla `StringFormatter.FloatToMoney` with compact fallback (`$1.23M`). |

Example using native dropdown helpers:

```csharp
var dd = UiFactory.CloneNativeDropdown("TargetDd", panel.transform);
dd.GetComponent<RectTransform>().SetAnchorStretch(0f, 0f, 1f, 0.5f, 8f, 4f, 8f, 4f);
UiFactory.SetDropdownOptions(dd, new List<string> { "Alpha", "Beta", "Gamma" }, selectedIndex: 0);
```

---

## 4. Automatic 4-Theme Support

Every `UiFactory` element using a standard role color is automatically tagged and updated live whenever the player switches themes between **Dark**, **Mixed/Light**, **Liquid Glass**, and **Windows Aero**.

Common semantic colors:
- Surfaces: `UiFactory.MainBg`, `PanelBg`, `BgDarker`, `CardBg`, `CardAltBg`, `HeaderBg`, `TechLockedBg`
- Controls: `UiFactory.ButtonBg`, `AccentBlue`, `SliderFillBlue`, `AccentGreen`, `AccentRed`, `AccentAmber`
- Text/Icons: `UiFactory.TextPrimary`, `TextMuted`, `IconColor`, `TextYellow`, `TextCostRed`, `BorderCol`
- Contrast helper: `UiFactory.ContrastTextFor(bgColor)`

If you have custom dynamic colors that change outside `UiFactory`, subscribe to `UiFactory.OnThemeChanged`:

```csharp
UiFactory.OnThemeChanged += () => RefreshMyCustomColors();
```

---

## 5. Fast Catalog + Form Windows with `StudioWindowShell`

For hardware designer mods (catalog list on the left, name + `< selector >` + preview + build button on the right), `StudioWindowShell` builds the entire themed window in one call:

```csharp
var shell = StudioWindowShell.Create(
    prefix: "PTVrmLab",
    height: 560f,
    windowTitle: "VRM Lab Studio",
    catalogTitle: "Custom VRM Catalog",
    nameLabel: "VRM Name",
    defaultName: "VRM Mk I",
    namePlaceholder: "Enter VRM name...",
    selectorLabel: "Topology Tier (Tech-Gated)",
    techTreeBtnLabel: "VRM Tech Tree",
    techTabId: "vrmlab",
    defaultBuildLabel: "Start VRM Project",
    onCycleTech: dir => CycleTech(dir),
    onBuildClicked: () => StartBuild());

// Populate catalog rows on the left
shell.RebuildCatalogRows(
    items: Catalog.Items,
    emptyMessage: "No custom VRMs yet.\nCreate one on the right ->",
    getId: s => s.Id,
    getTitle: s => s.Name,
    getSub: s => $"Pwr {s.PowerMult:0.00}x · Fail {s.FailMult:0.00}x · +${s.BomCost}",
    onDelete: item => DeleteSpec(item));

// Sync button state with active timed project
shell.UpdateBuildState(
    projectId: "vrmlab_design",
    readyLabel: "Start VRM Project",
    idleStatus: "Ready to start VRM R&D.",
    activeStatus: "Project running in side window...");
```

Use `StudioWindowShell.SetSegmentButton(btn, selected, unlocked)` to style segmented tier/option buttons cleanly across themes.

---

Next: **[06 — Timed Projects & Save Persistence](06-Timed-Projects-and-Save-Persistence)**
