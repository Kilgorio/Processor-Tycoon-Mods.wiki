# 07 — Complete Example Mod (`PTVrmLab`)

This page provides a **complete, compile-verified** mod (**`PTVrmLab` — Custom Voltage Regulator Designer**) that uses every core feature of `PTModdingAPI` v1.1.0:
- `PTModMenu`-compatible live `Enabled` toggle + `ModApi.SetOwnerEnabled`
- Custom **VRM Lab** Research tab (`ModTechRegistry`) with 3 tech nodes
- `StudioWindowShell` designer modal window
- `PersistentDesignProject<VrmSpec>` timed R&D project in the side window
- `DesignCatalog<VrmSpec>` + `CreatorCpuSlotDef` bottom-bar selector + `HardwareMenuButtonDef`
- `RegisterCpuStatModifier` with Player + AI parity
- `CpuBomTracker` for per-CPU BOM costs
- `RegisterInspectorStatsProvider` for **Inspector → Mod Stats**
- `RegisterSaveParticipant` sidecar save/load persistence

---

## 1. `ModsSrc/PTVrmLab/PTVrmLab.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net472</TargetFramework>
    <AssemblyName>PTVrmLab</AssemblyName>
    <RootNamespace>PTVrmLab</RootNamespace>
    <LangVersion>latest</LangVersion>
    <WarningLevel>4</WarningLevel>
    <OutputPath>E:\Games\Processor Tycoon\BepInEx\plugins\PTVrmLab\</OutputPath>
    <AppendTargetFrameworkToOutputPath>false</AppendTargetFrameworkToOutputPath>
    <CopyLocalLockFileAssemblies>false</CopyLocalLockFileAssemblies>
    <DebugType>none</DebugType>
  </PropertyGroup>

  <ItemGroup>
    <Reference Include="BepInEx">
      <HintPath>E:\Games\Processor Tycoon\BepInEx\core\BepInEx.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="0Harmony">
      <HintPath>E:\Games\Processor Tycoon\BepInEx\core\0Harmony.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="Assembly-CSharp">
      <HintPath>E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\Assembly-CSharp.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine">
      <HintPath>E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\UnityEngine.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine.CoreModule">
      <HintPath>E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\UnityEngine.CoreModule.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine.UI">
      <HintPath>E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\UnityEngine.UI.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="UnityEngine.UIModule">
      <HintPath>E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\UnityEngine.UIModule.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="Unity.TextMeshPro">
      <HintPath>E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\Unity.TextMeshPro.dll</HintPath>
      <Private>false</Private>
    </Reference>
    <Reference Include="PTModdingAPI">
      <HintPath>E:\Games\Processor Tycoon\BepInEx\plugins\PTModdingAPI\PTModdingAPI.dll</HintPath>
      <Private>false</Private>
    </Reference>
  </ItemGroup>
</Project>
```

---

## 2. `ModsSrc/PTVrmLab/PTVrmLabPlugin.cs`

```csharp
using System;
using System.Collections.Generic;
using System.Globalization;
using System.Text;
using BepInEx;
using BepInEx.Configuration;
using BepInEx.Logging;
using ProcessorTycoon.CompanySystem;
using ProcessorTycoon.Hardware;
using PTModdingAPI;
using UnityEngine;

namespace PTVrmLab
{
    public sealed class VrmSpec
    {
        public string Id;
        public string Name;
        public int Tier; // 0 = Linear, 1 = Multi-Phase Buck, 2 = Digital DrMOS
        public float PowerMult;
        public float FailMult;
        public int BomCost;
    }

    public sealed class VrmSnapshot
    {
        public string Name;
        public int Tier;
        public float PowerMult;
        public float FailMult;
        public int BomCost;
    }

