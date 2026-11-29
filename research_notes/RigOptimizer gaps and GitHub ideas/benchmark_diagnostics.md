# Open-source benchmarking, frame-time, sensor and diagnostics projects for RigOptimizer (as of 29 Nov 2026)

Scope note: repo metadata (licence, last push, stars) was read from the GitHub repository API via Firecrawl's GitHub provider on 2026-11-29 unless stated otherwise; licence texts were read from raw.githubusercontent.com. "Last push" means the default-branch push timestamp on that date. Licence notes are a research summary, not legal advice.

## 1. PresentMon after 2.6 and how frame-time tools present results

### Takeaway
RigOptimizer's bundled PresentMon 2.6.0 is the **current** release: no newer tag exists as of 29 Nov 2026. The biggest unused value is in the 2.x **service/API**, not the console exe. 2.6 adds GPU telemetry through ADL, NVAPI/NVML, IGCL and WMI, optional CPU temperature, D3D12 PSO (shader) compilation metrics that explain stutter, frame-type and frame-generation tracking, Animation Error, PC Latency and click-to-photon. CapFrameX (MIT, very active) is the best open reference for how to present results: percentiles, 0.1% lows, stutter, variance and side-by-side comparisons.

### Cited Findings
**PresentMon repo status**
- GameTechDev/PresentMon is MIT-licensed, C++, about 2,715 stars, last push 2026-11-23, not archived — [GitHub repo](https://github.com/GameTechDev/PresentMon)
- The latest release is v2.6.0 (2026-09-21). The earlier releases were v2.5.1 (2026-06-29), v2.5.0 (pulled), v2.4.1 (2026-01-16), v2.4.0 (2025-11-11) and v2.3.1 (2025-06-10) — [PresentMon releases](https://github.com/GameTechDev/PresentMon/releases)
- Conflict: one web-search summary called v2.5.1 "Intel's current release". The releases page shows v2.6.0 as newer, so that summary is stale — [PresentMon releases](https://github.com/GameTechDev/PresentMon/releases)

**v2.6.0 (Sept 2026) features relevant to RigOptimizer** — all from [PresentMon releases](https://github.com/GameTechDev/PresentMon/releases)
- **PSO compilation metrics:** tracks D3D12 pipeline-state-object compilation via ETW (count, duration, busy %) and attributes it to frames in the frame/CSV capture.
- **OS DDI flip events:** per-flip timestamps and completed/dropped flip reporting. The CSV gains source ID and layer ID for multi-plane and multi-display analysis, plus extra display metadata.
- **Telemetry architecture:** fine-grained per-metric providers. "ADL, NVAPI/NVML, IGCL, and WMI paths emit the dynamic caps/polling model directly".
- **CPU temperature:** optional "UCI socwatch" integration in the service, for CPU temperature "where MSR-style access is restricted".
- **Metric availability feedback:** reports why a metric is unavailable (unsupported on the device, missing from the source API, or unsupported by this build). `presentmon-cli dump-caps` dumps this to CSV.
- **"Game Experience" preset:** an overlay preset for metrics that correlate with perceived motion and animation quality.
- **Service CPU use:** cut by 78% under load. Idle CPU fell from 0.003% to 0.000%.
- **Removals:** the experimental Flash Injector (click-flash DLL injection) was removed.

**v2.5.x (2026)** — from [PresentMon releases](https://github.com/GameTechDev/PresentMon/releases)
- Rewrote the middleware and IPC with a "Unified Metrics Calculator", so the console app and the API share the same calculation code.
- Added multi-device queries. Telemetry can now be polled without a target process (PID 0).
- "Anticheat Mitigation": ETW session changes "enable PresentMon to gather data from certain titles that otherwise block ETW trace gathering".
- Bug fixes: "Fixed percentile calculation algorithm (e.g. 99% was effectively reporting MAX instead)", and 2.5.1 "Fixed percentile ordering for fps".
- The v2.5.0 binary was withdrawn because "the shared service component had caused a compatibility conflict with one of our downstream customers".

**v2.4.x / v2.3.x** — from [PresentMon releases](https://github.com/GameTechDev/PresentMon/releases)
- v2.4.0 (Nov 2025) added MsBetweenSimulationStart and MsPCLatency as BETA, a headless CLI client for .csv captures, and a CLI to list available stats, metrics and devices.
- v2.3.1 (Jun 2025) added three FPS indicators: FPS-Presents, FPS-Display and FPS-App, "especially in scenarios involving frame generation".
- v2.3.1 also re-engineered PresentMon "to be run without Administrator privileges", and deploys PresentMonAPI.dll side-by-side with the service behind a loader DLL.
- An earlier 2.x release added frame-generation tracking for Intel XeSS XeFG and AMD Fluid Motion Frames: "Displayed FPS" counts both app and generated frames, and a `FrameType` metric marks which is which.
- Intel XeLL support added an "Instrumented Latency" metric based on driver markers.

**Metric definitions** — from the [PresentMon capture-application README](https://raw.githubusercontent.com/GameTechDev/PresentMon/main/README-CaptureApplication.md)
- GPUBusy: "How long the GPU spent working on this frame".
- MsAnimationError: "The difference between the previous frame's CPU delta and display delta".
- FrameType: "rendered by the application or interpolated by a driver/SDK".
- MsClickToPhotonLatency and MsAllInputToPhotonLatency.
- InstrumentedLatency.
- MsPCLatency: "Time between PC receiving input and frame being sent to the display".

**Known issue**
- With PC Latency tracking enabled, gamepad input can cause frame-time inconsistency while PresentMon runs. The issue proposes caching the PCL event-type decode — [Issue #570](https://github.com/GameTechDev/PresentMon/issues/570)

**Animation error context**
- Gamers Nexus and Intel's Tom Petersen describe animation (simulation-time) error as a mismatch between game simulation time and the presented frame. It explains a game that "feels bad" despite a good frametime — [Gamers Nexus](https://gamersnexus.net/gpus-cpus-deep-dive/fps-benchmarks-are-flawed-introducing-animation-error-engineering-discussion)
- NVIDIA FrameView provides a PC Latency (PCL) measurement — [Gamers Nexus](https://gamersnexus.net/gpus-cpus-deep-dive/fps-benchmarks-are-flawed-introducing-animation-error-engineering-discussion)
- Gamers Nexus has published an animation-error methodology white paper. It also notes GN popularised 1% and 0.1% lows on bar charts from 2014 — [Gamers Nexus white paper](https://gamersnexus.net/gpus-gn-extras-cpus/problem-gpu-benchmarks-reality-vs-numbers-animation-error-methodology-white)
- PresentMon exposes "All Input to Photon Latency". Tom's Hardware argues input latency is the missing piece in frame-generation performance analysis — [Tom's Hardware](https://www.tomshardware.com/pc-components/gpus/input-latency-is-the-all-too-frequently-missing-piece-of-framegen-enhanced-gaming-performance-analysis)

**CapFrameX**
- The repo licence file is MIT ("Copyright (c) 2018-2026 DevTechProfile"). It also bundles Open Hardware Monitor-derived code under MPL-2.0 plus some third-party licences. GitHub's licence detector reports "Other" because of this — [CapFrameX LICENSE](https://github.com/CXWorld/CapFrameX)
- Repo: C#, about 1,414 stars, last push 2026-11-28 — [GitHub repo](https://github.com/CXWorld/CapFrameX)
- Latest release is v1.9.2 (2026-11-11): tile overlay, lighter overlay renderers, "PresentMon fixes for long sessions and frame generation", automatic capture target, .NET 10, Authenticode-signed binaries — [CapFrameX v1.9.2 release](https://github.com/CXWorld/CapFrameX/releases)
- v1.9.2 overlay charts show frame times, display times and frame rates "per frame or counted per second" with an "adaptive stutter threshold". An MCP interface lets AI clients author overlay designs — [CapFrameX v1.9.2 release](https://github.com/CXWorld/CapFrameX/releases)
- The analysis view covers frametimes, FPS, percentiles, stuttering, distributions and recorded sensor data per capture — [CapFrameX README](https://github.com/CXWorld/CapFrameX)
- The CapFrameX metrics blog explains why the 1st percentile is preferred over min FPS, which hides outliers and micro-stutters — [CapFrameX blog](https://www.capframex.com/blog/post/Explanation%20of%20different%20performance%20metrics)
- CapFrameX's "0.1% low average" is the average of the worst 0.1% of frames. It shows rare, severe dips that averages hide — [Wccftech guide](https://wccftech.com/how-to-properly-benchmark-your-pc-games-using-capframex/)
- Microsoft lists CapFrameX among apps that shipped the WinRing0 driver — [Microsoft Support](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/microsoft-defender-antivirus-alert-vulnerabledriver-winnt-winring0)

**OCAT**
- GPUOpen-Tools/ocat has its last push on 2023-09-27. The API reported no detected licence, although the repo is tagged "mit-license" — [GitHub repo](https://github.com/GPUOpen-Tools/ocat)

**MangoHud**
- MangoHud is MIT, about 9,284 stars, last push 2026-11-28 — [GitHub repo](https://github.com/flightlessmango/MangoHud)
- It is a Vulkan/OpenGL overlay for Linux. On Windows it is useful only as a UI and design reference for metrics and logging — [GitHub repo](https://github.com/flightlessmango/MangoHud)

### Inferences
- **GPU sensors without a new kernel driver.** PresentMon 2.6's service already wraps ADL, NVAPI/NVML, IGCL and WMI telemetry. Driving the PresentMon service API rather than (or as well as) the console exe would give RigOptimizer live GPU temperature, clocks, power and fan data. It would also give optional CPU temperature through UCI.
- **Explain stutter, not just measure it.** PSO-compilation metrics let RigOptimizer label a stutter as "shader compilation" rather than "your PC". A tuning app can explain this but not fix it, so it should be presented that way.
- **Frame generation.** Report FrameType and separate App FPS from Displayed FPS. Otherwise a before/after where frame generation is toggled is misleading: Displayed FPS doubles while latency gets worse.
- **Own the percentile maths.** 2.5 fixed a percentile bug where 99% was effectively reporting MAX. RigOptimizer should compute 1% and 0.1% lows from raw per-frame CSV in its own code, and pin and validate the PresentMon version.
- **Presentation to add from CapFrameX:**
  - a frame-time line graph, with stutter spikes marked against an adaptive threshold;
  - a percentile/distribution curve ("L-shape");
  - before/after runs overlaid on one chart;
  - a stutter count or percentage of time stuttering;
  - 0.1% lows;
  - variance (frame-to-frame delta).
- **Treat early-stage metrics as experimental.** Animation error and PC latency are newer; MsPCLatency was BETA in 2.4. Show them as advanced or experimental.

### Gaps
- Exact current status of MsPCLatency and MsBetweenSimulationStart (still BETA?) in 2.6 is not stated in the 2.6 notes.
- Whether RigOptimizer's bundling of the console exe only (versus the service MSI) can reach the telemetry providers. The 2.6 telemetry lives in the service; the console app's telemetry support is not confirmed in the sources read.
- NVIDIA FrameView licence and exact metric list were not verified: FrameView is closed-source.
- Caution: search results surfaced GitHub orgs named "capframex-frametime-analysis" and "capframex-benchmark-compare" that are not the official CXWorld org. They look like SEO or impersonation pages and should not be used as download sources. This was not verified further.

## 2. Statistically sound before/after comparisons

### Takeaway
Serious reviewers use at least 3–5 passes per configuration and show standard-deviation error bars. They add passes when variance is high, and they treat a difference smaller than run-to-run spread (about 1–2%) as no difference. RigOptimizer's 95% margins are a good start. Likely gaps are:
- a minimum-run and variance gate;
- warm-up and thermal-order controls;
- 0.1% lows and stutter or frame-time-variance metrics alongside the 1% lows;
- making sure the margin is computed across runs, not across frames.

### Cited Findings
- **Gamers Nexus:** each test ran at least four times and was averaged, with durations from 30 s to 5 min. "Error bars are present to display standard deviation between all test runs." When deviation runs high, they run more passes, and note it if it does not settle — [GN Bench Theory: error margins & standard deviation](https://gamersnexus.net/guides/3240-bench-theory-reliability-standard-deviation-game-benchmarks)
- Gamers Nexus has also studied whether benchmark duration matters, from a year of testing — [GN Bench Theory: duration](https://gamersnexus.net/guides/3219-bench-theory-does-benchmark-duration-matter-one-year-testing)
- In a GPU silicon-quality test with about 5 passes per GPU per resolution, GN found differences, including in 0.1% lows, "within test error and standard deviation" — [Gamers Nexus](https://gamersnexus.net/guides/3487-gpu-silicon-quality-test-golden-sample-binning)
- **LTT Labs** targets a percent relative standard deviation of 2% or less (as summarised by search, between 95th-percentile and average FPS) and expects 90% of runs to be error-free — [LTT Labs](https://www.lttlabs.com/articles/2024/10/25/how-we-push-gpus-to-their-limits)
- **TechRadar** runs each test more than once. If two runs differ by less than about 2%, it uses the higher result — [TechRadar](https://www.techradar.com/computing/gpu/how-we-test-graphics-cards-at-techradar)
- **Tom's Hardware** says repeat runs of a good built-in benchmark should agree within about 1%. Random elements such as weather or AI-driven traffic undermine repeatability — [Tom's Hardware](https://www.tomshardware.com/news/what-makes-a-good-game-benchmark)
- CapFrameX reports 1% and 0.1% lows as percentiles because minimum FPS hides outliers and micro-stutter — [CapFrameX blog](https://www.capframex.com/blog/post/Explanation%20of%20different%20performance%20metrics)

### Inferences
These are not directly sourced; they are standard practice derived from the findings above.
- **Margins across runs.** Compute the 95% margin across run-level summaries: n is the number of runs, not frames. Frames within a run are autocorrelated, so a frame-level CI is far too narrow.
  - With n = 3 the t-multiplier is about 4.3, so margins are wide. Showing "inconclusive" is honest.
  - Use a Welch t-test or a bootstrap over runs for the before/after difference.
- **Adaptive run count.** Keep adding runs (up to a cap) until relative SD is ≤2% or the difference CI excludes 0. This mirrors GN's "run more passes" and LTT's ≤2% RSD.
- **Discard warm-up and alternate the order.**
  - Discard the first run, which absorbs shader cache and asset streaming.
  - Interleave A/B/A/B runs rather than AAA then BBB, so thermal soak and background tasks do not bias one side.
  - RigOptimizer's frames-slowing-across-a-run throttling hint fits here: a run that trends should be flagged and excluded.
- **Tail metrics need longer runs.** 0.1% lows on a 60 s run at 100 fps rest on about 6 frames. Show them with a "low confidence" flag, or require longer runs.
- **Add these metrics:**
  - stutter count (frames > 2× rolling median, or CapFrameX-style adaptive threshold);
  - percentage of time below 60 fps or the refresh-rate target;
  - frame-to-frame variance (mean absolute delta);
  - animation error from PresentMon.
- **Display "no meaningful change".** When |Δ| < the larger of the CI or about 2%, show "no meaningful change" rather than a raw ±%. This matches the reviewer convention that sub-2% differences are noise.

### Gaps
- Hardware Unboxed's specific methodology (run counts, outlier handling) could not be found in the searches made. Digital Foundry's and TechPowerUp's written methodology were also not retrieved.
- No source found specifying a standard "stutter count" definition across tools. CapFrameX's adaptive threshold formula was not retrieved.

## 3. Hardware sensors (temperature, clocks, power) without anti-virus or anti-cheat trouble

### Takeaway
Avoid shipping any ring-0 driver of your own.
- **WinRing0** is now detected by Defender and blocked: CVE-2020-14979, and Microsoft says the detection "is valid".
- **PawnIO**, the community replacement, is GPL-2.0 with an IOCTL exception. LibreHardwareMonitor and FanControl use it, but FACEIT anti-cheat refuses its signing certificate.
- **Safest route for a closed-source game app:**
  - GPU: vendor user-mode APIs (NVAPI/NVML, AMD ADLX/ADL, Intel IGCL), ideally through PresentMon 2.6's service, which already wraps them.
  - CPU temperature: WMI/ACPI thermal zones, and only optionally PawnIO-based LibreHardwareMonitor, as an opt-in and clearly labelled.

### Cited Findings
**WinRing0**
- Microsoft Defender detects "VulnerableDriver:WinNT/Winring0", documented as CVE-2020-14979 — [Microsoft Support](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/microsoft-defender-antivirus-alert-vulnerabledriver-winnt-winring0)
  - Affected apps include CapFrameX, EVGA Precision X1 (old), FanCtrl, HWiNFO, Libre Hardware Monitor, MSI Afterburner, Open Hardware Monitor, OpenRGB, OmenMon, Panorama9, SteelSeries Engine and ZenTimings.
- PCWorld (2025) quotes Microsoft: "This detection is valid", and says a security patch from 20 Feb 2025 removes these drivers — [PCWorld](https://www.pcworld.com/article/2912435/if-windows-defender-flags-winring0-on-your-gaming-pc-pay-attention.html)
- Gamers Nexus found malware abusing the driver to drop crypto-miners on gaming PCs — [PCWorld](https://www.pcworld.com/article/2912435/if-windows-defender-flags-winring0-on-your-gaming-pc-pay-attention.html)
- LibreHardwareMonitor issue #1660 (11 Mar 2025): "HackTool:Win32/Winring0 is blocked by Windows Defender" — [GitHub issue](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/issues/1660)
  - A maintainer of another tool explained that a fix needs a driver rewrite plus a new signature, which is expensive and "can be issued only to a business", via the MS HW/WHQL portal.

**Microsoft vulnerable driver blocklist**
- Since the Windows 11 2022 update, the blocklist is enabled by default for all devices. HVCI is on by default for most new Windows 11 devices, and the blocklist is updated quarterly — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/security/application-security/application-control/app-control-for-business/design/microsoft-recommended-driver-block-rules)
- The blocklist is enabled by default from Windows 11 22H2 — [KB5020779](https://support.microsoft.com/en-us/servicing/os/windows/2022/10/kb5020779-the-vulnerable-driver-blocklist-after-the-october-2022-preview-release)
- The blocklist toggle is greyed out when HVCI, Smart App Control or S mode is on — [ElevenForum](https://www.elevenforum.com/t/enable-or-disable-microsoft-vulnerable-driver-blocklist-in-windows-11.10031/)

**PawnIO**
- namazso/PawnIO is GPL-2.0-or-later, last push 2026-08-14. Downloads are at pawnio.eu — [GitHub repo](https://github.com/namazso/PawnIO)
- Its README carries a special exception. Combining PawnIO with "independent modules that communicate with PawnIO solely through the device IO control interface" is permitted, but the exception "does not include programs that communicate with PawnIO over the Pawn interface". Loaded modules must be licence-compatible, and LGPL-2.1 is recommended — [PawnIO README](https://github.com/namazso/PawnIO)
- PawnIO.Modules is LGPL-2.1, last push 2026-11-25 — [GitHub repo](https://github.com/namazso/PawnIO.Modules)
- FanControl replaced WinRing0 with PawnIO in v239 (18 Sep 2025) — [FanControl discussion #3017](https://github.com/Rem0o/FanControl.Releases/discussions/3017)

**PawnIO and anti-cheat**
- FACEIT reportedly blocks PawnIO's signer. An issue says "the signer used on PawnIO gets us blocked from loading under FACEIT AC" — [PawnIO.Setup issue #1](https://github.com/namazso/PawnIO.Setup/issues/1)
- An open question asks whether FACEIT is the only anti-cheat that blocks it — [FanControl discussion #3537](https://github.com/Rem0o/FanControl.Releases/discussions/3537)
- FACEIT documents a "Forbidden driver" error and a blocked-driver list — [FACEIT support](https://support.faceit.com/hc/en-us/articles/360014237259--Forbidden-driver-error-message-and-blocked-drivers)
- HWiNFO has a forum thread on incompatibility with Riot Vanguard — [HWiNFO forum](https://www.hwinfo.com/forum/threads/incompatibility-with-riot-vanguard-anti-cheat.6356)

**LibreHardwareMonitor**
- MPL-2.0, C#, about 9,491 stars, last push 2026-11-11, 559 open issues/PRs — [GitHub repo](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor)
- Latest release v0.9.6 (2026-02-14) — [LHM releases](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases):
  - "Update PawnIO modules to 2.2";
  - "Fix for new PawnIO release + new installer";
  - IGCL telemetry sensors for Intel integrated GPUs;
  - NVIDIA GPU core voltage;
  - NVMe thermal sensor;
  - DiskInfoToolkit update;
  - many motherboard Super I/O additions.

**Open Hardware Monitor**
- openhardwaremonitor/openhardwaremonitor: last push 2024-07-13, about 1,093 open issues/PRs. It was listed among the WinRing0 apps, so it is effectively stale and flagged — [GitHub repo](https://github.com/openhardwaremonitor/openhardwaremonitor); [Microsoft Support](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/microsoft-defender-antivirus-alert-vulnerabledriver-winnt-winring0)

**Vendor GPU APIs**
- **NVIDIA NVAPI:** nvapi.lib, nvapi64.lib and related libs are MIT per the repo's License.txt — [NVIDIA/nvapi License.txt](https://github.com/NVIDIA/nvapi)
- **NVIDIA NVML:** headers and stub libs ship in separate SDK archives with their own agreement — [NVIDIA redist index](https://developer.download.nvidia.com/compute/cuda/redist/cuda_nvml_dev/windows-x86_64)
  - On some drivers nvml.dll lives only in `C:\Program Files\NVIDIA\NVSMI`, not System32. Load the driver's copy rather than shipping one — [NVIDIA forum](https://forums.developer.nvidia.com/t/nvml-dll-location/327758)
- **Intel IGCL** (intel/drivers.gpu.control-library):
  - Intel Software License Agreement: redistribution of the Control API software and headers is allowed "solely for use on Intel platforms", with notices retained — [IGCL License.txt](https://github.com/intel/drivers.gpu.control-library)
  - Last push 2026-10-28 — [GitHub repo](https://github.com/intel/drivers.gpu.control-library)
- **AMD ADLX** (GPUOpen-LibrariesAndSDKs/ADLX): last push 2026-09-21. GitHub detected no standard licence, and the licence text was not retrieved — [GitHub repo](https://github.com/GPUOpen-LibrariesAndSDKs/ADLX)
- **PresentMon 2.6** wraps all of these. Its telemetry providers are ADL, NVAPI/NVML, IGCL and WMI, with optional UCI socwatch CPU temperature "where MSR-style access is restricted" — [PresentMon releases](https://github.com/GameTechDev/PresentMon/releases)

### Inferences
- **Ranking, safest first:**
  1. PresentMon 2.6 service telemetry (MIT; user-mode vendor APIs; Intel-signed service), or direct NVAPI (MIT) / NVML (driver-installed DLL) / ADLX / IGCL calls. No kernel driver of RigOptimizer's own.
  2. WMI: MSAcpi_ThermalZoneTemperature, which is often inaccurate or missing on desktops. Also Windows performance counters such as "Processor Information\% Processor Performance" for effective clock.
  3. LibreHardwareMonitorLib (MPL-2.0 is file-level copyleft and can be linked from a closed-source app; modified MPL files must be published) on top of PawnIO. Make it opt-in, because:
     - it installs a kernel driver;
     - FACEIT is known to block the PawnIO signer, and other anti-cheats may follow;
     - GPL-2.0 is acceptable only if RigOptimizer talks to PawnIO solely via IOCTL and ships LGPL modules unmodified. Have this reviewed by a lawyer.
  4. **Never:** WinRing0 or any self-built unsigned or "test-signed" driver. Defender flags WinRing0 and the blocklist is on by default.
- **HWiNFO shared memory** is a no-driver path for RigOptimizer, but it needs HWiNFO to be running. HWiNFO is itself in Microsoft's list of former WinRing0 users. Its shared-memory licensing terms were not checked.
- **Live sensors during benchmarks.** Showing temperatures, clocks and power during the in-game benchmark would let RigOptimizer turn its "frames slowing across a run" throttling hint into evidence ("GPU hit 83 °C and clocks fell 12%"). This is the single largest gap versus CapFrameX.

### Gaps
- ADLX licence text not retrieved (no LICENSE at the repo root paths tried).
- NVML SDK redistribution terms not verified.
- Whether Vanguard, EAC, BattlEye or Ricochet block PawnIO: no confirming source found, only FACEIT.
- Whether PawnIO is WHQL- or attestation-signed and on any Microsoft list: not checked.
- HWiNFO shared-memory SDK terms not checked.

## 4. System diagnostics: DPC/ISR latency, WHEA, crashes, SMART/NVMe, memory, CPU instability

### Takeaway
DPC/ISR latency can be measured without LatencyMon. Open the kernel ETW session (admin needed) and parse DPC/ISR events: microsoft/krabsetw (MIT) does this in-process; valleyofdoom/xtw (GPL-3.0) and xperf scripts work out of process. GPL tools are reference designs only for a closed-source app. For drive health, CrystalDiskInfo is MIT and usable; smartmontools is GPL-2.0, usable only as a separate executable. For WHEA, read WHEA-Logger events (IDs 18 and 19 at minimum) from the System log. For Raptor Lake instability, check the microcode revision is at least 0x12B, or 0x12F where it applies.

### Cited Findings
**ETW latency tools**
- **valleyofdoom/xtw:** GPL-3.0 per its LICENSE. It reports per-CPU total ISR/DPC usage, ISR/DPC interval and elapsed-time distributions, and PresentMon metrics (frame time, CPU/GPU busy/wait, input-to-photon, click-to-photon). Run via `xtw_etl_collection.bat`, or `--etl-file` and `--timed <s>` — [xtw README](https://github.com/valleyofdoom/xtw)
- **valleyofdoom/PC-Tuning:** GPL-3.0, PowerShell, last push 2026-09-29 — [GitHub repo](https://github.com/valleyofdoom/PC-Tuning)
- **valleyofdoom/TimerResolution:** GPL-3.0, last push 2026-01-19 — [GitHub repo](https://github.com/valleyofdoom/TimerResolution)
- **he3als DPC latency script:** a batch script that needs xperf from the Windows ADK — [GitHub gist](https://gist.github.com/he3als/17a2214a864eafeff03ab2ec138cf761)
- **xdr0p/stuttometer:** GPL-3.0. A real-time ETW tool covering micro-stutter, frame pacing and audio glitches (DPC/ISR spikes, disk I/O, context switches, GPU flips). It needs admin for the kernel ETW session, advertises "no DLL injection … no anti-cheat hooks", and ships unsigned binaries (SmartScreen warns) — [stuttometer README](https://github.com/xdr0p/stuttometer)
- **TitanCSA/Latency-Inspector:** covers input-device timing, CPU/GPU frames, DPC/ISR, scheduling, network, storage and audio, with a bundled PresentMon.exe and JSON export. It is not open-licensed: no LICENSE at the repo root, and the README offers "full version and commercial licensing" via Discord — [Latency-Inspector README](https://github.com/TitanCSA/Latency-Inspector)
- **microsoft/krabsetw:** MIT ("Copyright (c) Microsoft Corporation … MIT License"), a C++/.NET wrapper for consuming ETW, including kernel sessions — [krabsetw LICENSE](https://github.com/microsoft/krabsetw)
- **nijosmsft/wpr-mcp-server:** analyses .etl traces, including kernel DPC/ISR and context switches, via a .NET sidecar or xperf — [GitHub repo](https://github.com/nijosmsft/wpr-mcp-server)

**Drive health**
- **hiyohiyo/CrystalDiskInfo:** MIT, C++, last push 2026-11-15, NVMe/ATA SMART — [GitHub repo](https://github.com/hiyohiyo/CrystalDiskInfo)
- **smartmontools:** GPL-2.0. The GitHub repo became the official upstream on 2025-06-01. Last push 2026-11-29 — [GitHub repo](https://github.com/smartmontools/smartmontools)
- **LibreHardwareMonitor v0.9.6:** updated its DiskInfoToolkit dependency and re-added the NVMe thermal sensor — [LHM releases](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor/releases)

**WHEA events**
- Community and Microsoft Q&A sources describe WHEA-Logger Event 19 as a corrected hardware error, often recovered, sometimes with no symptoms; Event 18 is a fatal hardware error — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/806371/a-fatal-hardware-error-has-occurred); [Intel community](https://community.intel.com/t5/Mobile-and-Desktop-Processors/WHEA-Logger-Event-ID-19-Corrected-Machine-Check/m-p/279404)
- The "Cache Hierarchy Error" subtype under Processor Core is reported in user threads. One user stopped seeing the errors after swapping the CPU — [Intel community](https://community.intel.com/t5/Mobile-and-Desktop-Processors/WHEA-Logger-Event-ID-19-Corrected-Machine-Check/m-p/279404); [ComputerBase](https://www.computerbase.de/forum/threads/whea-logger-19-when-idling-8700k-error-type-cache-hierarchy-error.1832913/)
- Microsoft's suggested remedies: update BIOS and chipset, remove overclocks, check temperatures and the PSU — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/806371/a-fatal-hardware-error-has-occurred)

**Raptor Lake (13th/14th gen) instability**
- Intel attributes Vmin Shift instability to a clock-tree circuit in the IA core that ages under elevated voltage and temperature. 0x12B combined the earlier fixes (0x125, 0x129) and addressed idle/light-load voltage requests — [Intel community blog](https://community.intel.com/t5/Blogs/Tech-Innovation/Client/Intel-Core-13th-and-14th-Gen-Desktop-Instability-Root-Cause/post/1707378); [Tom's Hardware](https://www.tomshardware.com/pc-components/cpus/intel-finds-root-cause-of-cpu-crashing-and-instability-errors-prepares-new-and-final-microcode-update)
- 0x12F extends 0x12B for systems running for days under light, lightly threaded loads. It adds no extra performance penalty, and microcode only prevents damage on chips not already affected — [Tom's Hardware](https://www.tomshardware.com/pc-components/cpus/raptor-lake-instability-saga-continues-as-intel-releases-0x12f-update-to-fix-vmin-instability)
- Mobile 13th/14th gen, Lunar Lake and Arrow Lake are stated to be unaffected — [Intel community blog](https://community.intel.com/t5/Blogs/Tech-Innovation/Client/Intel-Core-13th-and-14th-Gen-Desktop-Instability-Root-Cause/post/1707378)
- Dating conflict: sources disagree on 0x12F's release date (Sept 2024 versus May 2025) — [Notebookcheck](https://www.notebookcheck.net/Intel-has-yet-another-microcode-for-13th-14th-gen-CPU-instability-issues.1013814.0.html); [TechSpot](https://www.techspot.com/news/107841-intel-issues-new-microcode-fix-rare-vmin-shift.html)

### Inferences
- **DPC/ISR check.** A "DPC/ISR latency" check built on krabsetw (MIT) or raw `StartTrace`/`ProcessTrace` with the kernel DPC and ISR flags fits RigOptimizer's existing 3-second background-load check.
  - Report the top drivers by maximum and 99th-percentile DPC time, as xtw does.
  - It needs elevation but no driver.
  - Note PresentMon 2.5's remark that some titles block ETW: run the check outside games.
- **Stability log upgrades:**
  - WHEA-Logger 18/19/47 counts, with the component/subtype parsed from event data;
  - BugCheck 1001 and Kernel-Power 41;
  - minidump presence in `C:\Windows\Minidump`.
- **Raptor Lake check.** For Intel 13th/14th gen desktop CPUs, read the microcode revision from `HKLM\HARDWARE\DESCRIPTION\System\CentralProcessor\0\Update Revision` and warn if it is below 0x12B. This registry path is from general knowledge, not a source retrieved here; verify it.
- **CrystalDiskInfo (MIT)** is the only licence-friendly SMART/NVMe reference found. Windows' own `IOCTL_STORAGE_QUERY_PROPERTY` / `StorageAdapterProtocolSpecificProperty` returns the NVMe SMART/health log without a driver. That API detail is from general knowledge, not a source retrieved here.

### Gaps
- No open-source, permissively licensed minidump analyser was researched. Options such as dbghelp `MiniDumpReadDumpStream` or bundling cdb/kd are unverified. BlueScreenView and WhoCrashed are closed-source.
- No memory-test integration source was found. TestMem5's GitHub repo was not found (404); MemTest86 and OCCT licensing were not checked.
- No official Microsoft page defining WHEA-Logger event IDs was found. The definitions above rest on community and Q&A sources.
- AMD instability signals (for example, Ryzen WHEA 18 at idle, Curve Optimizer instability) were not researched.

## 5. Game detection across launchers and per-game data

### Takeaway
Playnite is MIT, very active and covers all the major launchers, but it is a full app; its library plugins are a reference, not a drop-in library. GameFinder is a clean .NET library (Steam, GOG, EGS, Origin/EA Desktop, Xbox, Heroic), but it is GPL-3.0, so a closed-source app can only use it as a design reference. PCGamingWiki exposes a Cargo/MediaWiki API (60 requests/minute) that can map a Steam AppID to page, engine, video features and config/save paths.

### Cited Findings
- **JosefNemec/Playnite:** MIT, C#/WPF, about 14,635 stars, last push 2026-11-29 — [GitHub repo](https://github.com/JosefNemec/Playnite)
- **JosefNemec/PlayniteExtensions:** MIT but **archived** (last push 2026-09-21) — [GitHub repo](https://github.com/JosefNemec/PlayniteExtensions)
- **erri120/GameFinder:** GPL-3.0 per its LICENSE. It is a ".NET library for finding games" with NuGet handlers for Steam, GOG Galaxy, Epic Games Store, Origin, EA Desktop, Xbox Game Pass and Heroic; Bethesda.net is deprecated. Battle.net and Ubisoft Connect are not listed — [GameFinder README](https://github.com/erri120/GameFinder)
- **PCGamingWiki API:** a Redirect API (`api/gog.php`, `api/appid.php`, `action=idlookup`) and the MediaWiki API, including `cargoquery`. Rate limit is 60 requests/minute — [PCGamingWiki:API](https://www.pcgamingwiki.com/wiki/PCGamingWiki:API)
  - Example queries join `Game` with `Video` (4K, HDR, ultrawide) and `GameData` (config/save paths), using `Game.Steam_AppID HOLDS "<id>"`.
- Another project enriches games via PCGW Cargo in two paginated calls (Infobox_game for Steam_AppID and engine; OS table) — [proton-pulse-web issue #377](https://github.com/mdeguzis/proton-pulse-web/issues/377)

### Inferences
- **Detection.** Implement detection natively, using GameFinder and Playnite as references for file and registry locations:
  - Steam: libraryfolders.vdf and appmanifest_*.acf.
  - Epic: the LauncherInstalled.dat / Manifests *.item files.
  - GOG: registry.
  - EA: InstallData.
  - Xbox: the PackageManager API.
  - Battle.net and Ubisoft: the Uninstall registry keys.
- **Playnite code.** Playnite's MIT licence would allow copying its library-plugin code with attribution, but those plugins depend on Playnite's SDK types.
- **Per-game hints from PCGW.** "Game uses UE5 → expect shader-compile stutter" (which pairs with PresentMon's PSO metrics), "supports HDR/ultrawide", and config-file paths for checking settings. Cache the results locally to stay under 60 requests/minute.

### Gaps
- PCGamingWiki content licence and terms for commercial or app use were not found on the API page. They need checking before shipping PCGW data in-app (licence believed to be CC BY-NC-SA, unverified; a non-commercial clause would matter even for a free closed-source app).
- No permissive (MIT/Apache) multi-launcher detection library was found. Playnite is MIT but an application, not a library.
- Battle.net, Ubisoft Connect and Xbox detection specifics were not verified from sources.

## 6. Automated, repeatable in-game benchmarks

### Takeaway
Hardware Busters has published an Apache-2.0 .NET "GPU Test Suite". It does profile-driven game launch, menu navigation, capture and benchmark orchestration, with HTML reports. It is the most directly reusable open project found. Intel's older PresentMonLauncher article is background only.

### Cited Findings
- **Hardware-Busters/hardware-busters-gpu-test-suite:** Apache-2.0 per its LICENSE. It is "an open, reproducible .NET framework for GPU benchmark orchestration, measurement provenance, reporting, and profile authoring" — [GitHub repo README](https://github.com/Hardware-Busters/hardware-busters-gpu-test-suite)
  - It includes automated game testing ("profile-driven game launch, navigation, capture, and benchmark orchestration") and a "curated Hardware Busters Verified game pack".
  - It generates self-contained HTML reports.
  - It states that profiles do "not bypass a publisher's license, account, anti-cheat, or terms-of-service requirements".
- The Hardware Busters article describes the suite as fully automated and "integrity-first". Cyberpunk 2077 is among its built-in-benchmark games — [Hardware Busters](https://hwbusters.com/news/gpu-test-suite-a-fully-automated-integrity-first-gpu-benchmarking-platform/)
- Cyberpunk's built-in benchmark returns to the main menu between iterations, which complicates automation — [Hardware Busters](https://hwbusters.com/freestyle/automatic-gpu-cpu-testing-a-necessity-that-will-trouble-me-a-lot/)
- Tom's Hardware describes what makes a good built-in benchmark: repeatable, about 1% run-to-run spread, no random weather or AI — [Tom's Hardware](https://www.tomshardware.com/news/what-makes-a-good-game-benchmark)
- Intel's PresentMonLauncher (older) is a DX12/Vulkan benchmarking helper. It is an older article and its date was not verified — [Intel](https://intel.com/content/www/us/en/developer/articles/technical/presentmonlauncher-dx12vulkan-benchmarking.html)

### Inferences
- **Reuse.** Apache-2.0 allows reuse in closed-source RigOptimizer with NOTICE and attribution. Its game profiles (launch arguments, benchmark menu sequences) could seed a "run this game's built-in benchmark for me" feature.
  - The best candidates are titles with a CLI benchmark switch or a deterministic benchmark scene.
  - RigOptimizer's before/after would then become far more repeatable than a manual gameplay segment.
- **Risk.** Synthetic input (SendInput) for menu navigation can trip anti-cheat in online titles. Restrict automation to offline titles and built-in benchmarks.

### Gaps
- Activity and maintenance status, star count, and the list of supported games for the Hardware Busters suite were not retrieved: the GitHub API quota ran out.
- No other open project scripting built-in benchmarks was found, for example LTT's internal "MarkBench" (public status unknown).
