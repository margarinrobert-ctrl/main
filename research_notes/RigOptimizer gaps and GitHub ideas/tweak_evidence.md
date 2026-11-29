# Measured evidence for Windows 10/11 gaming tweaks: what RigOptimizer should add, keep, relabel or avoid

Research date: 2026-11-29. Scope: Windows 10/11, with Windows 11 24H2/25H2 treated as current. Labels used below: **real gain**, **situational**, **placebo**, **harmful**, plus RigOptimizer's own evidence tiers.

Source-quality note: Firecrawl ran out of credits partway through, and xda-developers.com was blocked from this session. Several numbers therefore come from search snippets or from secondary write-ups that cite the primary test. Each one is marked where that applies. Tom's Hardware's 2021 VBS article is paywalled or gated, so I could not read its tables directly.

## 1. HAGS, Game Mode, Optimizations for windowed games / flip model, MPO, fullscreen optimizations

### Takeaway
None of these is an FPS tweak on a healthy modern system.
- **HAGS:** about 0% on average. It is a hard requirement for DLSS Frame Generation, so the right label is "requirement for feature X", not "measured gain".
- **Optimizations for windowed games (flip model):** a documented latency improvement for DX10/11 windowed and borderless games, and the prerequisite for VRR and Auto HDR there. Keep it on.
- **Game Mode:** mixed. It helps 1% lows in some games and hurts in a few CPU-bound ones. It is required for the AMD dual-CCD X3D scheduling driver.
- **MPO:** a fault-fix only. Disable it only when flicker or stutter on the desktop or in a browser is present, since disabling it has its own side effects.