    [BepInPlugin(PluginGuid, PluginName, PluginVersion)]
    [BepInDependency("com.processortycoon.moddingapi", BepInDependency.DependencyFlags.HardDependency)]
    public sealed class PTVrmLabPlugin : BaseUnityPlugin
    {
        public const string PluginGuid = "com.example.ptvrmlab";
        public const string PluginName = "PT VRM Lab (Example Mod)";
        public const string PluginVersion = "1.0.0";
        private const string TabId = "vrmlab";
        private const string ProjectId = "vrmlab_design";

        internal static ManualLogSource Log;
        internal static ConfigEntry<bool> EnabledConfig;

        private static readonly DesignCatalog<VrmSpec> Catalog = new DesignCatalog<VrmSpec>(s => s.Id);
        private static readonly PersistentDesignProject<VrmSpec> Project = new PersistentDesignProject<VrmSpec>(ProjectId);
        private static readonly CpuBomTracker BomTracker = new CpuBomTracker();

        private static readonly Dictionary<string, VrmSnapshot> PendingByName = new Dictionary<string, VrmSnapshot>(StringComparer.OrdinalIgnoreCase);
        private static readonly Dictionary<int, VrmSnapshot> CommittedByCpuId = new Dictionary<int, VrmSnapshot>();

        private static string _activeMode = "AUTO";
        private static int _editorTier;
        private static int _nextId = 1;
        private static StudioWindowShell _shell;

        private void Awake()
        {
            Log = Logger;

            EnabledConfig = Config.Bind("General", "Enabled", true, "Enable or disable VRM Lab live.");
            EnabledConfig.SettingChanged += (_, _) =>
            {
                ModApi.SetOwnerEnabled(PluginGuid, EnabledConfig.Value);
                if (!EnabledConfig.Value && _shell?.OverlayGo != null)
                    _shell.OverlayGo.SetActive(false);
            };
            ModApi.SetOwnerEnabled(PluginGuid, EnabledConfig.Value);

            RegisterTechTree();
            RegisterHooks();
            Log.LogInfo($"{PluginName} v{PluginVersion} loaded.");
        }

        private static void RegisterTechTree()
        {
            var tab = new ModTechTabDef
            {
                OwnerGuid = PluginGuid,
                TabId = TabId,
                TabTitle = "VRM Lab",
                Subtitle = "Voltage Regulator Topologies",
                ActionButtonLabel = "VRM Studio",
                OnActionButtonClick = OpenStudio,
                IsModEnabled = () => EnabledConfig.Value,
                OnNodeResearched = (comp, node, isPlayer) =>
                {
                    if (isPlayer)
                    {
                        Catalog.InvalidateAutoCache();
                        ModApi.MarkCreatorSlotsDirty();
                        ModApi.RefreshCreatorCpu();
                    }
                }
            };

            tab.Branches.Add(new ModTechBranchDef
            {
                Id = 0,
                Name = "Power Delivery",
                AccentColor = UiFactory.AccentBlue
            });

            tab.Nodes.Add(new ModTechNodeDef
            {
                Id = "vrm_linear",
                ShortName = "Linear",
                Name = "Linear Regulator",
                Branch = 0,
                Tier = 0,
                Year = 1971,
                BaseDays = 60f,
                MonthlyCost = 350_000f,
                Description = "Basic linear regulation for early sockets.",
                EffectsSummary = "• Unlocks Linear VRM\n• -2% Power · +$2 BOM"
            });

            tab.Nodes.Add(new ModTechNodeDef
            {
                Id = "vrm_buck",
                ShortName = "Buck PWM",
                Name = "Multi-Phase Buck PWM",
                Branch = 0,
                Tier = 1,
                Year = 1989,
                BaseDays = 110f,
                MonthlyCost = 4_500_000f,
                Prereqs = new[] { "vrm_linear" },
                Description = "Interleaved switching buck phases for desktop CPUs.",
                EffectsSummary = "• Unlocks Buck PWM\n• -5% Power · -5% Fail · +$6 BOM"
            });

            tab.Nodes.Add(new ModTechNodeDef
            {
                Id = "vrm_drmos",
                ShortName = "DrMOS",
                Name = "Digital DrMOS Stage",
                Branch = 0,
                Tier = 2,
                Year = 2008,
                BaseDays = 160f,
                MonthlyCost = 28_000_000f,
                Prereqs = new[] { "vrm_buck" },
                Description = "Integrated driver + MOSFET smart power stages.",
                EffectsSummary = "• Unlocks Digital DrMOS\n• -9% Power · -10% Fail · +$11 BOM"
            });

            ModTechRegistry.RegisterTechTab(tab);
        }

