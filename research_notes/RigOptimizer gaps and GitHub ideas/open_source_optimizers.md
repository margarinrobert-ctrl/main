# Open-source Windows game-optimizer / tweak / debloat tools on GitHub: what RigOptimizer lacks or could borrow (as of 2026-11-29)

Method note: repo metadata (stars, last push, archived flag, SPDX licence, language) came from the GitHub search API on 2026-11-29. README and config files were read from raw.githubusercontent.com on the same day. Issue titles and opening text came from the GitHub issue-search API. Where a figure comes from a README and not the API, that is stated. I could not use review sites (Tom's Hardware, How-To Geek, XDA) or Reddit because the web scraper ran out of credits partway through, so this inventory rests almost entirely on primary GitHub sources. That gap is listed below.

## 1. Which projects lead in 2025-2026, which are dead, and what each one does

### Takeaway
Two MIT-licensed PowerShell tools lead by a wide margin: ChrisTitusTech/winutil (~66.9k stars) and Raphire/Win11Debloat (~64.0k). Next come a tier of C# GUI apps: Winhance (15.2k, PolyForm Shield, not open source), optimizerDuck (13.4k, a fast-rising 2026 newcomer), hellzerg/optimizer (18.4k, GPL-3.0) and Bloatynosy (5.9k, MIT, rebooted as "Origin"). A distinct "custom OS" tier (Atlas, ReviOS) changes Windows far more deeply than RigOptimizer does. The most important 2026 find is Stutter Guard (GPL-3.0). It is small, but its design almost copies RigOptimizer's philosophy: an evidence label on every tweak, a journalled undo and detection when Windows Update reverts a tweak.

### Cited findings: inventory table (API data, 2026-11-29)

| Repo | Stars | Last push | Archived | Licence (API) | Language/UI |
|---|---|---|---|---|---|
| [ChrisTitusTech/winutil](https://github.com/ChrisTitusTech/winutil) | 66,903 | 2026-11-23 | no | MIT | PowerShell + WPF |
| [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat) | 63,979 | 2026-11-15 | no | MIT | PowerShell (console + GUI) |
| [ntdevlabs/tiny11builder](https://github.com/ntdevlabs/tiny11builder) | 22,679 | 2026-10-30 | no | none | C# WinUI (ISO builder) |
| [Atlas-OS/Atlas](https://github.com/Atlas-OS/Atlas) | 22,337 | 2026-11-28 | no | GPL-3.0 | PowerShell + Atlas Manager app |
| [Sycnex/Windows10Debloater](https://github.com/Sycnex/Windows10Debloater) | 18,790 | 2023-03-10 | **yes** | MIT | PowerShell (dead) |
| [hellzerg/optimizer](https://github.com/hellzerg/optimizer) | 18,368 | 2026-11-29 | no | GPL-3.0 | C# WinForms, .NET 4.8 |
| [memstechtips/Winhance](https://github.com/memstechtips/Winhance) | 15,208 | 2026-11-29 | no | NOASSERTION (README: PolyForm Shield 1.0.0) | C# |
| [itsfatduck/optimizerDuck](https://github.com/itsfatduck/optimizerDuck) | 13,405 | 2026-11-29 | no | NOASSERTION (README: GPL v3) | C# WPF .NET 10 |
| [farag2/Sophia-Script-for-Windows](https://github.com/farag2/Sophia-Script-for-Windows) | 9,999 | 2026-11-28 | no | MIT | PowerShell module |
| [builtbybel/FluentCleaner](https://github.com/builtbybel/FluentCleaner) | 7,796 | 2026-11-29 | no | MIT | C# WinUI 3 / WinForms |
| [bleachbit/bleachbit](https://github.com/bleachbit/bleachbit) | 7,641 | 2026-11-28 | no | GPL-3.0 | Python |
| [builtbybel/Flyoobe](https://github.com/builtbybel/Flyoobe) (formerly Flyby11) | 7,369 | 2026-10-08 | no | MIT | C# |
| [LeDragoX/Win-Debloat-Tools](https://github.com/LeDragoX/Win-Debloat-Tools) | 6,341 | 2026-10-29 | **yes** | MIT | PowerShell (archived) |
| [undergroundwires/privacy.sexy](https://github.com/undergroundwires/privacy.sexy) | 6,192 | 2026-02-13 | no | AGPL-3.0 | TypeScript (web + Electron) |
| [W4RH4WK/Debloat-Windows-10](https://github.com/W4RH4WK/Debloat-Windows-10) | 6,129 | 2025-09-23 | **yes** | NOASSERTION | PowerShell (dead) |
| [memstechtips/UnattendedWinstall](https://github.com/memstechtips/UnattendedWinstall) | 6,040 | 2026-10-19 | no | MIT | answer files |
| [builtbybel/Bloatynosy](https://github.com/builtbybel/Bloatynosy) | 5,937 | 2026-11-12 | no | MIT | C# .NET 4.8 |
| [builtbybel/ThisIsWin11](https://github.com/builtbybel/ThisIsWin11) | 5,168 | 2023-06-06 | **yes** | MIT | C# (dead) |
| [builtbybel/privatezilla](https://github.com/builtbybel/privatezilla) | 3,725 | 2023-04-18 | no (stale) | MIT | C# |
| [builtbybel/FluentTweaker](https://github.com/builtbybel/FluentTweaker) | 3,548 | 2026-06-08 | no | none | C# WinUI 3 |
| [flick9000/winscript](https://github.com/flick9000/winscript) | 3,074 | 2026-11-29 | no | GPL-3.0 | Astro/web UI generating scripts |
| [builtbybel/CrapFixer](https://github.com/builtbybel/CrapFixer) | 2,536 | 2026-10-08 | no | MIT | C# WinForms |
| [meetrevision/playbook](https://github.com/meetrevision/playbook) (ReviOS) | 2,147 | 2026-11-23 | no | CC-BY-SA-4.0 | AME Wizard playbook |
| [djdallmann/GamingPCSetup](https://github.com/djdallmann/GamingPCSetup) | 1,124 | 2026-10-12 | no | MIT | docs + PowerShell DSC |
| [builtbybel/xd-AntiSpy](https://github.com/builtbybel/xd-AntiSpy) | 1,083 | 2024-09-13 | no (stale) | MIT | C# |
| [Wagnard/display-drivers-uninstaller](https://github.com/Wagnard/display-drivers-uninstaller) (DDU) | 924 | 2026-11-26 | no | MIT | VB.NET |
| [valleyofdoom/PC-Tuning](https://github.com/valleyofdoom/PC-Tuning) (formerly amitxv) | 856 | 2026-09-29 | no | GPL-3.0 | guide + PowerShell |
| [agadiffe/WindowsMize](https://github.com/agadiffe/WindowsMize) | 235 | 2026-10-02 | no | MIT | PowerShell |
| [charlie754/Game-Optimizer-CPUs-Threads-Optimizer](https://github.com/charlie754/Game-Optimizer-CPUs-Threads-Optimizer) | 213 | 2026-11-09 | no | MIT | C++ tray app |
| [LocustWrinkle/process-lasso-alternative](https://github.com/LocustWrinkle/process-lasso-alternative) ("Rein") | 135 | 2026-11-18 | no | MIT | (no code language detected) |
| [valleyofdoom/AutoGpuAffinity](https://github.com/valleyofdoom/AutoGpuAffinity) | 142 | 2026-04-14 | no | GPL-3.0 | Python |
| [valleyofdoom/TimerResolution](https://github.com/valleyofdoom/TimerResolution) | 137 | 2026-01-19 | no | GPL-3.0 | C++ |
| [PrimeBuild-pc/ThreadPilot](https://github.com/PrimeBuild-pc/ThreadPilot) | 79 | 2026-11-29 | no | AGPL-3.0 | C# |
| [Kareem-Shabaka/stutter-guard](https://github.com/Kareem-Shabaka/stutter-guard) | 68 | 2026-11-22 | no | GPL-3.0 | C# |
| [ToXTweaks/ToX-Free-Utility](https://github.com/ToXTweaks/ToX-Free-Utility) | 55 | 2026-11-15 | no | AGPL-3.0 | C# |
| [TatshSiow/Winderust](https://github.com/TatshSiow/Winderust) | 25 | 2026-11-27 | no | GPL-3.0 | Rust |
| [nezhatweaks/nztsapp](https://github.com/nezhatweaks/nztsapp) | 52 | 2025-07-05 | **yes** | GPL-3.0 | C# |

All rows: GitHub search API, `search/repositories?q=repo:<owner/name>`, queried 2026-11-29.

### Cited findings: dead, renamed or missing
- **builtbybel/Winpilot** no longer resolves on GitHub search. The Bloatynosy README says: "The classic Bloatynosy got renamed, then discontinued. Winpilot replaced it and did not last." The author has since rebuilt Bloatynosy as "Origin", modelled on v0.85 ("one window, a list, and a button"). — [Bloatynosy README](https://github.com/builtbybel/Bloatynosy)
- builtbybel says CrapFixer is "my newest — and likely last — fine-tuning app", and that they cut "30+ repos down to 20". Expect churn from this author. — [CrapFixer README](https://github.com/builtbybel/CrapFixer)
- These are archived: Sycnex/Windows10Debloater (last push 2023), W4RH4WK/Debloat-Windows-10, LeDragoX/Win-Debloat-Tools, ThisIsWin11 and nezhatweaks/nztsapp. privatezilla (2023) and xd-AntiSpy (2024) are stale but not archived. — GitHub search API (table above)
- privacy.sexy is still live, but its last push was 2026-02-13, so activity has slowed. — GitHub search API
- amitxv/PC-Tuning now lives at valleyofdoom/PC-Tuning. The old name returned "cannot be searched". — GitHub search API

### Cited findings: per-project features, undo model, presets, CLI and UI

**ChrisTitusTech/winutil (MIT, PowerShell/WPF)**
- Covers program installs, tweaks, fixes ("config") and Windows Update settings. Launched with `irm https://christitus.com/win | iex`. Latest release is 26.11.13, out of 49 releases. — [README](https://github.com/ChrisTitusTech/winutil)
- Presets on the command line: `-Preset Standard|Minimal|Advanced`, defined in a public `config/preset.json`. "Standard" includes `WPFTweaksRestorePoint`, `WPFTweaksServices`, `WPFTweaksTelemetry`, `WPFTweaksDeliveryOptimization`, `WPFTweaksDeleteTempFiles` and others. — [README](https://github.com/ChrisTitusTech/winutil), [preset.json](https://github.com/ChrisTitusTech/winutil/blob/main/config/preset.json)
- **Undo model, which is data-driven.** `config/tweaks.json` holds 69 tweaks. 50 of them carry `registry` arrays, 121 registry entries in total. Each entry stores `Path/Name/Value/Type` plus an `OriginalValue`, which can be `<RemoveEntry>`. Service entries store `StartupType` plus `OriginalType`. 27 tweaks have an `InvokeScript` and 22 have an `UndoScript`. The undo restores a hard-coded *original* value, not the user's own captured prior state. — [tweaks.json](https://github.com/ChrisTitusTech/winutil/blob/main/config/tweaks.json)
- Tweak categories are "Essential Tweaks" (18), "Customize Preferences" (25), "z__Advanced Tweaks - CAUTION" (24) and "Performance Plans - NOT FOR LAPTOPS" (2). Each tweak has a `Description` and a `link` to docs. — [tweaks.json](https://github.com/ChrisTitusTech/winutil/blob/main/config/tweaks.json)
- Commercial upsell: a "Faster Dotnet Implementation" is sold as "Windows Toolbox", and recurring sponsors get the .NET version. — [README](https://github.com/ChrisTitusTech/winutil)
- Has an official docs site and a "Known Issues" page. — [winutil.christitus.com](https://winutil.christitus.com/)

**Raphire/Win11Debloat (MIT, PowerShell)**
- App removal, telemetry/ads/AI (Copilot, Recall, Click to Do, WSAIFabricSvc), context menu, mouse acceleration off, Sticky Keys shortcut, fast-startup off, Windows Update deferral, Game Bar, Brave debloat. — [README](https://github.com/Raphire/Win11Debloat)
- Has a "powerful command-line interface", Audit-mode support, "apply changes to a different user", and a Sysprep mode that applies changes to the Default user profile. It also offers "easily export & import your preferred settings". — [README](https://github.com/Raphire/Win11Debloat)
- Revert: "All of the changes made by Win11Debloat can easily be reverted". The repo has a `Regfiles` folder, and a recent commit is titled "add revert for new windows 11 context menu (#904)". A wiki page covers "Reverting Changes". — [README + file listing](https://github.com/Raphire/Win11Debloat)
- A June 2026 commit replaced the custom app-list files with "GUI config export/import" and "LastUsedSettings.json". It also changed the tool to "verify app removal by checking actual installation state instead of trusting winget output". — [commit message in file listing](https://github.com/Raphire/Win11Debloat)
- Translations exist, with a CI report of "missing and extra language keys" (#860). There is also a `Tests` folder and JSON `Schemas`. — [file listing](https://github.com/Raphire/Win11Debloat)
- Stats: 39 releases (latest 2026.10.30), 45 contributors, 2.9k forks. — [repo page](https://github.com/Raphire/Win11Debloat)

**farag2/Sophia-Script-for-Windows (MIT, PowerShell module)**
- Over 150 functions "using Microsoft's officially documented ways". "Every tweak has a corresponding function to restore the default settings". — [README](https://github.com/farag2/Sophia-Script-for-Windows)
- Applied registry policies show up in gpedit.msc, which makes them auditable by the user. The README claims compatibility with VAC. — [README](https://github.com/farag2/Sophia-Script-for-Windows)
- Profile/preset model: the user edits `Sophia.ps1` and picks which functions to run. A CLI form is `Sophia -Functions "DiagTrackService -Disable", ...` with Tab completion. — [README](https://github.com/farag2/Sophia-Script-for-Windows)
- Ships through Scoop, Chocolatey and WinGet. Archives are built by GitHub Actions. There is a published CODE_SIGNING_POLICY.md. It supports Arm64 and PowerShell 7. — [README](https://github.com/farag2/Sophia-Script-for-Windows)
- Creates its own scheduled tasks with native toast notifications ("Windows Cleanup", "SoftwareDistribution", "Temp"). This is a scheduled-maintenance pattern. — [README](https://github.com/farag2/Sophia-Script-for-Windows)
- Can export and import all file associations as JSON. A GUI successor, SophiApp 2.0 (C# + WinUI 3), is in development. — [README](https://github.com/farag2/Sophia-Script-for-Windows)

**hellzerg/optimizer (GPL-3.0, C#/.NET 4.8)**
- Supports 24 languages. Also includes services, telemetry, stopping automatic updates, an app downloader (`feed.json`), "Advanced tweaks like disabling HPET", a UWP uninstaller, a cleaner, "fix common registry issues", ping/SHODAN lookup, DNS changer, HOSTS editor, file-lock handle killer and a hardware inspector. — [README](https://github.com/hellzerg/optimizer)
- Automation: "Support silent runs using a template file" (AUTOMATION.md) plus command-line options (CONFS.md). It needs `/unsafe` on Windows Server. — [README](https://github.com/hellzerg/optimizer)
- The app catalogue is a JSON feed with x86/x64 links, tag, icon and group. — [FEED.md](https://github.com/hellzerg/optimizer/blob/master/FEED.md)

**memstechtips/Winhance (source-available, PolyForm Shield 1.0.0)**
- App removal for Windows Apps, Legacy Capabilities and Optional Features. Installs external apps through the WinGet COM API, based on marticliment/WinGet-API-from-CSharp. Has Optimize and Customize sections with search, plus a power-plan selector. — [README](https://github.com/memstechtips/Winhance)
- Builds autounattend.xml ("Builder Mode"). WIMUtil makes custom ISOs, "including adding drivers from current OS". — [README](https://github.com/memstechtips/Winhance)
- Config files: "Save settings currently applied in Winhance to a config file for easy importing on a new system". — [README](https://github.com/memstechtips/Winhance)
- Offers installable and portable builds in one installer. — [README](https://github.com/memstechtips/Winhance)
- Licence: "You just can't fork or rebrand it and redistribute it as a competing product." — [README](https://github.com/memstechtips/Winhance)

**itsfatduck/optimizerDuck (README says GPL v3; the API reports NOASSERTION)**
- 42 tweaks in 7 categories, "each with a clear description and risk rating" (Safe / Moderate / Risky). It has vendor-specific GPU registry tweaks for AMD/NVIDIA/Intel ("power states, clock gating, display latency"), "Service host tuning based on your RAM" and a custom high-performance power plan. — [README](https://github.com/itsfatduck/optimizerDuck)
- **Undo model:** "Every change writes a revert file to a local folder" under `%LocalAppData%\optimizerDuck\Revert\`. There are "Four revert step types (Registry, Service, Scheduled Task, Shell) with JSON-persisted state". Revert works per tweak or for everything. A restore point is *suggested*, not enforced. — [README](https://github.com/itsfatduck/optimizerDuck)
- Has a single exe, 20 UI languages, a dashboard, startup manager, scheduled-task browser, disk cleanup, and an AppX remover with "risk badges (Safe, Caution, Unknown)". It is not code-signed and tells users "More info > Run anyway". Builds run through GitHub Actions. — [README](https://github.com/itsfatduck/optimizerDuck)
- On Windows Update: "Windows feature updates occasionally reset certain registry values and service configurations to defaults. Simply re-apply...". It also suggests that advanced users "temporarily disable automatic Windows Updates". — [README](https://github.com/itsfatduck/optimizerDuck)

**builtbybel/Bloatynosy "Origin" (MIT, C#/.NET 4.8, portable)**
- Three steps: Check (read-only), Review, Apply. A report lists what worked, what failed and what needs a restart. Results appear as a tree with "Available changes" and "Already applied". Selecting rows under "Already applied" switches the button to "Restore defaults". — [README](https://github.com/builtbybel/Bloatynosy)
- "A value is checked before it is written, and read back after. If the readback does not match, the setting counts as failed". — [README](https://github.com/builtbybel/Bloatynosy)
- Does not demand admin up front. It runs as the user, and the report names any setting Windows refused. It offers "Restart Windows Explorer now" in place of a reboot. — [README](https://github.com/builtbybel/Bloatynosy)
- All tweak data lives in `Data/WinRules.ini`: location, apply value, revert value, category and a default-tick flag. There is a plugin model. — [README](https://github.com/builtbybel/Bloatynosy)
- Honest about uninstalls: Win32 uninstallers are counted as "uninstallers started, never as apps removed". — [README](https://github.com/builtbybel/Bloatynosy)

**builtbybel/CrapFixer and FluentTweaker / FluentCleaner**
- CrapFixer flow is Analyze, then red = recommended and gray = already optimized, then Fix. F1 help per item does an online lookup. There is an "Online Log Analyzer" web page where users upload logs and share a link. — [CrapFixer README](https://github.com/builtbybel/CrapFixer)
- FluentTweaker (WinUI 3, no licence): "no fake turbo mode, no magic FPS promises... every tweak is inspectable, categorized and reversible". — [FluentTweaker README](https://github.com/builtbybel/FluentTweaker)
- FluentCleaner parses the community winapp2.ini cleaner signatures and does not reimplement each cleaner. It ships a WinUI 3 build (about 140 MB self-contained) and a Classic WinForms build (about 3.57 MB). It is on WinGet. The README warns of a fake look-alike site `fluentcleaner.org`. — [FluentCleaner README](https://github.com/builtbybel/FluentCleaner)

**undergroundwires/privacy.sexy (AGPL-3.0, web + desktop)**
- Generates scripts in the browser (the web version needs no compiled software) or in a desktop app. It is "Reversible. Revert if something feels wrong." It shows the code for every script and uses its own templating language. "Every script is independently executable". It has unit, integration and end-to-end tests plus SAST checks. — [README](https://github.com/undergroundwires/privacy.sexy)
- It tells users to re-apply "after each new release and major operating system updates", which concedes that OS updates revert tweaks. — [README](https://github.com/undergroundwires/privacy.sexy)

**Atlas-OS/Atlas (GPL-3.0) and ReviOS (CC-BY-SA-4.0)**
- Atlas now installs through AtlasManager.exe, which builds an Atlas ISO and then requires a reinstall of Windows. It lets users choose how Defender, SmartScreen, Windows Update, CPU mitigations and core isolation are set. RigOptimizer refuses to touch these. — [Atlas README](https://github.com/Atlas-OS/Atlas)
- Transparency: there is a binary inventory with source and licence for every bundled exe. The toggle and tweak catalogues are generated from definitions. "Check Atlas Health.cmd" reports what Atlas installed and "what has changed since, without changing anything". — [Atlas README](https://github.com/Atlas-OS/Atlas)
- State model: Atlas has 91 toggles. Each records its state under `HKLM\SOFTWARE\AtlasOS\Services\<Name>`, and "updates" replay recorded state. One-shot actions are marked "Records no state". Each toggle declares Restart = Recommend / Prompt / RestartExplorer / SignOut. — [toggles catalog](https://github.com/Atlas-OS/Atlas/blob/main/docs/catalog/toggles.md)
- Policy documents now advise restraint. "Atlas leaves most service and driver startup values at their Windows defaults... A generic startup override changes how Windows features behave, so it isn't a harmless performance tweak." The power toggle "never runs `powercfg /restoredefaultschemes`". "A blanket change can raise energy use and heat without a performance or latency benefit that holds on every PC." — [services policy](https://github.com/Atlas-OS/Atlas/blob/main/docs/services-startup-policy.md), [power-saving policy](https://github.com/Atlas-OS/Atlas/blob/main/docs/power-saving-policy.md)
- ReviOS is applied through AME Wizard and recommends starting from a fresh stock install. It lists supported builds (19044 through 26300) explicitly: "Any other build is not supported". — [playbook README](https://github.com/meetrevision/playbook)

**Evidence-oriented guides: valleyofdoom/PC-Tuning (GPL-3.0) and djdallmann/GamingPCSetup (MIT)**
- PC-Tuning repeats this in almost every section: "Do NOT blindly follow... Do benchmark the specified changes... changes could unintentionally degrade performance". Its benchmarking section exists "to objectively assess and eliminate the influence of potential placebo effects". — [PC-Tuning README](https://github.com/valleyofdoom/PC-Tuning)
- GamingPCSetup calls itself a "research and evidence based approach". It ships a PowerShell Desired State Configuration (DSC) "to help ensure your settings always stay the same and quickly verified with a simple command". — [GamingPCSetup README](https://github.com/djdallmann/GamingPCSetup)

**Script builders and unattended setup: winscript (GPL-3.0), UnattendedWinstall (MIT), WindowsMize (MIT), Flyoobe (MIT), tiny11builder (no licence)**
- winscript has debloat, privacy, performance, bulk app install and an autounattend.xml builder. It imports a config with `winscript.exe -i config.json`. It is on WinGet. "Free code signing provided by SignPath.io, certificate by SignPath Foundation". — [winscript README](https://github.com/flick9000/winscript)
- WindowsMize is "Fully non-interactive", with 34 script files built on 26 PowerShell modules. It installs apps through Winget and includes a RamDisk feature. — [WindowsMize README](https://github.com/agadiffe/WindowsMize)

**Process Lasso alternatives (per-game priority, affinity, CPU sets)**
- ThreadPilot (AGPL-3.0) supports CPU Sets, processor groups and more than 64 logical processors. It detects Intel hybrid CPUs through Windows `EfficiencyClass`, not hard-coded SKU lists. It has EcoQoS/efficiency mode, memory priority and persistent rules. Power plans switch when a chosen process starts or stops. It warns on High priority and blocks Realtime. Its own README admits: "Saved rules apply only while ThreadPilot is running" and "Game Boost is still unvalidated on real dual-CCD Ryzen and Intel hybrid CPUs". Builds are unsigned, and updates come through WinGet/Chocolatey. — [ThreadPilot README](https://github.com/PrimeBuild-pc/ThreadPilot)
- Game Optimizer by charlie754 (MIT, native C++) uses "CPU Sets only. `SetProcessDefaultCpuSets`, never `SetProcessAffinityMask`". Child processes are included and "Nothing global by default". It classifies the CPU from what Windows reports (hybrid, X3D asymmetric cache, symmetric multi-CCD, single cache) and grades how much each class benefits, from "High confidence" to "Very little". — [README](https://github.com/charlie754/Game-Optimizer-CPUs-Threads-Optimizer)
- Rein (MIT) offers three-word profiles (Game / Normal / Quiet) that revert automatically when the game closes. It has a core map, and a "Who stuttered?" view that matches frame-time spikes from present statistics against per-process CPU deltas. The README describes all of this in the future tense ("What Rein will do"), so it is a roadmap, not a shipped product. — [Rein README](https://github.com/LocustWrinkle/process-lasso-alternative)
- Other small entrants: Winderust (Rust, GPL-3.0, 25 stars), megglos/pinfold (Rust, MIT, persistent per-process affinity), fanti1/core-gui (Go, GPL-3.0, keeps CS2 off Core 0), and valleyofdoom/ReservedCpuSets and AutoGpuAffinity (GPL-3.0). — GitHub search API, query "process lasso alternative" / "user:valleyofdoom"

**Stutter Guard (GPL-3.0, C#). The closest philosophical competitor to RigOptimizer.**
- "Every tweak carries `Evidence` (Measured / Documented / Anecdotal) and a `Cost`. Anecdotal tweaks appear only in the `Everything` tier. Unclassified ones are not selectable at all." — [README](https://github.com/Kareem-Shabaka/stutter-guard)
- "Each write is journalled to disk *before* it happens, and `undo-all.ps1` is regenerated on every flush" so the user can undo "from Safe Mode, without this app". — [README](https://github.com/Kareem-Shabaka/stutter-guard)
- "Driver fingerprinting notices when an applied tweak was reset, names it on the Home screen, and re-applies it in one click - from the recorded factory value." — [README](https://github.com/Kareem-Shabaka/stutter-guard)
- It pins device interrupts to cores ranked by measured wake latency, and keeps the V-Cache CCD free of devices on dual-CCD X3D parts. It matches "known-bad drivers" against a catalogue using hardware ids. Its comparison table claims "Proves it helped: yes, per row", while optimiser suites are reversible only "rarely". — [README](https://github.com/Kareem-Shabaka/stutter-guard)

**Other tools**
- DDU (MIT) removes AMD/NVIDIA/Intel display drivers and Realtek/Sound Blaster audio drivers, including driver-store entries. It recommends Safe Mode and "Clean+restart". "Do a backup or a system restore point. (DDU make a lot of registry changes)." — [DDU README](https://github.com/Wagnard/display-drivers-uninstaller)
- ToX Free Utility (AGPL) is a funnel to a paid product: "The Free Utility is just a small fraction... unlock your PCs full potential at toxtweaks.com". It promises "Boost FPS". — [README](https://github.com/ToXTweaks/ToX-Free-Utility)

### Inferences
- The market has split three ways. The first is mass-market debloaters (winutil, Win11Debloat), which are popular, MIT-licensed, script-based and focused on privacy and declutter rather than gaming. The second is "custom OS" installers (Atlas, ReviOS, tiny11), which are deep and need a reinstall. The third is a small but growing set of evidence- and measurement-first gaming tools (Stutter Guard, PC-Tuning, GamingPCSetup, charlie754, ThreadPilot). RigOptimizer belongs in the third group but is the only polished GUI there that combines a Checks tab with a PresentMon benchmark. That is its main point of difference.
- Stutter Guard already does three things RigOptimizer markets as differentiators: evidence labels, revert detection and journalled undo. Two of its additions are stronger than what RigOptimizer describes: an undo script that runs without the app, and refusing any tweak that has no evidence class. It is GPL-3.0, so RigOptimizer can learn from it but cannot copy its code.
- Search results for "windows optimizer gaming created:>2024-06-01" surfaced several 2026 repos with "HTML" as the language and SEO-style names, such as "frametweak-windows-optimizer", "roblox-fps-lift-guide" and "bloxlite-boost-core". These look like lure repos, not real tools. That is my inference from metadata only; I did not open them. Combined with FluentCleaner's fake-site warning, it shows that impersonation and malware lures are a live problem in this category.

### Gaps
- I could not read the AUTOMATION.md/CONFS.md details for hellzerg, the Win11Debloat wiki ("Reverting Changes", "Command-line Interface"), or the winutil docs pages on export/import. Only the README-level claims are confirmed. The scraper ran out of credits and GitHub HTML pages returned 403.
- I found no current open-source clone of O&O ShutUp10 beyond privacy.sexy, xd-AntiSpy (stale since 2024) and privatezilla (stale since 2023).
- BleachBit's README was not reviewed, beyond its metadata.

## 2. Recurring features across tools that RigOptimizer lacks

### Takeaway
Seven features recur in most of the leading tools and are absent from RigOptimizer's described feature set:
1. Config or profile export/import.
2. A CLI or silent mode.
3. Named presets.
4. App installs through winget.
5. Localisation.
6. Distribution through package managers (winget/Scoop/Chocolatey).
7. Unattended or ISO building.

The patterns with the highest value and best fit for RigOptimizer's "careful" brand are smaller:
- read-back verification after each write;
- an "already applied" state view;
- an undo script that runs without the app;
- an Explorer restart in place of a reboot;
- per-game CPU Sets / priority rules that revert when the game closes;
- an opt-in scheduled re-check.

### Cited findings
- **Config export/import and profiles:**
  - Win11Debloat: "export & import your preferred settings" and LastUsedSettings.json — [Win11Debloat](https://github.com/Raphire/Win11Debloat).
  - Winhance config files — [Winhance](https://github.com/memstechtips/Winhance).
  - winscript `-i config.json` — [winscript](https://github.com/flick9000/winscript).
  - hellzerg template files — [optimizer](https://github.com/hellzerg/optimizer).
  - winutil `preset.json` — [winutil](https://github.com/ChrisTitusTech/winutil).
  - Sophia, where the edited `Sophia.ps1` *is* the profile — [Sophia](https://github.com/farag2/Sophia-Script-for-Windows).
- **CLI / silent mode:**
  - Win11Debloat CLI parameters — [Win11Debloat](https://github.com/Raphire/Win11Debloat).
  - `Sophia -Functions` with Tab completion — [Sophia](https://github.com/farag2/Sophia-Script-for-Windows).
  - winutil `-Preset` — [winutil](https://github.com/ChrisTitusTech/winutil).
  - hellzerg "silent runs using a template file" — [optimizer](https://github.com/hellzerg/optimizer).
- **App installs through winget:**
  - winutil ("Install Programs") — [winutil](https://github.com/ChrisTitusTech/winutil).
  - Winhance through the WinGet COM API — [Winhance](https://github.com/memstechtips/Winhance).
  - winscript — [winscript](https://github.com/flick9000/winscript).
  - WindowsMize — [WindowsMize](https://github.com/agadiffe/WindowsMize).
  - hellzerg's own download feed — [FEED.md](https://github.com/hellzerg/optimizer/blob/master/FEED.md).
- **Localisation:**
  - hellzerg: 24 languages — [optimizer](https://github.com/hellzerg/optimizer).
  - optimizerDuck: 20 languages, with named community translators — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck).
  - Win11Debloat: translations plus a CI check for missing keys — [Win11Debloat](https://github.com/Raphire/Win11Debloat).
  - ThreadPilot: 7 languages — [ThreadPilot](https://github.com/PrimeBuild-pc/ThreadPilot).
  - Sophia: README in 4 languages — [Sophia](https://github.com/farag2/Sophia-Script-for-Windows).
- **Package-manager distribution:**
  - Sophia on Scoop, Chocolatey and WinGet — [Sophia](https://github.com/farag2/Sophia-Script-for-Windows).
  - FluentCleaner, with `winget upgrade` used as the updater — [FluentCleaner](https://github.com/builtbybel/FluentCleaner).
  - winscript — [winscript](https://github.com/flick9000/winscript).
  - ThreadPilot — [ThreadPilot](https://github.com/PrimeBuild-pc/ThreadPilot).
- **Unattended / ISO:**
  - Winhance autounattend.xml + WIMUtil — [Winhance](https://github.com/memstechtips/Winhance).
  - winscript autounattend — [winscript](https://github.com/flick9000/winscript).
  - UnattendedWinstall — [repo](https://github.com/memstechtips/UnattendedWinstall).
  - Atlas Manager ISO — [Atlas](https://github.com/Atlas-OS/Atlas).
  - ReviOS ISO injection — [playbook](https://github.com/meetrevision/playbook).
  - Win11Debloat Sysprep / Default-user mode — [Win11Debloat](https://github.com/Raphire/Win11Debloat).
- **Portable mode:**
  - Bloatynosy is portable ("extract it somewhere you can write to") — [Bloatynosy](https://github.com/builtbybel/Bloatynosy).
  - Winhance offers a portable option — [Winhance](https://github.com/memstechtips/Winhance).
  - optimizerDuck and Stutter Guard are single exes — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck), [Stutter Guard](https://github.com/Kareem-Shabaka/stutter-guard).
  - RigOptimizer is already a single exe; whether it needs a separate "portable" claim depends on where it stores its backups.
- **Read-back verification:**
  - Bloatynosy reads each value back after writing; "If the readback does not match, the setting counts as failed" — [Bloatynosy](https://github.com/builtbybel/Bloatynosy).
  - Win11Debloat checks real install state after app removal and does not trust winget's exit status — [Win11Debloat](https://github.com/Raphire/Win11Debloat).
- **"Already applied" / analyse-first views:**
  - Bloatynosy tree with "Available changes" and "Already applied" — [Bloatynosy](https://github.com/builtbybel/Bloatynosy).
  - CrapFixer red/gray Analyze view — [CrapFixer](https://github.com/builtbybel/CrapFixer).
- **Showing the exact change:**
  - Bloatynosy "Show details" with registry path and value — [Bloatynosy](https://github.com/builtbybel/Bloatynosy).
  - privacy.sexy shows the code — [privacy.sexy](https://github.com/undergroundwires/privacy.sexy).
  - Sophia policies are visible in gpedit.msc — [Sophia](https://github.com/farag2/Sophia-Script-for-Windows).
- **Undo that runs without the app:** Stutter Guard's `undo-all.ps1`, runnable from Safe Mode — [Stutter Guard](https://github.com/Kareem-Shabaka/stutter-guard).
- **Restarting Explorer in place of a reboot:**
  - Bloatynosy "Restart Windows Explorer now" — [Bloatynosy](https://github.com/builtbybel/Bloatynosy).
  - Atlas `RestartExplorer` and `SignOut` restart classes — [Atlas toggles](https://github.com/Atlas-OS/Atlas/blob/main/docs/catalog/toggles.md).
- **Health report:** Atlas "Check Atlas Health.cmd" shows what changed since install, read-only — [Atlas](https://github.com/Atlas-OS/Atlas).
- **Re-apply after updates or on a schedule:**
  - Stutter Guard: one-click re-apply after detection, plus an optional scheduled task — [Stutter Guard](https://github.com/Kareem-Shabaka/stutter-guard).
  - GamingPCSetup PowerShell DSC — [GamingPCSetup](https://github.com/djdallmann/GamingPCSetup).
  - Sophia's scheduled cleanup tasks with toast notifications — [Sophia](https://github.com/farag2/Sophia-Script-for-Windows).
  - Atlas replays recorded toggle state on update — [Atlas toggles](https://github.com/Atlas-OS/Atlas/blob/main/docs/catalog/toggles.md).
- **Per-game process rules:** described under "Process Lasso alternatives" in section 1 — [ThreadPilot](https://github.com/PrimeBuild-pc/ThreadPilot), [Game Optimizer](https://github.com/charlie754/Game-Optimizer-CPUs-Threads-Optimizer), [Rein](https://github.com/LocustWrinkle/process-lasso-alternative).
- **Power plan that switches on game launch and close:** ThreadPilot process-triggered power-plan rules — [ThreadPilot](https://github.com/PrimeBuild-pc/ThreadPilot).
- **Driver cleanup:** DDU (MIT) — [DDU](https://github.com/Wagnard/display-drivers-uninstaller).
- **Known-bad driver catalogue:** Stutter Guard matches installed driver versions against regressions by hardware ID — [Stutter Guard](https://github.com/Kareem-Shabaka/stutter-guard).
- **Community cleaner definitions:** FluentCleaner's winapp2.ini parser — [FluentCleaner](https://github.com/builtbybel/FluentCleaner).
- **Data-driven tweak definitions with generated docs:**
  - winutil `tweaks.json` (with `OriginalValue`, `UndoScript` and `link`) — [tweaks.json](https://github.com/ChrisTitusTech/winutil/blob/main/config/tweaks.json).
  - Bloatynosy `WinRules.ini` — [Bloatynosy](https://github.com/builtbybel/Bloatynosy).
  - Atlas toggle catalogue generated from a definition schema — [Atlas toggles](https://github.com/Atlas-OS/Atlas/blob/main/docs/catalog/toggles.md).
  - privacy.sexy templating language — [privacy.sexy](https://github.com/undergroundwires/privacy.sexy).
- **Log sharing for support:** CrapFixer's Online Log Analyzer — [CrapFixer](https://github.com/builtbybel/CrapFixer).
- **Apply to another user / Default profile:** Win11Debloat — [Win11Debloat](https://github.com/Raphire/Win11Debloat).
- **Least-privilege start:** Bloatynosy runs without admin and reports what Windows refused — [Bloatynosy](https://github.com/builtbybel/Bloatynosy).
- **Free OSS code signing:** winscript uses SignPath Foundation — [winscript](https://github.com/flick9000/winscript). Sophia publishes a code-signing policy — [Sophia](https://github.com/farag2/Sophia-Script-for-Windows).

### Inferences: priority list for RigOptimizer, in my judgement
1. **Profile export/import (JSON) and a CLI apply/verify/undo mode.** These are the most universal gap. They also fit the existing per-run backup model, because a profile is just a list of tweak IDs and parameters. Adding a `--dry-run` that prints planned changes would match privacy.sexy's "see the code" and Bloatynosy's "Show details".
2. **Read-back verification and an "already applied" view per tweak.** This is cheap to build and strengthens the "notices settings Windows changed back" feature, because the same reader serves both.
3. **An undo script that works without the app**, for example a generated .reg/.ps1 next to each backup, runnable from Safe Mode. This matters most because RigOptimizer is closed source and unsigned. Users who cannot audit the exe can audit the undo script.
4. **Per-game CPU Sets / priority / power-plan rules that revert when the game closes.** This is the main gaming feature the debloaters lack and Process Lasso alternatives provide. charlie754's "grade the benefit by CPU class" pattern fits the evidence labels well: high for X3D and hybrid CPUs, very little for single-CCD CPUs.
5. **Localisation, with a missing-key CI report** (the Win11Debloat pattern).
6. **winget distribution** of RigOptimizer itself. The winget publishing path should be checked, because RigOptimizer is unsigned.
7. **Offer, do not bundle:** app installs through winget, DDU-style cleanup (link to DDU rather than reimplementing it), and unattended/ISO building. These are popular, but they sit outside a gaming-optimizer's core and widen the attack surface.

### Gaps
- I could not confirm whether any tool has a true dry-run that prints a diff of planned registry changes. privacy.sexy shows the script, and Bloatynosy's Check step is read-only, but I found no "plan" diff. This is a gap RigOptimizer could fill.
- I found no evidence that RigOptimizer's documented features include profiles or CLI. This analysis assumes they are absent, based on the product context I was given.

## 3. Harmful or controversial tweaks that RigOptimizer should NOT copy

### Takeaway
The recurring harmful classes are:
- blanket service changes ("set services to Manual/Disabled");
- removing Store, Edge or Xbox components, which breaks sign-in, Store and Game Pass;
- disabling Windows Update or driver updates;
- custom "Ultimate/high-performance" power plans and disabling idle states;
- disabling IPv6 or Teredo, which breaks some game networking;
- HPET and timer-resolution folklore;
- disabling security mitigations, TPM or Secure Boot;
- disabling reserved storage;
- ISO-level removal (MicroWin, tiny11) that breaks servicing.

Even the tools that offer these now label them "CAUTION" or write policies that advise restraint.

### Cited findings
- **Blanket service changes.**
  - winutil issue #3876, "set service to manual broken?" (58 comments), shows users treating the *count of running services* as the goal ("could drop to the 60s... now only drops to 98-99"). — [winutil #3876](https://github.com/ChrisTitusTech/winutil/issues/3876)
  - Atlas's own policy says: "A generic startup override changes how Windows features behave, so it isn't a harmless performance tweak". — [Atlas services policy](https://github.com/Atlas-OS/Atlas/blob/main/docs/services-startup-policy.md)
  - Despite this, optimizerDuck advertises "fine-tune startup types for 200+ Windows services". — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck)
- **Custom performance power plans.**
  - winutil issue #4535, "Ultimate Performance Profile forces CPU to run at full utilization" — [winutil #4535](https://github.com/ChrisTitusTech/winutil/issues/4535).
  - winutil labels the category "Performance Plans - NOT FOR LAPTOPS" — [tweaks.json](https://github.com/ChrisTitusTech/winutil/blob/main/config/tweaks.json).
  - optimizerDuck FAQ: Task Manager shows 100% CPU after applying its power plan (#29) — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck).
  - optimizerDuck issue #40: a user reports the CPU dropping to 1.76 GHz from 3.56 GHz and lag after enabling "everything" — [optimizerDuck #40](https://github.com/itsfatduck/optimizerDuck/issues/40).
  - Atlas: "A blanket change can raise energy use and heat without a performance or latency benefit that holds on every PC" — [Atlas power policy](https://github.com/Atlas-OS/Atlas/blob/main/docs/power-saving-policy.md).
  - PC-Tuning gives a command to disable CPU idle states but wraps it in a benchmark-it-yourself caution — [PC-Tuning](https://github.com/valleyofdoom/PC-Tuning).
- **Timer resolution and HPET folklore.**
  - PC-Tuning: "The implementation of timer resolution changed in Windows 10 2004+ such that the calling process raising the resolution does not affect the system on a global level". Global timer-resolution "boosters" therefore rest on a pre-2004 model. — [PC-Tuning §11.50](https://github.com/valleyofdoom/PC-Tuning)
  - hellzerg/optimizer still lists "Advanced tweaks like disabling HPET" — [optimizer README](https://github.com/hellzerg/optimizer).
- **Security features.**
  - PC-Tuning warns that disabling Spectre/Meltdown mitigations, TPM or Secure Boot "may negatively impact security". It notes "a minority of anticheats (Vanguard, FACEIT) require features such as Memory Integrity (HVCI) and/or Kernel DMA Protection", and that "Vanguard, FACEIT, THE FINALS require Secure Boot" — [PC-Tuning](https://github.com/valleyofdoom/PC-Tuning).
  - Atlas exposes Defender, Windows Update, CPU mitigations and core isolation as user choices — [Atlas](https://github.com/Atlas-OS/Atlas).
  - Win11Debloat offers "Disable BitLocker automatic device encryption" and "Disable driver updates through Windows Update" — [Win11Debloat](https://github.com/Raphire/Win11Debloat).
  - RigOptimizer's refusal to touch these is supported by the evidence.
- **Networking.**
  - winutil's own description of "Teredo - Disable" says it "may cause problems with some games". It also offers "IPv6 - Disable", both under "Advanced Tweaks - CAUTION" — [tweaks.json](https://github.com/ChrisTitusTech/winutil/blob/main/config/tweaks.json).
  - hellzerg issue #173: "My VPN does not work anymore and I think it is because of Optimizer: how do i remove it?" — [optimizer #173](https://github.com/hellzerg/optimizer/issues/173).
- **Edge removal by trickery.** winutil "Microsoft Edge - Remove" works by "creating dummy MicrosoftEdge.exe file in the legacy Edge folder. This tricks Windows into unlocking the official Edge uninstaller". — [tweaks.json](https://github.com/ChrisTitusTech/winutil/blob/main/config/tweaks.json)
- **Reserved storage.** winutil's own description advises: "Re-enable before major Windows feature updates to avoid install..." [failures]. The tweak sets up a future update failure. — [tweaks.json](https://github.com/ChrisTitusTech/winutil/blob/main/config/tweaks.json)
- **Stripping Store, Xbox and accounts.**
  - Win11Debloat issue #537: "After running Win11Debloat, my friend can't sign into their Microsoft account or Xbox" (22 comments) — [Win11Debloat #537](https://github.com/Raphire/Win11Debloat/issues/537).
  - Atlas issue #1556: Store installs failing (139 comments) — [Atlas #1556](https://github.com/Atlas-OS/Atlas/issues/1556).
  - Atlas issues #1178 "Roblox doesn't open" and #605 Asphalt 9 closing after 4-5 seconds — [Atlas #1178](https://github.com/Atlas-OS/Atlas/issues/1178), [Atlas #605](https://github.com/Atlas-OS/Atlas/issues/605).
  - Atlas issue #730 asked Atlas not to bundle the ProcessHacker kernel driver `kprocesshacker.sys` — [Atlas #730](https://github.com/Atlas-OS/Atlas/issues/730). Kernel drivers like this are a classic anti-cheat flag; that last point is my inference.
- **ISO stripping.** winutil MicroWin led to "Windows Update not working again" (#3214) and "MICROWIN on clean .iso 25H2 breaks... updates" (#3651). — [winutil #3214](https://github.com/ChrisTitusTech/winutil/issues/3214), [winutil #3651](https://github.com/ChrisTitusTech/winutil/issues/3651)
- **Blanket UWP removal.** Sophia issue #141: "Running the script a second time results in all UWP apps to be removed". — [Sophia #141](https://github.com/farag2/Sophia-Script-for-Windows/issues/141)
- **"Stop automatic Windows updates".** This is in hellzerg's headline feature list — [optimizer](https://github.com/hellzerg/optimizer). optimizerDuck suggests that advanced users "temporarily disable automatic Windows Updates" — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck).
- **GPU vendor registry tweaks** ("power states, clock gating"). optimizerDuck ships them — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck). I found no measured evidence for them in the sources I read.

### Inferences
- Do not copy: service-count reduction, any "disable updates or driver updates" switch, Edge/Store/Xbox removal, disabling IPv6 or Teredo, global timer-resolution or HPET toggles, disabling idle states or the "Ultimate Performance" plan on laptops, disabling reserved storage, and undocumented GPU driver keys.
- RigOptimizer could, however, *detect* these in the Checks tab or its repair feature. For example, if Teredo or IPv6 is disabled and the user plays Xbox titles, it can flag it. If reserved storage is off before a feature update, it can warn. If a high-performance plan is active on a laptop, it can say so. This turns other tools' harm into RigOptimizer's "repairs harmful settings" feature, backed by these issue threads.

### Gaps
- I could not search issues specifically about HPET or bcdedit `useplatformclock`. The query returned 0 hits in winutil, hellzerg and Atlas, so I found no GitHub-issue evidence for or against it there.
- I found no measured, controlled study in these repos of NetworkThrottlingIndex, SystemResponsiveness or Win32PrioritySeparation. A cross-repo issue search returned unrelated audio and DAW projects.

## 4. What users complain about most in these projects' issues, and the lessons for RigOptimizer

### Takeaway
The dominant complaints fall into five groups:
1. Windows features silently broken (Start search, sign-in, Store, clipboard, snap, VPN, OneDrive) with no clear way back.
2. Windows Update both breaking and reverting tweaks.
3. Antivirus false positives on PowerShell `irm | iex` delivery and on unsigned exes.
4. Changes that outlive a repair install, usually Group Policy keys.
5. Winget install failures.

These map directly onto RigOptimizer's existing strengths (verified restore point, per-setting undo, revert detection). They also point to two weaknesses: it is unsigned, and it is a closed-source binary.

### Cited findings
- **Broken features and hard reverts:**
  - Win11Debloat #361, Start-menu search broken (39 comments) — [link](https://github.com/Raphire/Win11Debloat/issues/361).
  - Win11Debloat #426, copy-paste stopped working — [link](https://github.com/Raphire/Win11Debloat/issues/426).
  - Win11Debloat #78, Realtek audio not detecting headphones — [link](https://github.com/Raphire/Win11Debloat/issues/78).
  - Win11Debloat #205, fullscreen flicker — [link](https://github.com/Raphire/Win11Debloat/issues/205).
  - hellzerg #223, "Version 13.9 breaks snap assist" — [link](https://github.com/hellzerg/optimizer/issues/223).
  - hellzerg #105, "OneDrive not working any more + All files are gone" — [link](https://github.com/hellzerg/optimizer/issues/105).
  - winutil #4175, "OneDrive does not work" — [link](https://github.com/ChrisTitusTech/winutil/issues/4175).
  - Atlas #1076, "PATH variable is overwritten" — [link](https://github.com/Atlas-OS/Atlas/issues/1076).
  - Atlas #1096, Automatic Maintenance tasks don't run — [link](https://github.com/Atlas-OS/Atlas/issues/1096).
- **Changes that survive a repair install.** hellzerg #596, still open, title "WARNING: Unwanted System Modifications & Possible Malware": "even after doing the repair, replacing the whole windows... your modifications are still there... explain how to revert the changes your software makes, especially that policy bs!" — [hellzerg #596](https://github.com/hellzerg/optimizer/issues/596)
- **Windows Update breaking a tweak's revert path.** winutil #4687: "After W11 KB5094126 we cant revert to Old Start Menu" (23 comments). — [winutil #4687](https://github.com/ChrisTitusTech/winutil/issues/4687)
- **Windows Update reverting tweaks:**
  - optimizerDuck tells users to re-apply after feature updates — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck).
  - privacy.sexy tells users to re-apply after major OS updates — [privacy.sexy](https://github.com/undergroundwires/privacy.sexy).
  - Stutter Guard detects resets and re-applies them — [Stutter Guard](https://github.com/Kareem-Shabaka/stutter-guard).
- **Antivirus false positives:**
  - winutil #2907: BitDefender blocked PowerShell ("Heur.BZC.ZFV.Boxter") while it applied WPFTweaksBlockAdobeNet — [winutil #2907](https://github.com/ChrisTitusTech/winutil/issues/2907).
  - winutil #1742: "This script contains malicious content and has been blocked by your antivirus software" (29 comments) — [winutil #1742](https://github.com/ChrisTitusTech/winutil/issues/1742).
  - hellzerg #519 "detected as virus and trojan" and #629 "why ya making malware?" — [#519](https://github.com/hellzerg/optimizer/issues/519), [#629](https://github.com/hellzerg/optimizer/issues/629).
  - Sophia #605: does not work with Kaspersky Standard installed (34 comments) — [Sophia #605](https://github.com/farag2/Sophia-Script-for-Windows/issues/605).
  - The API search "virus OR defender OR false positive OR trojan" matched 111 winutil issues and 72 hellzerg issues. This is a keyword count and includes noise. — GitHub issue-search API
- **Unsigned binaries.** optimizerDuck, ThreadPilot and others tell users to click "Run anyway" past SmartScreen — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck), [ThreadPilot](https://github.com/PrimeBuild-pc/ThreadPilot). winscript fixed this with SignPath Foundation's free OSS signing — [winscript](https://github.com/flick9000/winscript).
- **Winget failures.** winutil #1571 "Winget failed to install" (21 comments), #2986, and #1586 "Cannot install any packages" (32 comments). — [#1571](https://github.com/ChrisTitusTech/winutil/issues/1571), [#1586](https://github.com/ChrisTitusTech/winutil/issues/1586)
- **Delivery-channel outages and impersonation.** winutil #4097 "PS Script Down(?)" (34 comments) — [winutil #4097](https://github.com/ChrisTitusTech/winutil/issues/4097). FluentCleaner warns about a fake site — [FluentCleaner](https://github.com/builtbybel/FluentCleaner).
- **Regional and encoding bugs.** winutil #4459 "CTT Power Plan cant work in FR" — [link](https://github.com/ChrisTitusTech/winutil/issues/4459). optimizerDuck #3 bad encoding and #52 a parse error ("Expected an ANSII digit") — [#3](https://github.com/itsfatduck/optimizerDuck/issues/3), [#52](https://github.com/itsfatduck/optimizerDuck/issues/52).
- **Registry permission denied on Windows 11.** optimizerDuck #10 — [link](https://github.com/itsfatduck/optimizerDuck/issues/10).
- **Users asking for update checks.** optimizerDuck #41 asks for automatic update checking — [link](https://github.com/itsfatduck/optimizerDuck/issues/41).

### Inferences: lessons for RigOptimizer
- **Undo must survive the app and a repair install.** Policy keys under `HKLM\SOFTWARE\Policies` persist through an in-place repair, which is why hellzerg #596 exists. RigOptimizer should list every policy key it sets, and its undo must remove each key, not merely flip its value. An exported undo script (the Stutter Guard pattern) addresses the "closed source, how do I get out?" fear.
- **Detecting Windows Update reverts is a confirmed pain point.** RigOptimizer already does it. The gap is the *inverse* case shown by winutil #4687: a Windows update makes a tweak, or its revert, impossible. RigOptimizer's revert-detector should tell apart "Windows reset this" from "Windows removed the ability to set this", and retire tweaks per build. ReviOS's explicit list of supported builds is a model for that.
- **Delivery matters for antivirus.** Most AV complaints target PowerShell-from-the-internet (`irm | iex`) and AMSI heuristics. A compiled exe avoids AMSI script scanning but runs into SmartScreen reputation instead. Code signing is the fix that closes both, since unsigned builds carry the SmartScreen "Run anyway" warning every tool above reports. SignPath Foundation's free programme is for open-source projects, so a closed-source RigOptimizer would likely need a paid OV/EV certificate or Azure Trusted Signing. That eligibility point is my inference and is unverified.
- **Locale-proof everything.** Power-plan GUIDs, not localised names (the FR bug). Make registry parsing culture-invariant (the encoding and parse bugs).
- **Report failures honestly.** Bloatynosy's "uninstallers started, never apps removed" and its read-back checks are the antidote to "it said done, but nothing changed".

### Gaps
- I only read issue titles and opening text, not full threads, so maintainer resolutions are not captured.
- I found no reliable aggregate data on breakage after Windows updates, such as the share of issues per release. The counts above come from keyword searches and are noisy.

## 5. Licences: what can be borrowed and what can only be learned from

### Takeaway
MIT projects can have code reused in closed-source RigOptimizer, provided the copyright notice and licence text ship with it. Among them are winutil, Win11Debloat, Sophia, Bloatynosy, CrapFixer, FluentCleaner, Flyoobe, GamingPCSetup, DDU, UnattendedWinstall, WindowsMize, charlie754 Game Optimizer and Rein.

GPL-3.0 and AGPL-3.0 projects cannot have their code copied into a closed-source product. Ideas and documented facts can still be reimplemented independently. GPL-3.0 covers hellzerg, Atlas, PC-Tuning and the valleyofdoom tools, BleachBit, winscript, Stutter Guard and probably optimizerDuck. AGPL-3.0 covers privacy.sexy, ThreadPilot and ToX.

Winhance (PolyForm Shield) is explicitly off-limits for a competing product. Repos with no licence (tiny11builder, FluentTweaker) are all-rights-reserved. ReviOS is CC-BY-SA-4.0, which is share-alike.

### Cited findings
- MIT (API): winutil, Win11Debloat, Sophia, Bloatynosy, FluentCleaner, CrapFixer, Flyoobe, xd-AntiSpy, privatezilla, ThisIsWin11, GamingPCSetup, DDU, UnattendedWinstall, LeDragoX, Sycnex, WindowsMize, charlie754 Game Optimizer, LocustWrinkle/Rein and megglos/pinfold. — GitHub search API (section 1 table)
- GPL-3.0 (API): hellzerg/optimizer, Atlas, valleyofdoom/PC-Tuning, TimerResolution, AutoGpuAffinity, ReservedCpuSets, BleachBit, winscript, Stutter Guard and Winderust. — GitHub search API. winscript's README confirms "GPL v3" — [winscript](https://github.com/flick9000/winscript).
- optimizerDuck: the API reports NOASSERTION, but the README says "fully open-source (GPL v3)". — [optimizerDuck](https://github.com/itsfatduck/optimizerDuck)
- AGPL-3.0 (API): privacy.sexy, ThreadPilot and ToX Free Utility. ThreadPilot's README confirms "Open source (AGPL-3.0)". — [ThreadPilot](https://github.com/PrimeBuild-pc/ThreadPilot)
- PolyForm Shield 1.0.0: Winhance, "You just can't fork or rebrand it and redistribute it as a competing product". — [Winhance](https://github.com/memstechtips/Winhance)
- CC-BY-SA-4.0: the ReviOS playbook. — [playbook](https://github.com/meetrevision/playbook)
- No licence detected: tiny11builder and FluentTweaker. — GitHub search API
- NOASSERTION: W4RH4WK/Debloat-Windows-10 (archived). — GitHub search API
- GamingPCSetup asks: "If you do use this or redistribute this in any way, please give due credit". — [GamingPCSetup](https://github.com/djdallmann/GamingPCSetup)

### Inferences
- **The most valuable MIT-licensed data assets** are:
  - winutil's `tweaks.json` (registry paths with `OriginalValue`, service `OriginalType`, descriptions and doc links). It works as a cross-reference of Windows-default values for RigOptimizer's "repair harmful settings left by other tools" feature.
  - Win11Debloat's `Regfiles` (apply and undo .reg pairs).
  - Bloatynosy's `WinRules.ini` (apply value, revert value).
  - Sophia's "restore default" functions.
  RigOptimizer can use all of these to recognise settings that other tools changed, and to restore them, with attribution in a THIRD-PARTY-NOTICES file.
- **GPL and AGPL projects to learn from, not copy:**
  - Stutter Guard (evidence tiers, journal-first writes, driver fingerprinting).
  - ThreadPilot (CPU Sets, EcoQoS rules).
  - privacy.sexy (script transparency and testing).
  - PC-Tuning (its benchmarking discipline).
  - Atlas's policy documents: reading them is fine, copying their text or code is not.
  Registry paths and values are facts, so they are generally not copyrightable, but copied code or prose would be. Get a legal check before relying on this distinction.
- **Third-party data licences.** winapp2.ini (used by FluentCleaner) has its own upstream licence, which I did not verify. Check it before adopting the format or its data.

### Gaps
- I did not open the LICENSE files to check exact texts, for example whether optimizerDuck's LICENSE file is really GPL-3.0 given the NOASSERTION result. I also did not check W4RH4WK's actual licence.
- I did not establish the winapp2.ini licence or the SignPath Foundation eligibility rules.