### Cited Findings
**HAGS (hardware-accelerated GPU scheduling)**
- Tom's Hardware (2020, Nvidia 451.48 driver, AMD and Intel CPUs, five games): the average change was "basically nothing". Some DX12 results were worse with HAGS, and DX11 showed little or no difference. Older finding — [Tom's Hardware](https://www.tomshardware.com/news/gpu-hardware-scheduling-tested)
- Wccftech (2020, RTX 2080 Ti): Forza Horizon 4 at 1440p Ultra ran 162 FPS with HAGS on and 160 off, which is within noise — [Wccftech](https://wccftech.com/hardware-accelerated-gpu-scheduling-performance-with-turing)
- Gamers Nexus (2020, five games): no significant gain in frame rate or frame-rate consistency — [Gamers Nexus](https://gamersnexus.net/guides/3599-windows-10-hardware-accelerated-gpu-scheduling-benchmarks); summarised by [PCWorld](https://www.pcworld.com/article/2339130/should-you-enable-hardware-accelerated-gpu-scheduling-in-windows-11.html)
- Overclock3D (2020, RTX): "practically no impact" in Battlefield V and marginal gains in Resident Evil 3 — [Overclock3D](https://overclock3d.net/reviews/software/does-hardware-accelerated-gpu-scheduling-boost-performance-tested-with-rtx/)
- The one real gain found was on a low-VRAM card: a GTX 1650 Super in AC Odyssey went from 32 to 36 FPS (Hardware Times test, via Notebookcheck) — [Notebookcheck](https://www.notebookcheck.net/AMD-releases-beta-driver-enabling-hardware-accelerated-GPU-scheduling-in-Windows-10-benchmarks-indicate-moderate-performance-gains.478459.0.html)
- HAGS requires Windows 10 2004+ and is necessary for DLSS Frame Generation — [valleyofdoom/PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md); a guide says to keep Frame Generation off in both runs when A/B testing HAGS — [Hivenet](https://www.hivenet.com/post/hardware-accelerated-gpu-scheduling)
- Microsoft's own launch claims showed gains in Doom Eternal, RDR2 and Jedi: Fallen Order, but no verifiable magnitudes — [gHacks](https://www.ghacks.net/?p=162955)
- I found no 2024–2026 HAGS on/off benchmark set; all the tests above are from 2020.

**Optimizations for windowed games / flip model**
- Microsoft: the setting upgrades DX10/DX11 windowed and borderless games from legacy blt-model presentation to flip model. "Flip model generally results in lower latency", and the upgrade enables Auto HDR and VRR in windowed mode. DX12 games already use flip model. Tearing can occur at high frame rates; the fixes are a frame cap at or below refresh, or VRR — [DirectX Dev Blog](https://devblogs.microsoft.com/directx/updates-in-graphics-and-gaming/)
- Turning on Auto HDR forces Optimizations for windowed games on, and it can be turned off per app under Graphics settings — [Microsoft Support](https://support.microsoft.com/en-us/windows/hardware/display-graphics/optimizations-for-windowed-games-in-windows-11)
- Microsoft gives no millisecond figure for the latency saving in the posts found (documented, not quantified).

**Fullscreen optimizations / presentation mode / MPO**
- PC-Tuning explains how to get "Hardware: Legacy Flip" (tick *Disable fullscreen optimizations*, or set the GameConfigStore keys `GameDVR_DXGIHonorFSEWindowsCompatible=1` and `GameDVR_FSEBehavior=2`). If a game is stuck in "Hardware Composed: Independent Flip", it disables MPO with `HKLM\SOFTWARE\Microsoft\Windows\Dwm OverlayTestMode=5`. PresentMon is the tool to verify the mode. No FPS numbers are given — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md)
- NVIDIA publishes official registry files to disable and restore MPO as a remedy for flicker in Windows 11 — [NVIDIA Support 5157](https://nvidia.custhelp.com/app/answers/detail/a_id/5157/~/what-is-multi-plane-overlay-%28mpo%29-in-windows-11)
- User reports (secondary): disabling MPO fixed desktop and browser flicker or stutter on RTX 4090 and RX 6900 XT systems — [Guru3D](https://forums.guru3d.com/threads/disabling-mpo-multiplace-overlay-can-improve-some-desktop-apps-flicker-or-stutter-issues.445266/), [r/Amd](https://www.reddit.com/r/Amd/comments/yvyqc7/disabling_multiplane_overlay_mpo_fixed_all/). Other users on NVIDIA's forum report YouTube flicker *caused* by disabling MPO that did not go away after restoring it — [NVIDIA forum](https://www.nvidia.com/en-us/geforce/forums/game-ready-drivers/13/440865/mpo-multiplane-overlay-is-causing-graphical-corrup/)

**Game Mode**
- MakeUseOf tests (one AM4 system, three games; via a secondary summary):
  - 007 First Light: Game Mode **off** was better, 61.8 to 64.6 FPS average and 42.3 to 47.9 FPS 1% low.
  - Warzone: Game Mode **on** was better, 1% low 79.4 to 82.1 FPS, average 106.5 to 107.2 FPS.
  - [windowsforum summary](https://windowsforum.com/windows-news.4/windows-11-game-mode-can-hurt-cpu-bound-fps-in-some-games.441277/), [windowsnews.ai](https://windowsnews.ai/article/windows-11-game-mode-can-hurt-performance-in-cpu-heavy-games-tests-show-try-this-alternative.441277)
- i7-13700H / RTX 4060 laptop, Cyberpunk 1080p Ultra DLSS Quality: 1% lows 61.7 to 62.1 FPS with Game Mode on, which is unchanged — [iGeeksBlog](https://www.igeeksblog.com/turning-off-windows-game-mode-improved-gaming-performance/), [windowsforum](https://windowsforum.com/news/windows-11-game-mode-raises-1-lows-not-average-fps.437707/)
- What Game Mode does: it blocks Windows Update driver installs and restart notifications during play — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md), citing Xbox support. Game Mode events are consumed by the AMD 3D V-Cache Performance Optimizer driver — [VRChat wiki X3D guide](https://wiki.vrchat.com/wiki/Guides:AMD_X3D_Series_Processors)
- Vendor pages claiming 3–8% average gains publish no data. The "2–5% avg / 20% 1% lows" figure from allthings.how appears to refer to *Xbox Mode*, which is a different feature (search summary of [allthings.how](https://allthings.how/windows-11-game-mode-on-or-off-in/))

### Inferences
- **HAGS:** relabel it from any "gain" tier to **"Windows default / requirement"**. The check should be "HAGS must be ON if you use DLSS Frame Generation (and, by extension, other driver frame-gen features)". Never advertise an FPS gain for it.
- **Optimizations for windowed games:** keep as **documented**. It pairs naturally with RigOptimizer's existing "VRR for older DX11 games" item, because flip model is the mechanism that makes VRR work in borderless DX11.
- **Game Mode:** label it **small / depends**, and never turn it off on AMD dual-CCD X3D systems, because the core-parking driver depends on it (see section 3).
- **MPO:** offer it only as a **symptom-gated repair**, for desktop or browser flicker or stutter with an overlay or video playing. It should be reversible using NVIDIA's own restore file. Never apply it proactively.
- **Fullscreen optimizations:** the app could use its existing PresentMon integration to *report* each game's presentation mode (e.g. "Composed: Flip" means the game is going through DWM). That is a measured check rather than a tweak, and it is a gap in the current feature list.

### Gaps
- No 2024–2026 HAGS or Game Mode tests on current drivers or 24H2/25H2 from Hardware Unboxed, Gamers Nexus or ComputerBase were found.
- No millisecond figures for the flip-model versus blt latency difference were found in Microsoft's posts.

## 2. VBS / HVCI / Memory Integrity: cost, and why RigOptimizer should only inform

### Takeaway
The cost is real but small on most modern systems: low single digits on average, with larger effects on 1% lows and on high-end GPUs that are CPU-bound. Since October/November 2026 Windows is turning Memory Integrity on automatically, and Riot Vanguard now *requires* HVCI. RigOptimizer's rule of "inform, never toggle" is therefore correct and should be kept.

### Cited Findings
- Tom's Hardware (Oct 2021, original Windows 11 tests): HVCI costs more than VBS alone, and Mode Based Execution Control (MBEC, on Intel 7th gen+ and AMD Zen 2+) reduces the cost — [Tom's Hardware](https://www.tomshardware.com/news/windows-11-gaming-benchmarks-performance-vbs-hvci-security) (snippet only; the tables were gated). Older finding.
- Tom's Hardware's later RTX 4090 test reportedly found about 10% better performance with VBS off and up to 15% better 1% lows, with an average loss of about 5%. Systems with less extreme hardware are likely to see low single-digit losses. Secondary report — [darkflash summary of Tom's testing](https://www.darkflash.com/article/memory-integrity-gaming)
- XDA (2025–26, from snippet only): turning Memory Integrity on cost 1.7–2.5% of average frame rate — [XDA](https://www.xda-developers.com/my-games-were-losing-frames-to-a-hidden-windows-security-feature-and-i-only-found-it-by-accident/)
- Microsoft announced on 1 Sep 2026 (Windows IT Pro Blog, Peter Waxman) that quality updates from October 2026 would auto-enable Memory Integrity, and VBS where needed, on eligible Windows 11 devices. Reports differ on the start: PCWorld says Patch Tuesday 13 Oct 2026, and Windows Latest (11 Nov 2026) says the November update is enabling it on more PCs. Microsoft says it respects an existing user choice to keep it off — [Tom's Hardware](https://www.tomshardware.com/software/windows/microsoft-will-expand-windows-11-memory-integrity-feature-to-more-pcs-starting-in-october-security-feature-reduces-gaming-performance-on-some-systems), [PCWorld](https://www.pcworld.com/article/3227631/windows-11-will-be-more-secure-from-october-but-gamers-could-suffer-as-a-result.html), [Windows Latest](https://www.windowslatest.com/2026/11/11/windows-11-is-now-force-enabling-memory-integrity-a-feature-microsoft-admitted-can-hurt-gaming-performance-and-heres-how-to-turn-it-off/), [Pureinfotech](https://pureinfotech.com/windows-11-memory-integrity-default-october-2026/)
- Microsoft acknowledged in 2022 that Memory Integrity and Virtual Machine Platform can affect gaming on some configurations. Coverage of the 2026 rollout quotes "up to 15%", with the impact depending on hardware, drivers and workload (search summary of [TechRadar](https://techradar.com/computing/windows/microsoft-wants-to-make-windows-11-secure-by-default-but-some-gamers-are-up-in-arms-about-this-security-feature-that-wrecks-their-frame-rates) and [HotHardware](https://hothardware.com/news/windows-11-new-memory-feature-could-tank-fps))
- Riot: HVCI (Memory Integrity) is required for Vanguard to verify system integrity. Error **VAN: RESTRICTION: 5** means HVCI failed to initialise; causes include NX/XD off in BIOS, Memory Integrity off, or virtualization not fully enabled — [Riot Support (2XKO)](https://support-2xko.riotgames.com/hc/en-us/articles/49277516508563-Error-VAN-RESTRICTION-5), [Valorant support](https://support-valorant.riotgames.com/hc//articles/22291331362067)
- Riot's new on-demand Vanguard ("Pre-Check", 2026) stops the anti-cheat loading at boot. It is only available on PCs with Windows 11 **25H2+**, Secure Boot, TPM 2.0, IOMMU, VBS and HVCI — [Tom's Hardware](https://www.tomshardware.com/video-games/pc-gaming/riot-vanguard-adds-an-on-demand-mode-that-stops-anti-cheat-loading-at-boot-on-secured-windows-11-pcs), [Riot Vanguard Pre-Check](https://support.riotgames.com/riot/support-tools/vanguard-pre-check)
- PC-Tuning (a tuning guide that otherwise disables these features): "a minority of anticheats (Vanguard, FACEIT) require features such as Memory Integrity (HVCI) and/or Kernel DMA Protection". On Windows 11, Vanguard and FACEIT require TPM, and Vanguard, FACEIT and THE FINALS require Secure Boot. FACEIT also requires the Meltdown mitigation. It also warns that VBS turns back on when virtualization is re-enabled in BIOS — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md)
- EA Javelin (Battlefield 6) requires Secure Boot — [Steam discussion](https://steamcommunity.com/app/2807960/discussions/0/600786083350086568/?l=latam), [EA help via YouTube](https://www.youtube.com/watch?v=HcJ6h7swPGw). Call of Duty Black Ops 7 (Ricochet) players report TPM 2.0 and Secure Boot requirements, including a BIOS firmware requirement — [r/blackops7](https://www.reddit.com/r/blackops7/comments/1t25tuv/i_have_tpm_20_i_have_secure_boot_i_have_my_bios/). These are secondary sources; I did not find Activision's support page.

### Inferences
- Keep **VBS/HVCI as inform-only**, labelled "small / depends: typically 0–5% average, sometimes more on 1% lows with a high-end GPU at low resolution".
- After the October/November 2026 rollout, a useful new *check* is: "Memory Integrity was turned on by a Windows update since your last benchmark". The app could compare the state to its last snapshot and suggest re-running the before/after benchmark, without toggling anything.
- The anti-cheat matrix is now a *reason not to disable*. Riot requires HVCI, and Riot's on-demand mode requires VBS, HVCI, IOMMU and 25H2 together. An app that turned HVCI off would break Valorant, LoL and 2XKO. This supports the current policy and is worth stating in the UI.

### Gaps
- I could not read Tom's Hardware's original 2021 tables or any 2025–2026 HVCI test on Zen 5 or Arrow Lake.
- There is no primary Activision source for BO7 requirements, and nothing on whether Javelin or Ricochet require HVCI specifically (as opposed to Secure Boot and TPM).

## 3. Power plans, X3D core parking, Intel 13th/14th gen Vmin and microcode

### Takeaway
- **Ultimate Performance and High Performance:** about 0–3% on desktops, and they can *hurt* laptops through heat.
- **Dual-CCD X3D parts:** "max performance" plans are **harmful**, because AMD's core-parking scheme depends on Balanced, Game Mode, Game Bar and the chipset driver.
- **Intel 13th/14th gen desktop:** the highest-impact check here is microcode at 0x12B or newer (ideally 0x12F+). It is a **stability and CPU-longevity** check, not an FPS one; Intel measures the performance cost as within run-to-run variation.

### Cited Findings
**Power plans**
- I found no rigorous Ultimate vs Balanced benchmark. Guides quote 1–3% over High Performance, and Balanced vs High Performance at about 0–2 FPS on desktops. One unverified article claims much better minimums (AC Odyssey 71 to 87 FPS), with no methodology shown. Microsoft has published no benchmark figures for Ultimate Performance — [evetech](https://evezone.evetech.co.za/quick-bytes/windows-power-plans-desktops-does-ultimate-performance-matter), [tier1settings](https://tier1settings.com/best-windows-power-plan-for-gaming/) (search summary)
- Laptops at their thermal limit can throttle harder under performance plans — search summary of [switchbladegaming](https://www.switchbladegaming.com/game-settings/best-power-plan-gaming/)
- PC-Tuning documents disabling processor idle states (`powercfg ... 5d76a2ca-e8c0-402f-a133-2158492d58ad 1`) as an expert option. It gives no FPS figures — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md)
- djdallmann has written up the interaction of power plan schemes, overlays and hidden settings, and how to see whether a game toggles Game Mode in WPA — [GamingPCSetup research index](https://raw.githubusercontent.com/djdallmann/GamingPCSetup/master/CONTENT/RESEARCH/README.md)

**AMD X3D (dual-CCD 7900X3D/7950X3D/9900X3D/9950X3D)**
- AMD's drivers are the "3D V-Cache Performance Optimizer" and the "PPM Provisioning File Driver". When a game is detected, the second CCD is parked so the game runs on the V-Cache CCD. This requires a current chipset driver, an updated BIOS, Windows Game Mode, and an up-to-date Xbox Game Bar. Games that are not detected can be flagged with "Remember this is a game" in Game Bar — [MSI blog](https://www.msi.com/blog/how-to-boost-amd-ryzen-9-9950x3d-gaming-performance), [HotHardware](https://hothardware.com/news/amds-chipset-driver-for-v-cache-cpus), [VRChat wiki](https://wiki.vrchat.com/wiki/Guides:AMD_X3D_Series_Processors)
- Users report that parking does not engage on the High Performance plan until they switch back to Balanced (secondary) — [windowsforum](https://windowsforum.com/news/amd-ryzen-dual-ccd-x3d-gaming-why-windows-balanced-power-plan-matters.449796/), [EA forum BF6](https://forums.ea.com/discussions/battlefield-6-technical-issues-en/9950x3d-core-parking/12741808/replies/12763769)
- The "AMD 3D V-Cache Performance Optimizer" should appear under System devices in Device Manager. If it is missing, the chipset driver needs reinstalling — [VRChat wiki](https://wiki.vrchat.com/wiki/Guides:AMD_X3D_Series_Processors)
- The PPM Provisioning driver can override manual CCD affinity masks such as those set with Process Lasso (user report) — search summary of [Nexus Mods BF6 article](https://www.nexusmods.com/battlefield6/articles/2)

**Intel 13th/14th gen Vmin Shift**
- Root cause: a clock-tree circuit in the IA core ages under elevated voltage and temperature. Intel's fixes:
  - 0x125: eTVB fix.
  - 0x129: caps VID requests at 1.55 V.
  - 0x12B (Sep 2024): includes 0x125 and 0x129, and fixes elevated voltage at idle and light load. It must come via a **BIOS update**.
  - Intel's test (i9-14900K) shows the gaming impact of 0x12B is "within run-to-run variation".
  - Mobile parts, Lunar Lake and Arrow Lake are unaffected.
  - [Intel Community](https://community.intel.com/t/intel-core-13th-and-14th-gen-desktop-instability-root-cause-update/127016), [Intel support 000102331](https://www.intel.com/content/www/us/en/support/articles/000102331/processors.html)
- 0x12F (May 2025) addresses rare cases on systems left running for days. Microcode cannot repair a CPU that has already degraded; Intel extended warranties by two years — [Intel Community 0x12F](https://community.intel.com/t5/Mobile-and-Desktop-Processors/Intel-Core-13th-and-14th-Gen-Vmin-Shift-Instabilty-Update-New/m-p/1690692), [FlowUP summary](https://www.flowup.shop/en_GB/blog/blog-news-12/the-problems-of-instability-in-intel-processors-are-over-255)
- Puget Systems: 0x12B is about 2% slower on average in content-creation apps, which they call negligible. 12th gen, mobile/HX and Xeon are unaffected — [Puget Systems](https://www.pugetsystems.com/labs/articles/impact-of-intel-microcode-0x12b-on-content-creation-performance/)
- Symptoms include crashes at game launch, failed shader compilation and BSODs that look like GPU or RAM faults — [FlowUP](https://www.flowup.shop/en_GB/blog/blog-news-12/the-problems-of-instability-in-intel-processors-are-over-255)

**AMD branch prediction (Windows 11 24H2)**
- The Zen 4/Zen 5 branch-prediction optimisation shipped in 24H2 and was backported to 23H2 through optional update KB5041587. Early tests showed up to double-digit gains in some games and margin-of-error results in others — [Wccftech](https://wccftech.com/amd-branch-prediction-optimization-ryzen-9000-7000-cpus-available-windows-11-23h2/), [TechPowerUp](https://www.techpowerup.com/326010/amd-ryzen-branch-prediction-optimizations-now-available-to-windows-11-23h2)

### Inferences
- **Power plans:** relabel Ultimate and High Performance as **small / depends (desktop)** and **can be harmful (laptop on battery or thermally limited)**. Add an explicit rule: on a dual-CCD X3D CPU, recommend Balanced and *flag* High or Ultimate Performance as harmful.
- **New X3D check** (high value, cheap to implement):
  - Is the CPU a dual-CCD X3D?
  - Is the "AMD 3D V-Cache Performance Optimizer" device present?
  - Are Game Mode and Game Bar enabled?
  - Is the plan Balanced?
  - If any of these fail, warn. This also means the "declutter" and "background load" features must **never remove Xbox Game Bar** on these CPUs.
- **New Intel microcode check:** yes, the app should do this.
  - Detect desktop Raptor Lake (i5-13400 and up, or 65 W+ 13th/14th gen K, KF, non-K).
  - Read the loaded microcode revision. Windows exposes it, for example in the registry under `HKLM\HARDWARE\DESCRIPTION\System\CentralProcessor\0` "Update Revision" (implementation detail from general knowledge; not sourced in this research).
  - Warn if it is below 0x12B and recommend a BIOS update to 0x12F or newer.
  - Label it a *documented stability fix*, not a gain. This is the single highest-impact check for that population: it prevents permanent CPU damage.
- **AMD branch prediction:** the app can treat "Windows 11 24H2+ (or 23H2 with KB5041587) on Zen 4/5" as a Windows-version check. It is a Windows default rather than a tweak.

### Gaps
- I found no AMD primary support page confirming the Balanced-plan requirement for X3D (only partner and secondary sources). There is no measured FPS cost of wrong-CCD scheduling in this research. It is widely reported as significant, but I have no number.
- I could not verify the size of the 24H2 branch-prediction gain from a primary review (HUB or TechPowerUp tables).

## 4. Resizable BAR / SAM, PCIe link speed, driver staleness, clean install

### Takeaway
ReBAR is **essential on Intel Arc**, where it is worth about 20–45%. On NVIDIA and AMD it is small or depends on the game, and it can be negative in some titles; NVIDIA manages this through a per-game allow-list. A ReBAR check is therefore high-value and evidence-backed, and it is missing from RigOptimizer's list. Driver staleness has a 2025–2026 example with real impact: an October 2025 Windows update cut FPS by about 50% in some games until an NVIDIA hotfix driver arrived.

### Cited Findings
- Arc A770 without ReBAR ran at 77% of its ReBAR performance at 1080p, 76% at 1440p and 80% at 4K, i.e. up to 24% lost — [Tom's Hardware](https://www.tomshardware.com/news/arc-a770-loses-25-percent-performance-without-resizable-bar). PCWorld measured losses of 25–50% across its suite, with one game falling to 55% — [PCWorld](https://www.pcworld.com/article/1343709/intel-arc-graphics-cards-7-vital-details.html)
- Hardware Unboxed found ReBAR/SAM results vary by platform and motherboard; for example, Gigabyte boards substantially outperformed others in Horizon Zero Dawn and Spider-Man Remastered. Even NVIDIA's allow-listed approach lost performance in a couple of titles — [SFF.net on HUB](https://smallformfactor.net/news/hardware-unboxed-discovers-resizable-bar-performance-issues/), [PCWorld](https://www.pcworld.com/article/394720/faster-gaming-frame-rates-for-free-resizable-bar-explained.html), [TechPowerUp thread on HUB test](https://www.techpowerup.com/forums/threads/sam-rebar-tested-hub-radeon-resizable-bar-benchmark-amd-intel-platform-performance.292995/)
- One quick test showed a 9.2% *loss* with ReBAR on in a specific title — [SFF.net](https://smallformfactor.net/news/quick-test-amd-resizable-bar-vs-intel-resizable-bar/)
- ReBAR requires UEFI/GPT boot (CSM off) and Above 4G Decoding; GPU-Z verifies it — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md)
- Windows 11 24H2/25H2 October 2025 update **KB5066835** introduced a bug that reduced FPS. A Digital Foundry benchmark showed about 50% drops before NVIDIA's hotfix driver. The advice was to update the GPU driver rather than uninstall the Windows update — [Tom's Hardware](https://www.tomshardware.com/pc-components/gpu-drivers/users-celebrate-50-percent-performance-gains-following-nvidia-hotfix-driver-patch-fixes-october-windows-11-cumulative-update-that-broke-performance-in-some-games), [Tom's Hardware UK](https://www.tomshardware.com/uk/pc-components/gpu-drivers/nvidia-releases-emergency-driver-update-for-windows-11-25h2-and-24h2-fixes-reduced-gaming-performance-driven-by-botched-windows-updates), [Notebookcheck](https://www.notebookcheck.net/Benchmark-shows-Windows-11-update-dropped-frame-rates-by-50-before-Nvidia-hotfix-driver.1170810.0.html)
- Microsoft released temporary and then permanent fixes for crashes and gaming issues from the August 2026 Patch Tuesday on 24H2/25H2, affecting ARC Raiders, MARVEL Tōkon and The Finals — [BleepingComputer](https://bleepingcomputer.com/news/microsoft/microsoft-rolls-out-fix-for-windows-11-crashes-gaming-issues), [BleepingComputer temp fix](https://bleepingcomputer.com/news/microsoft/microsoft-shares-temporary-fix-for-windows-11-gaming-issues)
- Regressions can also come from drivers. One user reported micro-stutter in DX9/11 titles on 25H2 with NVIDIA 581.94, fixed by rolling back to 581.80 (single report) — [Intel Community](https://community.intel.com/t5/Gaming-on-Intel-Processors-with/Frame-pacing-regression-with-Nvidia-driver-581-94-on-Intel/m-p/1727687). There were also anecdotal reports of rhythmic stutter after KB5077181 (Feb 2026) — [Notebookcheck](https://www.notebookcheck.net/Reddit-erupts-over-KB5077181-New-update-triggers-rhythmic-gaming-stutter.1228602.0.html)

### Inferences
- **Add a ReBAR check**, labelled **measured gain (Intel Arc: essential)** and **small / depends (NVIDIA/AMD)**. It is read-only: report the state and explain the BIOS steps (CSM off, Above 4G on, ReBAR on). For NVIDIA and AMD, do not promise a gain.
- **Add a driver-version check against a known-issues list**, rather than a plain "your driver is old" check. A hand-curated table pairing Windows build and KB with the minimum good driver (e.g. "KB5066835 needs NVIDIA hotfix or newer") targets real ~50% losses. The before/after PresentMon benchmark is the right way to confirm a driver change.
- **PCIe link speed check:** no source was found in this research. It is still plausible as a cheap, read-only fault check, for example a GPU running at x4 or Gen1 because of riser or slot problems. Mark it as "documented mechanism, no magnitude found".
- **"Clean install" (DDU):** no measured evidence was found that a clean install improves performance on a healthy system. Treat it as a repair for driver corruption or vendor switches only, not as a tweak.

### Gaps
- I found no 2024–2026 ReBAR on/off averages for RTX 40/50 or RX 7000/9000 (HUB's 50-game data was not retrievable).
- I found no measured source on PCIe link-width or generation problems in gaming, nor any controlled test of DDU clean install against an upgrade install.

## 5. Timer resolution, MMCSS/SystemResponsiveness, Win32PrioritySeparation, Nagle/TCP, NetworkThrottlingIndex, HPET/bcdedit

### Takeaway
Most of these are myths for FPS, or are already handled by the OS. Since Windows 10 2004, timer resolution is per-process, and games request their own. On Windows 11 it is not even guaranteed for minimised or occluded windows. Turning NetworkThrottlingIndex off *raised* NDIS DPC latency in djdallmann's test. Win32PrioritySeparation values above 0x3F simply wrap to documented ones. The bcdedit timer switches have no FPS benefit documented by these sources, and forcing HPET is widely reported as harmful. RigOptimizer should **avoid** all of these and keep its "repair harmful settings left by other tools" feature aimed at them.

### Cited Findings
**Timer resolution**
- Since Windows 10 2004, a process raising the timer resolution no longer affects other processes ("Great Rule Change"). The `GlobalTimerResolutionRequests=1` key (Session Manager\kernel) exists only in **Windows 11+ / Server 2022+**. On Windows 10 21H2 it does nothing: with 0.5 ms requested, Sleep(1) still slept about 15.5 ms — [PC-Tuning research.md](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/docs/research.md)
- On Windows 11 22H2 with the key set, Sleep(1) took about 1.5 ms. But "starting with Windows 11, if a window-owning process becomes fully occluded, minimized, or otherwise invisible or inaudible … Windows does not guarantee a higher resolution". The calling process must opt out with `SetProcessInformation(... PROCESS_POWER_THROTTLING_IGNORE_TIMER_RESOLUTION)` — [PC-Tuning research.md](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/docs/research.md)
- The repository author says the global key "should only be used for debugging purposes" — [valleyofdoom/TimerResolution](https://github.com/valleyofdoom/TimerResolution)
- Micro-adjusting helped Sleep(1) precision only: 0.507 ms gave about 1.012 ms against about 1.497 ms at 0.500 ms. Out of 30+ testers this was reproducible for most, but not all; one laptop needed 0.600 ms. There was no FPS or input-latency measurement — [PC-Tuning research.md](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/docs/research.md)
- A popular GitHub tweak set tells users to apply a 0.508 ms global timer with Process Lasso, with no measurements given — [NicholasBly/Windows-11-Latency-Optimization](https://github.com/NicholasBly/Windows-11-Latency-Optimization/blob/main/Latency%20Tweaks.reg)

**Win32PrioritySeparation**
- The kernel reads only the low 6 bits, so any value above 0x3F maps to a documented value. For example, 0xFFFF3F91 behaves like long, variable, 2:1. The default 0x2 is short, variable, 3:1. The quantum table changed in Windows 11 24H2 — [PC-Tuning research.md](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/docs/research.md); full table — [djdallmann CSV](https://raw.githubusercontent.com/djdallmann/GamingPCSetup/master/CONTENT/RESEARCH/FINDINGS/win32prisep0to271.csv)

**NetworkThrottlingIndex / interrupt moderation / RSS**
- Disabling NetworkThrottlingIndex "does not improve DPC latency". The default (10) kept NDIS.sys DPC latency *lower* than disabled, even below the throttle limit. It may only raise throughput above roughly 10,000 packets/s. Note: the source says "~15 Mbps" for that limit at 1500-byte MTU, which actually works out to about 120 Mbit/s — [djdallmann NETWORK research](https://raw.githubusercontent.com/djdallmann/GamingPCSetup/master/CONTENT/RESEARCH/NETWORK/README.md)
- Interrupt moderation (Intel I225, 900 Mbps TCP, Win10 1909): less moderation gives more interrupts and lower DPC latency. Measured interrupt counts:

  | Setting | Interrupts |
  | --- | --- |
  | Extreme | 92k |
  | Medium | 180k |
  | Minimal | 640k |
  | Off | 2.65M |

  This was measured at 900 Mbps bulk load, not game traffic — [djdallmann NETWORK research](https://raw.githubusercontent.com/djdallmann/GamingPCSetup/master/CONTENT/RESEARCH/NETWORK/README.md)
- RSS: with simulated Valorant traffic (~300 kb/s), only one CPU handled the network DPCs and ISRs, and at most two RSS queues are used in matches. Extra queues do no harm — [PC-Tuning research.md](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/docs/research.md)

**MMCSS / SystemResponsiveness**
- djdallmann's research covers which processes register with MMCSS and the "Games" task, whether NoLazyMode or AlwaysOn exist, and what happens above 50 or at 100 for SystemResponsiveness. The index lists these questions; I did not retrieve the answers — [djdallmann research index](https://raw.githubusercontent.com/djdallmann/GamingPCSetup/master/CONTENT/RESEARCH/README.md)

**HPET / bcdedit**
- Windows uses the *default* TscSyncPolicy (HalpTscSyncPolicy=0), not "enhanced" as commonly claimed — [PC-Tuning research.md](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/docs/research.md). djdallmann studied the HAL event provider output for useplatformclock and useplatformtick combined with BIOS HPET — [djdallmann research index](https://raw.githubusercontent.com/djdallmann/GamingPCSetup/master/CONTENT/RESEARCH/README.md)

**Nagle / TCPNoDelay**
- I found no measured source in this research.

### Inferences
- **Avoid as tweaks:** global timer resolution, GlobalTimerResolutionRequests, Win32PrioritySeparation "magic values", NetworkThrottlingIndex=0xFFFFFFFF, SystemResponsiveness=0, Nagle/TCPAckFrequency, and the bcdedit `useplatformclock`, `useplatformtick` and `disabledynamictick` switches. Where measured, these are placebo (Win32PrioritySeparation wrap-around) or counter-productive (NetworkThrottlingIndex). Timer resolution is game-controlled since 2004.
- **Keep and extend "repairs of harmful settings left by other tweak tools".** Concrete detectable leftovers include:
  - `bcdedit useplatformclock=true` (forced HPET)
  - `disabledynamictick yes`
  - NetworkThrottlingIndex set to FFFFFFFF
  - non-default Win32PrioritySeparation
  - SystemResponsiveness 0
  - GlobalTimerResolutionRequests=1
  - processor idle states disabled
  - MPO OverlayTestMode=5 when no flicker symptom exists
  - Each repair should restore the Windows default and record the previous value for undo.
- Nagle tweaks are not applicable to most modern games, which use UDP. That is an inference; this research did not source it.

### Gaps
- I found no FPS, frame-time or click-to-photon measurements for any of these on Windows 11 24H2/25H2.
- I found no measured source on forced-HPET (useplatformclock) FPS cost; it is widely reported, but I did not retrieve a benchmark.
- MMCSS findings were not retrieved; only the question list was.

## 6. Mouse: Enhance pointer precision, polling rate, USB selective suspend

### Takeaway
Enhance pointer precision does not affect modern games that use raw input. It is a desktop comfort setting, so label it **comfort**. 8000 Hz polling has repeated user reports of stutter and CPU load, so it is a reasonable **symptom check**, but I found no rigorous measurement. Turning off USB selective suspend is a documented reliability step and only situational for performance.

### Cited Findings
- "Modern games use raw input events which is unaffected by pointer acceleration", so disabling Enhance pointer precision is mainly for 1:1 desktop input — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md)
- Users report severe game stutter with a Logitech Superlight 2 at 8000 Hz, fixed by switching to 1000 Hz — [overclock.net](https://www.overclock.net/threads/logitech-superlight-2-mouse-at-8000-hz-causing-severe-game-stutter-fixed-by-switching-to-1000-hz.1819798/)
- Another user found 8000 Hz caused FPS drops when flicking, with disconnects on front-panel case USB ports but stability on rear motherboard ports. Another commenter reports clearly visible idle CPU load at higher polling on a 5900X — [Linus Tech Tips](https://linustechtips.com/topic/1527377-8000hz-polling-rate-causing-stutters-and-fps-drops-when-flicking-with-mouse-help/)
- PC-Tuning disables "Allow the computer to turn off this device to save power" for all devices through `MSPower_DeviceEnable` — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md). djdallmann researched USB controller interrupt moderation defaults across Windows versions — [djdallmann research index](https://raw.githubusercontent.com/djdallmann/GamingPCSetup/master/CONTENT/RESEARCH/README.md)

### Inferences
- **Enhance pointer precision:** keep it as a **comfort** item, never as a gain.
- **Add a "high-polling device" advisory:** if an 8 kHz or 4 kHz mouse or keyboard is detected and the benchmark shows frame-time spikes, suggest testing at 1000–2000 Hz and using a rear motherboard port rather than a front-panel or hub port. Label it **small / depends**.
- **USB selective suspend:** treat it as a reliability fix for devices that disconnect, not a performance tweak.

### Gaps
- I found no controlled measurement (e.g. Blur Busters or RTINGS) of the CPU or frame-time cost of 8 kHz polling on current CPUs.

## 7. Windows 11 24H2/25H2-specific changes: branch prediction, Auto SR, DirectStorage, Advanced Shader Delivery

### Takeaway
- **24H2's AMD branch-prediction change** is real but uneven by game; it is a Windows default once the system is updated.
- **Auto SR** is limited to Arm Copilot+ PCs (Snapdragon X/X2) and the ROG Xbox Ally X. It is irrelevant to most desktop users.
- **Advanced Shader Delivery** (Win11 24H2+, Xbox PC app games) removes first-launch shader compilation, which is relevant to RigOptimizer's "keep the DX shader cache" item.
- **The update-regression risk is real:** Oct 2025 (about 50% FPS loss until a driver fix) and Aug 2026 (crashes and gaming issues).

### Cited Findings
- Branch-prediction optimisation for Zen 4/Zen 5: shipped in 24H2, backported to 23H2 as KB5041587, up to double-digit gains in some games — [Wccftech](https://wccftech.com/amd-branch-prediction-optimization-ryzen-9000-7000-cpus-available-windows-11-23h2/)
- Auto SR requirements:
  - Copilot+ PC with Snapdragon X or X2 and Hexagon NPU, or ROG Xbox Ally X (Insider, docked).
  - Windows 11 24H2+, a 1080p+ display, and current GPU and NPU drivers.
  - Supports most DX11/DX12 games on emulated x64 or Arm64. It does **not** support x86-only titles, DX9, Vulkan, OpenGL or 10-bit formats.
  - [Microsoft Support: Automatic Super Resolution](https://support.microsoft.com/en-gb/windows/automatic-super-resolution-5d6d95fa-cc02-4673-b62c-2c50f06385aa), [DirectX blog 2024](https://devblogs.microsoft.com/directx/step-forward-for-gaming-on-arm-devices-2024)
- Advanced Shader Delivery:
  - Shaders are precompiled and delivered with the game as a State Object Database, so in-game compile time is "effectively reduced to zero".
  - It is self-service for every developer shipping Xbox PC (DX12) games (Nov 2026).
  - The compiler requires Windows 11 24H2+ and Gaming Services 37.113.11003.0+.
  - Microsoft claimed up to 85% less initial load time at launch.
  - [Microsoft Game Dev, Nov 2026](https://developer.microsoft.com/en-us/games/articles/2026/11/great-games-that-load-faster-with-advanced-shader-delivery/), [Xbox Support](https://support.xbox.com/en-US/help/games-apps/game-setup-and-play/advanced-shader-delivery), [AMD GPUOpen](https://gpuopen.com/advanced-shader-delivery-compiler/), [Overclockers forum](https://www.overclockers.com/forums/threads/directx-speeds-up-game-loads-up-to-10x-with-new-advanced-shader-compiling-introducing-advanced-shader-delivery.807293/)
- Update regressions: KB5066835 (Oct 2025) and the August 2026 Patch Tuesday — see section 4 for sources.
- "Xbox Mode" is a separate 2026 Windows 11 feature. Notebookcheck found it uses less RAM than stock Windows 11 but gives no more gaming performance; tech4gamers claims gains — [Notebookcheck](https://www.notebookcheck.net/Windows-11-Xbox-mode-uses-less-RAM-vs-stock-Windows-11-but-it-doesn-t-result-in-more-gaming-performance.1322584.0.html), [tech4gamers](https://tech4gamers.com/windows-11-xbox-mode-gaming-gains/) (conflicting)

### Inferences
- **Windows build and known-issues check:** report the build, list known gaming regressions for it, and say which fix applies (a newer cumulative update or a driver). This never touches Windows Update; it only informs, which matches RigOptimizer's constraints.
- **Shader cache item:** add a note that Advanced Shader Delivery games (Xbox PC app, 24H2+) depend on Gaming Services being current. Keeping the DX shader cache still matters for non-ASD titles.
- **Auto SR:** show it only on Arm Copilot+ or Ally X hardware.
- **Xbox Mode:** the evidence conflicts. If it is mentioned at all, label it "comfort / depends" pending a measured test.

### Gaps
- **DirectStorage readiness:** no sources were retrieved. Requirements (NVMe, GPU decompression, BypassIO) and measured gains are not covered here.
- I found no measured results on 25H2-specific performance changes other than regressions.

## 8. Storage, RAM, laptops, and high-impact problem detectors (DPC latency, WHEA, thermals, JEDEC RAM, 60 Hz)

### Takeaway
The highest-value additions are **read-only fault detectors**, not tweaks:
- Intel microcode below 0x12B.
- X3D parking chain broken.
- ReBAR off on Arc.
- Known-bad Windows build or driver pair.
- High-polling device stutter.
- Leftover harmful tweaks.

The RAM, refresh-rate, dGPU and power-mode checks RigOptimizer already has are well chosen. For RAM, XMP is a gain, but PC-Tuning notes that XMP alone neither tunes subtimings nor guarantees stability. Page-file and standby-list tweaks have no measured support here.

### Cited Findings
- PC-Tuning: tuning RAM frequency and timings manually gives "a significant performance improvement". XMP "does not tune many timings nor does it guarantee stability" — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md), citing [kingfaris.co.uk](https://kingfaris.co.uk/blog/intel-ram-oc-impact)
- Page file: Windows sometimes puts the page file on a secondary HDD. The fix is to set it to "system managed" on an SSD and remove it from other drives. There is no recommendation to disable or shrink it — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md)
- Standby list: PC-Tuning has no guidance on clearing the standby list (query returned nothing) — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md)
- DPC/ISR latency is measured with xperf (`xperf-dpcisr.bat`) or valleyofdoom's `xtw`, which also show which CPU services each driver — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md). NIC DPC latencies are typically ≤1–2 µs on Intel and ≤4 µs (up to ≤32 µs) on Realtek — [djdallmann NETWORK](https://raw.githubusercontent.com/djdallmann/GamingPCSetup/master/CONTENT/RESEARCH/NETWORK/README.md)
- VBS silently comes back when BIOS virtualization is re-enabled — [PC-Tuning README](https://raw.githubusercontent.com/valleyofdoom/PC-Tuning/main/README.md)
- Laptops: performance power plans can make thermally limited laptops throttle harder (search summary) — [switchbladegaming](https://www.switchbladegaming.com/game-settings/best-power-plan-gaming/)
- Raptor Lake instability shows up as shader-compilation failures and crashes at game launch — [FlowUP](https://www.flowup.shop/en_GB/blog/blog-news-12/the-problems-of-instability-in-intel-processors-are-over-255). This suggests WHEA and crash-log reading is a useful companion check (inference).

### Inferences

#### Verdict matrix
| Item | Verdict | Magnitude (where measured) | Conditions | Recommended label / action |
| --- | --- | --- | --- | --- |
| HAGS | Situational (requirement) | ~0% avg; +12% on a GTX 1650S in one game (2020) | Needed for DLSS FG | "Windows default / required for frame gen"; never claim FPS |
| Optimizations for windowed games | Real (latency, documented) | Not quantified | DX10/11 windowed/borderless | Keep ON; pairs with VRR item |
| Game Mode | Situational | ±5% avg, ±13% 1% lows by game | Required for X3D parking | Small/depends; never disable on dual-CCD X3D |
| MPO disable | Situational (fault fix) | n/a | Only with flicker/stutter | Symptom-gated repair, reversible |
| VBS/HVCI | Real cost, inform only | ~2–5% avg typical, up to ~10%/15% 1% lows on 4090 | Auto-enabled from Oct/Nov 2026; Vanguard requires HVCI | Inform; detect re-enable; never toggle |
| Ultimate/High Performance plan | Placebo to small; harmful on X3D dual-CCD and hot laptops | 0–3% desktop (weak sources) | Balanced required for X3D | Relabel; add X3D warning |
| X3D parking chain | Real (documented) | Not found here | 7900X3D/7950X3D/9900X3D/9950X3D | **New check** |
| Intel microcode ≥0x12B/0x12F | Real (stability) | Perf within run-to-run (Intel); about -2% content creation (Puget) | 13th/14th gen desktop | **New check**; BIOS-update advice |
| ReBAR | Real on Arc; situational on NV/AMD | Arc −20 to −45% without | UEFI, Above 4G | **New check** |
| Driver/build known-issues | Real | ~50% loss (KB5066835 before hotfix) | 24H2/25H2 | **New check** |
| Timer resolution global | Placebo/myth (per-process since 2004) | Sleep precision only | Win11 occlusion rules | Avoid; repair leftovers |
| NetworkThrottlingIndex off | Harmful/placebo | Raised NDIS DPC latency | n/a | Avoid; repair leftovers |
| Win32PrioritySeparation values | Placebo (wraps to 6 bits) | n/a | Table changed in 24H2 | Avoid; repair leftovers |
| useplatformclock/disabledynamictick | Avoid (no evidence of gain) | Not measured here | n/a | Repair leftovers |
| Enhance pointer precision | Comfort | None in raw-input games | Desktop only | Comfort |
| 8 kHz polling | Situational (fault) | User reports of stutter | Front-panel ports worse | **New advisory** |
| Page file disable / standby-list cleaners | No evidence | n/a | n/a | Avoid; keep system-managed on SSD |
| Advanced Shader Delivery | Real (load time) | Up to 85% less initial load (MS claim) | Win11 24H2+, Xbox PC games | Inform; keep Gaming Services updated |
| Auto SR | Situational | n/a | Arm Copilot+/Ally X only | Hardware-gated |

#### Gaps in RigOptimizer's current list (evidence-backed)
1. Intel 13th/14th gen desktop microcode revision check (below 0x12B means BIOS update to 0x12F+).
2. AMD dual-CCD X3D chain check: driver present, Game Mode on, Game Bar present and not decluttered, Balanced plan.
3. ReBAR / SAM status, critical on Intel Arc.
4. Windows build and GPU driver known-regression table (e.g. KB5066835 needs the NVIDIA hotfix).
5. Memory Integrity state-change detection after the Oct/Nov 2026 auto-enable, inform only, with the anti-cheat matrix shown.
6. Presentation-mode readout from PresentMon (e.g. "Composed: Flip" in a DX11 borderless game means enable Optimizations for windowed games).
7. High-polling input-device stutter advisory.
8. A wider "harmful leftover" repair list (bcdedit timers, NetworkThrottlingIndex, Win32PrioritySeparation, GlobalTimerResolutionRequests, idle-states-disabled, unsolicited MPO disable).
9. Page file misplaced on an HDD (documented).
10. DPC/ISR latency outlier detection (xtw/xperf style) and WHEA error-log reading. Both are plausible high-impact fault detectors, but I have no measured magnitudes for them here.

### Gaps
- I found no sources in this research for:
  - TRIM status checks
  - NVMe on chipset vs CPU lanes
  - DirectStorage readiness
  - MUX switch and Advanced Optimus measured gains
  - battery vs AC FPS deltas
  - WHEA-error prevalence
  - overheating-throttle detection thresholds
  - RAM at JEDEC vs XMP FPS deltas (only PC-Tuning's qualitative "significant")
  - 60 Hz desktop misconfiguration rates
- These are standard and very likely worthwhile checks, but the report should not attach numbers to them from this research.
- Firecrawl credits ran out and xda-developers.com was blocked, so several items rely on snippets or secondary summaries.