        private static void RegisterHooks()
        {
            ModApi.RegisterSaveParticipant(TabId + "_data", Serialize, Deserialize, ClearState);

            BomTracker.RegisterHooks(
                isEnabled: () => EnabledConfig.Value,
                getActivePreviewBom: () => ResolveActivePlayerSpec()?.BomCost ?? 0,
                ownerGuid: PluginGuid);

            ModApi.RegisterHardwareMenuAction(new HardwareMenuButtonDef
            {
                OwnerGuid = PluginGuid,
                Id = "vrmlab_open",
                Label = "New VRM",
                IsVisible = () => EnabledConfig.Value,
                OnClick = OpenStudio
            });

            ModApi.RegisterCreatorCpuSlot(new CreatorCpuSlotDef
            {
                OwnerGuid = PluginGuid,
                SlotId = "vrmlab_slot",
                Label = "VRM",
                IsVisible = () => EnabledConfig.Value && ModApi.CurrentCreatorPackage != null && ModApi.CurrentCreatorPackage.IsPgaOrLga,
                IsInteractable = () => true,
                GetDisplayText = () =>
                {
                    if (_activeMode == "NONE") return "None (Base)";
                    var s = ResolveActivePlayerSpec();
                    if (s == null) return "None Unlocked";
                    string prefix = _activeMode == "AUTO" ? "Auto: " : "";
                    return $"{prefix}{s.Name} ({(s.PowerMult - 1f) * 100f:+0;-0;0}% Pwr, +${s.BomCost})";
                },
                GetBadgeColor = () => _activeMode == "NONE" ? UiFactory.ButtonBg : UiFactory.AccentBlue,
                OnPrev = () =>
                {
                    _activeMode = Catalog.CycleMode(_activeMode, -1);
                    ModApi.MarkCreatorSlotsDirty();
                    ModApi.RefreshCreatorCpu();
                },
                OnNext = () =>
                {
                    _activeMode = Catalog.CycleMode(_activeMode, 1);
                    ModApi.MarkCreatorSlotsDirty();
                    ModApi.RefreshCreatorCpu();
                },
                OnOpenStudio = OpenStudio
            });

            ModApi.RegisterCpuStatModifier((ctx, mods) =>
            {
                if (!EnabledConfig.Value || ctx?.Package == null || !ctx.Package.IsPgaOrLga) return;

                if (ctx.ExistingCpu != null)
                {
                    if (CommittedByCpuId.TryGetValue(ctx.ExistingCpu.SaveID, out var saved))
                    {
                        mods.PowerMultiplier *= saved.PowerMult;
                        mods.FailureMultiplier *= saved.FailMult;
                    }
                    return;
                }

                VrmSpec spec = (ctx.IsAiSimulation || ctx.IsAiCreation)
                    ? BuildAutoSpecForCompany(ctx.Company)
                    : ResolveActivePlayerSpec();

                if (spec == null) return;
                mods.PowerMultiplier *= spec.PowerMult;
                mods.FailureMultiplier *= spec.FailMult;
                if (ctx.IsAiSimulation || ctx.IsAiCreation)
                    mods.BomExtraCost += spec.BomCost;
            }, PluginGuid);

            ModApi.RegisterCpuStartedListener(cpu =>
            {
                if (!EnabledConfig.Value || cpu?.Package == null || !cpu.Package.IsPgaOrLga || string.IsNullOrEmpty(cpu.Name))
                    return;

                bool isAi = cpu.Company == null || !cpu.Company.IsPlayer;
                VrmSpec spec = isAi ? BuildAutoSpecForCompany(cpu.Company) : ResolveActivePlayerSpec();
                if (spec == null) return;

                PendingByName[cpu.Name] = new VrmSnapshot
                {
                    Name = spec.Name,
                    Tier = spec.Tier,
                    PowerMult = spec.PowerMult,
                    FailMult = spec.FailMult,
                    BomCost = spec.BomCost
                };
            }, PluginGuid);

            ModApi.RegisterCpuCompletedListener(cpu =>
            {
                if (cpu == null || cpu.SaveID <= 0 || string.IsNullOrEmpty(cpu.Name)) return;
                if (PendingByName.TryGetValue(cpu.Name, out var snap))
                {
                    PendingByName.Remove(cpu.Name);
                    CommittedByCpuId[cpu.SaveID] = snap;
                }
            }, PluginGuid);

            ModApi.RegisterInspectorStatsProvider((cpu, entries) =>
            {
                if (cpu == null || !CommittedByCpuId.TryGetValue(cpu.SaveID, out var snap)) return;
                entries.Add(new ModInspectorEntry
                {
                    ModName = "PT VRM Lab",
                    Summary = $"{snap.Name} (Tier {snap.Tier + 1})",
                    Details = $"Power: {snap.PowerMult:0.00}x   |   Failure: {snap.FailMult:0.00}x   |   BOM: +${snap.BomCost}"
                });
            }, PluginGuid);
        }

