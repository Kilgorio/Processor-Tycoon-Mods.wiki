# 01 — Environment Setup

This page walks through installing **BepInEx 5**, inspecting **Processor Tycoon's** managed assemblies, configuring a `.csproj`, and compiling your first plugin DLL.

---

## 1. Install BepInEx 5 (Unity Mono)

**Processor Tycoon** beta builds use **Unity Mono**, so you must use **BepInEx 5.x** (not BepInEx 6 IL2CPP).

### Windows (x64)
1. Download **BepInEx 5.4.x (win_x64)** from [BepInEx Releases](https://github.com/BepInEx/BepInEx/releases).
2. Extract it into your game root folder — the directory containing `Processor Tycoon Beta.exe` and `UnityPlayer.dll`.
3. Launch the game once and close it so BepInEx creates:
   - `BepInEx/core/` (`BepInEx.dll`, `0Harmony.dll`, `Mono.Cecil.dll`)
   - `BepInEx/plugins/`
   - `BepInEx/config/`
   - `BepInEx/LogOutput.log`

> **Tip:** If `BepInEx/LogOutput.log` is not created on launch, double-check that `winhttp.dll` and `doorstop_config.ini` sit right next to `Processor Tycoon Beta.exe`, and launch via the game executable directly.

### Linux / macOS
1. Download the matching `BepInEx_linux_x64_5.4.x` or `BepInEx_macos_x64_5.4.x` archive.
2. Extract it into the game root folder.
3. Mark the launcher executable:
   ```bash
   chmod +x run_bepinex.sh
   ```
4. Launch once via `./run_bepinex.sh` to generate `BepInEx/plugins/` and `BepInEx/config/`.

### Install `PTModdingAPI` (Required for API Mods)
Download the latest pack from [Releases (v0.1.21)](https://github.com/Kilgorio/Processor-Tycoon-Mods/releases/tag/v0.1.21) and copy at least `BepInEx/plugins/PTModdingAPI/PTModdingAPI.dll` (plus optionally `PTModMenu/PTModMenu.dll`) into your game's `BepInEx/plugins/` folder.

---

## 2. Inspecting the Game Assembly

The managed game code lives in:

```text
<GameRoot>/Processor Tycoon Beta_Data/Managed/Assembly-CSharp.dll
```

*(Note: older stable installs used `Processor Tycoon_Data/Managed/Assembly-CSharp.dll`. Always compile against the exact game version you are targeting!)*

Recommended inspection tools:
- **ILSpy** (cross-platform, free) — fastest for browsing namespaces, methods, and fields.
- **dnSpyEx** (Windows) — great for inspecting IL and searching references.
- **`Mono.Cecil`** (already bundled at `BepInEx/core/Mono.Cecil.dll`) — handy for PowerShell one-liners to inspect signatures quickly:

```powershell
Add-Type -Path 'E:\Games\Processor Tycoon\BepInEx\core\Mono.Cecil.dll'
$asm = [Mono.Cecil.AssemblyDefinition]::ReadAssembly(
    'E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\Assembly-CSharp.dll')

$t = $asm.MainModule.GetType('ProcessorTycoon.Hardware.Math.CpuMath')
$t.Methods | Where-Object { $_.IsPublic } | ForEach-Object {
    $ps = ($_.Parameters | ForEach-Object { "$($_.ParameterType.Name) $($_.Name)" }) -join ', '
    "$($_.ReturnType.Name) $($_.Name)($ps)"
}
```

### Key Game Namespaces

| Namespace | Contents |
| --------- | -------- |
| `ProcessorTycoon` | `Player`, `GameManager`, `DataFinder`, `StringFormatter`, `DataHelper` |
| `ProcessorTycoon.AISystem` | `AIBehaviourCreation`, `AIBehaviourResearch`, `AIBehaviourMarket`, `AIBehaviourFinance`, `AIBehaviourBusiness`, `AIBehaviourProduction` |
| `ProcessorTycoon.CompanySystem` | `ICompany`, `Company`, `AICompany`, `CompanyDataProvider`, `CompanyHelper` |
| `ProcessorTycoon.Hardware` | `Cpu`, `CpuBase`, `CpuDesign`, `IPackage`, `Package`, `CustomSocket`, `ProcessNode`, `Memory`, `Architecture` |
| `ProcessorTycoon.Hardware.Creation` | `CreatorManager`, `CreatorCpu`, `CreatorSocket`, `HardwareSelectorWindow` |
| `ProcessorTycoon.Hardware.Math` | `CpuMath`, `HardwareMath` |
| `ProcessorTycoon.MarketSystem` | `Market`, `MarketType`, `Segment`, `MarketHelper` |
| `ProcessorTycoon.ProjectSystem` | `Project`, `ProjectCompletedHandler`, `ProjectManager` |
| `ProcessorTycoon.ResearchSystem` | `ResearchSector`, `ResearchTreeWindow`, `Technology`, `TechnologyType`, `ResearchMath` |
| `ProcessorTycoon.Save` | `SaveHandler`, `DataConverter` |
| `ProcessorTycoon.TimeSystem` | `DateController`, `TimerScheduler` |
| `ProcessorTycoon.UI` / `.Themes` | `ButtonUI`, `DropdownUI`, `SliderUI`, `ToggleUI`, `InfoText`, `ThemeManager` |

---

## 3. Setting Up Your `.csproj`

Create a folder `ModsSrc/MyAwesomeMod/` with `MyAwesomeMod.csproj` targeting **`net472`** and **`<LangVersion>latest</LangVersion>`**:

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net472</TargetFramework>
    <AssemblyName>MyAwesomeMod</AssemblyName>
    <RootNamespace>MyAwesomeMod</RootNamespace>
    <LangVersion>latest</LangVersion>
    <WarningLevel>4</WarningLevel>
    <OutputPath>E:\Games\Processor Tycoon\BepInEx\plugins\MyAwesomeMod\</OutputPath>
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

> **Important:** Always set `<Private>false</Private>` and `<CopyLocalLockFileAssemblies>false</CopyLocalLockFileAssemblies>` so you never duplicate game or Unity DLLs inside `BepInEx/plugins/<YourMod>/`.

---

## 4. Building Your Mod

### Option A: `dotnet build`
```powershell
dotnet build ModsSrc\MyAwesomeMod\MyAwesomeMod.csproj -c Release
```

### Option B: Roslyn `csc.exe` with a response file (`.rsp`)
This is fast, produces zero `bin/`/`obj/` folders, and catches issues strictly with `/warn:4`:

```text
/target:library
/optimize+
/warn:4
/langversion:latest
/out:"E:\Games\Processor Tycoon\BepInEx\plugins\MyAwesomeMod\MyAwesomeMod.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\netstandard.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\mscorlib.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\System.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\System.Core.dll"
/r:"E:\Games\Processor Tycoon\BepInEx\core\BepInEx.dll"
/r:"E:\Games\Processor Tycoon\BepInEx\core\0Harmony.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\Assembly-CSharp.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\UnityEngine.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\UnityEngine.CoreModule.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\UnityEngine.UI.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\UnityEngine.UIModule.dll"
/r:"E:\Games\Processor Tycoon\Processor Tycoon Beta_Data\Managed\Unity.TextMeshPro.dll"
/r:"E:\Games\Processor Tycoon\BepInEx\plugins\PTModdingAPI\PTModdingAPI.dll"
"E:\Games\Processor Tycoon\ModsSrc\MyAwesomeMod\MyAwesomeModPlugin.cs"
```

Run it:
```powershell
& "C:\Program Files\Microsoft Visual Studio\18\Community\MSBuild\Current\Bin\Roslyn\csc.exe" /nologo "@build_myawesomemod.rsp"
```

---

Next: **[02 — Your First BepInEx Mod](02-Your-First-BepInEx-Mod)**