        private static VrmSpec ResolveActivePlayerSpec() =>
            Catalog.Resolve(ref _activeMode, TabId, _ => BuildAutoSpecForCompany(ProcessorTycoon.Player.Instance?.Company));

        private static int GetHighestUnlockedTier(ICompany comp)
        {
            if (comp == null) return -1;
            if (ModTechRegistry.IsUnlocked(TabId, comp, "vrm_drmos")) return 2;
            if (ModTechRegistry.IsUnlocked(TabId, comp, "vrm_buck")) return 1;
            if (ModTechRegistry.IsUnlocked(TabId, comp, "vrm_linear")) return 0;
            return -1;
        }

        private static VrmSpec BuildSpecForTier(int tier, string id, string name) => tier switch
        {
            2 => new VrmSpec { Id = id, Name = name, Tier = 2, PowerMult = 0.91f, FailMult = 0.90f, BomCost = 11 },
            1 => new VrmSpec { Id = id, Name = name, Tier = 1, PowerMult = 0.95f, FailMult = 0.95f, BomCost = 6 },
            0 => new VrmSpec { Id = id, Name = name, Tier = 0, PowerMult = 0.98f, FailMult = 1.00f, BomCost = 2 },
            _ => null
        };

        private static VrmSpec BuildAutoSpecForCompany(ICompany comp)
        {
            int tier = GetHighestUnlockedTier(comp);
            if (tier < 0) return null;
            string tierName = tier == 2 ? "Digital DrMOS" : (tier == 1 ? "Buck PWM" : "Linear VRM");
            return BuildSpecForTier(tier, "AUTO_" + tier, tierName);
        }

        private static void OpenStudio()
        {
            if (!EnabledConfig.Value) return;
            EnsureStudioBuilt();
            int maxTier = GetHighestUnlockedTier(ProcessorTycoon.Player.Instance?.Company);
            _editorTier = Mathf.Clamp(_editorTier, 0, Math.Max(0, maxTier));
            RefreshStudio();
            _shell.OverlayGo.SetActive(true);
            _shell.OverlayGo.transform.SetAsLastSibling();
        }

        private static void EnsureStudioBuilt()
        {
            if (_shell != null) return;
            _shell = StudioWindowShell.Create(
                prefix: "PTVrmLab",
                height: 540f,
                windowTitle: "VRM Lab Studio",
                catalogTitle: "Custom VRM Catalog",
                nameLabel: "VRM Design Name",
                defaultName: "VRM Mk I",
                namePlaceholder: "Enter VRM name...",
                selectorLabel: "Topology Tier (Tech-Gated)",
                techTreeBtnLabel: "VRM Tech Tree",
                techTabId: TabId,
                defaultBuildLabel: "Start VRM Project",
                onCycleTech: dir =>
                {
                    int maxTier = GetHighestUnlockedTier(ProcessorTycoon.Player.Instance?.Company);
                    if (maxTier < 0) return;
                    int count = maxTier + 1;
                    _editorTier = (_editorTier + dir + count) % count;
                    RefreshStudio();
                },
                onBuildClicked: StartNewVrmProject);
        }

        private static void RefreshStudio()
        {
            if (_shell == null) return;
            int maxTier = GetHighestUnlockedTier(ProcessorTycoon.Player.Instance?.Company);
            var preview = maxTier >= 0 ? BuildSpecForTier(_editorTier, "PREV", _shell.NameInput.text) : null;

            _shell.TechLabel.text = preview != null
                ? (preview.Tier == 2 ? "Digital DrMOS" : (preview.Tier == 1 ? "Multi-Phase Buck PWM" : "Linear Regulator"))
                : "Locked — Research VRM Lab";

            _shell.PreviewText.text = preview != null
                ? $"Power: {preview.PowerMult:0.00}x   |   Failure: {preview.FailMult:0.00}x   |   BOM: +${preview.BomCost}\n" +
                  $"R&D Time: {GetDays(preview.Tier)} days   |   Cost: {UiFactory.FormatMoney(GetCost(preview.Tier))}"
                : "Unlock Linear Regulator in the VRM Lab research tab first.";

            _shell.RebuildCatalogRows(
                Catalog.Items,
                "No custom VRMs yet.\nBuild one on the right ->",
                s => s.Id,
                s => s.Name,
                s => $"Pwr {s.PowerMult:0.00}x · Fail {s.FailMult:0.00}x · +${s.BomCost}",
                item =>
                {
                    Catalog.Items.Remove(item);
                    if (_activeMode == item.Id) _activeMode = "AUTO";
                    Catalog.InvalidateAutoCache();
                    RefreshStudio();
                    ModApi.MarkCreatorSlotsDirty();
                    ModApi.RefreshCreatorCpu();
                });

            _shell.UpdateBuildState(
                ProjectId,
                "Start VRM Project",
                preview != null ? "Ready to develop." : "Research required.",
                "Developing VRM in side window...");
            if (preview == null) _shell.BuildButton.interactable = false;
        }

        private static int GetDays(int tier) => tier == 2 ? 120 : (tier == 1 ? 85 : 55);
        private static float GetCost(int tier) => tier == 2 ? 12_000_000f : (tier == 1 ? 3_500_000f : 650_000f);

        private static void StartNewVrmProject()
        {
            int maxTier = GetHighestUnlockedTier(ProcessorTycoon.Player.Instance?.Company);
            if (maxTier < 0 || Project.IsActive) return;

            string name = string.IsNullOrWhiteSpace(_shell?.NameInput?.text) ? $"VRM Mk {_nextId}" : _shell.NameInput.text.Trim();
            string id = $"VRM_{_nextId++}";
            var spec = BuildSpecForTier(Mathf.Clamp(_editorTier, 0, maxTier), id, name);
            BeginProject(spec, GetDays(spec.Tier), GetCost(spec.Tier), 0f);
            RefreshStudio();
        }

        private static void BeginProject(VrmSpec spec, int days, float cost, float initialProgress)
        {
            Project.Start(spec, spec.Name, "VRM R&D", days, cost, initialProgress, () =>
            {
                Catalog.Items.Add(spec);
                _activeMode = spec.Id;
                Catalog.InvalidateAutoCache();
                RefreshStudio();
                ModApi.MarkCreatorSlotsDirty();
                ModApi.RefreshCreatorCpu();
            });
        }

        private static void ClearState()
        {
            Catalog.Clear();
            Project.Clear();
            BomTracker.Clear();
            PendingByName.Clear();
            CommittedByCpuId.Clear();
            _activeMode = "AUTO";
            _nextId = 1;
        }

        private static string Serialize()
        {
            var sb = new StringBuilder();
            sb.AppendLine($"META|{_activeMode}|{_nextId.ToString(CultureInfo.InvariantCulture)}");
            for (int i = 0; i < Catalog.Items.Count; i++)
            {
                var s = Catalog.Items[i];
                sb.AppendLine($"SPEC|{SaveCodec.CleanField(s.Id)}|{SaveCodec.CleanField(s.Name)}|{s.Tier}|{SaveCodec.FormatFloat(s.PowerMult)}|{SaveCodec.FormatFloat(s.FailMult)}|{s.BomCost}");
            }
            Project.WritePendingLine(sb, s =>
                $"{SaveCodec.CleanField(s.Id)}|{SaveCodec.CleanField(s.Name)}|{s.Tier}|{SaveCodec.FormatFloat(s.PowerMult)}|{SaveCodec.FormatFloat(s.FailMult)}|{s.BomCost}");
            BomTracker.WriteLines(sb);
            foreach (var kv in CommittedByCpuId)
            {
                var s = kv.Value;
                sb.AppendLine($"SNAP|{kv.Key}|{SaveCodec.CleanField(s.Name)}|{s.Tier}|{SaveCodec.FormatFloat(s.PowerMult)}|{SaveCodec.FormatFloat(s.FailMult)}|{s.BomCost}");
            }
            return sb.ToString();
        }

        private static void Deserialize(string data)
        {
            ClearState();
            if (string.IsNullOrWhiteSpace(data)) return;

            foreach (var raw in data.Split(new[] { '\r', '\n' }, StringSplitOptions.RemoveEmptyEntries))
            {
                var p = raw.Split('|');
                if (p.Length < 2) continue;
                if (BomTracker.TryReadLine(p)) continue;

                if (p[0] == "META" && p.Length >= 3)
                {
                    _activeMode = p[1];
                    _nextId = Math.Max(1, SaveCodec.ParseInt(p[2], 1));
                }
                else if (p[0] == "SPEC" && p.Length >= 7)
                {
                    Catalog.Items.Add(new VrmSpec
                    {
                        Id = p[1],
                        Name = p[2],
                        Tier = SaveCodec.ParseInt(p[3], 0),
                        PowerMult = SaveCodec.ParseFloat(p[4], 1f),
                        FailMult = SaveCodec.ParseFloat(p[5], 1f),
                        BomCost = SaveCodec.ParseInt(p[6], 0)
                    });
                }
                else if (p[0] == "SNAP" && p.Length >= 7)
                {
                    int cid = SaveCodec.ParseInt(p[1], -1);
                    if (cid > 0)
                    {
                        CommittedByCpuId[cid] = new VrmSnapshot
                        {
                            Name = p[2],
                            Tier = SaveCodec.ParseInt(p[3], 0),
                            PowerMult = SaveCodec.ParseFloat(p[4], 1f),
                            FailMult = SaveCodec.ParseFloat(p[5], 1f),
                            BomCost = SaveCodec.ParseInt(p[6], 0)
                        };
                    }
                }
                else
                {
                    Project.TryReadPendingLine(p, 10, (cols, start) => new VrmSpec
                    {
                        Id = cols[start],
                        Name = cols[start + 1],
                        Tier = SaveCodec.ParseInt(cols[start + 2], 0),
                        PowerMult = SaveCodec.ParseFloat(cols[start + 3], 1f),
                        FailMult = SaveCodec.ParseFloat(cols[start + 4], 1f),
                        BomCost = SaveCodec.ParseInt(cols[start + 5], 0)
                    }, 85, 3_500_000f, BeginProject);
                }
            }
            Catalog.InvalidateAutoCache();
            ModApi.MarkCreatorSlotsDirty();
        }
    }
}
```

---

Next: **[08 — Cross-Mod Interop & Best Practices](08-Cross-Mod-Interop-and-Best-Practices)**
