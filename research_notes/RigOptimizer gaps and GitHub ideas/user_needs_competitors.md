# RigOptimizer: user needs, distrust triggers, competitors and gaps (research as of 2026-11-29)

Method note: 16 tool calls (web search + page scrapes). Reddit pages could not be scraped (the scraper does not support reddit.com), so Reddit evidence below is limited to **search-result titles and snippets**. Treat it as indicative of the themes, not as quantified sentiment. Where a source date could not be confirmed it is marked "date unverified"; clearly older material is marked "(older)".

## 1. What gamers complain about and ask for in optimizer tools

### Takeaway
The dominant community view on Reddit is that optimizer apps are "at best placebo, at worst malware". The recurring asks are "does it actually raise FPS on my low-end PC?" and "is it safe and reversible?". Distrust centres on antivirus flags, "destroyed my PC" stories and debloat scripts that break Windows features or updates. Those are exactly the failure modes RigOptimizer's restore point, undo and evidence labels address. The catch is that the "placebo" prior applies to RigOptimizer too until it shows measured proof.

### Cited Findings
- On r/buildapc, a thread titled "Are apps like Hone actually useful on low-end PCs? Best free alternatives?" drew a top-snippet reply: "Every single one I've seen is at best placebo. And at worst, straight up malware. Keep your drivers up to date, don't install a billion programs..." (date unverified, likely 2026). Low-end-PC owners are the people asking, and the reply is the community's default answer. — [r/buildapc](https://www.reddit.com/r/buildapc/comments/1qkra1z/are_apps_like_hone_actually_useful_on_lowend_pcs/)
- Legitimacy questions recur: "is hone.gg LEGIT. the pc optimizer... Ive seen so many reddit posts saying its legit and not legit" — [r/pchelp](https://www.reddit.com/r/pchelp/comments/1ne6s5e/is_honegg_legit_the_pc_optimizer/); "My experience with hone.gg" — [r/pcmasterrace](https://www.reddit.com/r/pcmasterrace/comments/1pf8i02/my_experience_with_honegg/)
- Strong negative posts: "Don't use Hone optimizer... Hone destroyed my pc. They are 99% bs." — [r/pcmasterrace](https://www.reddit.com/r/pcmasterrace/comments/1ovf2mi/dont_use_hone_optimizer/); "HoneCtrl or Hone.gg is apparently a virus... It was flagged..." (older, ~2023) — [r/pcmasterrace](https://www.reddit.com/r/pcmasterrace/comments/150nx45/honectrl_or_honegg_is_apparently_a_virus/)
- Hone's own subreddit has to address AV detections: "The entire Hone app and its optimizations are all digitally signed to ensure your safety... Hone was detected as a Virus/Malware by my Anti-Virus." Even a signed, funded competitor fights AV-flag distrust. — [r/hone](https://www.reddit.com/r/hone/hot/)
- Defenders lean on reversibility. On r/FortniteBR: "You're very safe to use Hone... you can revert the settings to how your system was before". Undo is the trust argument users themselves make. — [r/FortniteBR](https://www.reddit.com/r/FortniteBR/comments/1krz9eu/is_hone_epic_games_version_legit_and_safe_to_use/)
- Debloat scripts break things, and users post about it:
  - "Chris Titus debloat gone wrong... it just crashed and now i got an infinite loading screen" — [r/WindowsHelp](https://www.reddit.com/r/WindowsHelp/comments/1x7q1sq/chris_titus_debloat_gone_wrong/)
  - "After using Chris Titus WinUtil to debloat Windows, my Taskbar Calendar doesnt open anymore" — [r/pcmasterrace](https://www.reddit.com/r/pcmasterrace/comments/1wmc478/after_using_chris_titus_winutil_to_debloat/)
  - "Broken Windows Update" (WinUtil GitHub issue #644; older) — [GitHub](https://github.com/ChrisTitusTech/winutil/issues/644)
- Game boosters are widely seen as no-ops:
  - "I've been using RazerCortex for a couple of months and I haven't seen any improvements" — [r/pcmasterrace](https://www.reddit.com/r/pcmasterrace/comments/1k0zlth/razer_cortex_yes_or_no/)
  - Guru3D: "Does Razer Cortex/Game/System 'Booster' actually work?" (older) — [Guru3D](https://forums.guru3d.com/threads/does-razer-cortex-game-system-booster-actually-work.428573/)
  - Steam user: "It mostly just frees up your ram a little bit" — [Steam](https://steamcommunity.com/discussions/forum/11/3183488224894755636/)
- YouTube has a whole "PC optimization myths & placebo's" genre, with a "Game Boosters" chapter — [YouTube](https://www.youtube.com/watch?v=v8lmikuuO_4)
- Low-spec demand is real. Example (older, 2021): an i3-5005U / HD 5500 / 8GB laptop user asks whether optimizer software can fix Valorant dropping from 50 to 30 FPS. That is a stutter/consistency complaint, not an average-FPS one. — [r/lowspecgamer](https://www.reddit.com/r/lowspecgamer/comments/ohztpd/can_gaming_optimizer_software_help_me/)
- Generic store "boosters" still market discredited tweaks. One Microsoft Store listing advertises "Boost FPS by disable HPET and clean memory" and "Optimize network for lag reduce". — [Microsoft Store](https://www.microsoft.com/en-ge/p/optimize-game-booster-fps-booster-lag-reduce/9nx3nfqhd8dx)

### Inferences
- The asks fall into four groups: (a) honest answers on whether it helps *my* hardware, (b) stutter and 1%-low consistency on low-end PCs and laptops, (c) safety and undo, (d) per-game settings. RigOptimizer's before/after PresentMon benchmark with confidence margins answers (a) directly. Few competitors appear to offer it; see section 2.
- "Placebo" is the default prior. A credible "this tweak did nothing on your PC, and we reverted it" outcome may build more trust than any FPS claim.
- The debloat failure modes (broken calendar, Windows Update, boot loops) support RigOptimizer's "never touches Windows Update" rule. This is worth marketing explicitly against WinUtil-style scripts.

### Gaps
- I could not read Reddit thread bodies or vote counts, so there is no quantified ranking of requests, such as how often input latency, network/ping, driver updates or laptop thermals come up.
- I did not mine GitHub issues for Hone, Win11Debloat or Optimizer by hellzerg beyond one WinUtil issue.
- No YouTube comment mining was possible.

## 2. Competitors: features, pricing, privacy and controversies

### Takeaway
The market splits four ways:
- **Subscription "FPS boosters" with influencer marketing.** Hone: $39.99/yr, freemium capped at 10 optimizations, ads, distributed via Overwolf.
- **Free OEM and vendor tools.** NVIDIA App, Razer Cortex.
- **Legacy "PC cleaner" suites.** IObit Advanced SystemCare, flagged as a PUP by Malwarebytes and others.
- **Free OSS debloat scripts.** WinUtil: trusted for openness but known to break things.

Process Lasso's one-time lifetime licence is the clearest model of an indie utility that has stayed trusted for over 20 years.

### Cited Findings
**Hone.gg**
- Pricing: Premium is "$3.33/month, $39.99 billed yearly. Renews yearly until canceled". Pricing "depends on your region". There is a free trial for new Premium members.
- Free tier: "10 optimizations, one extra optimization per referral, up to 15", Balanced Game Mode only, "Ads are shown".
- Premium adds unlimited optimizations, Premium-only optimizations, Custom and Performance Game Mode, Premium game presets, "Boost-Ups" (scheduled grouped tasks), no ads and priority support.
- The free download link goes through `download.overwolf.com`, so Hone is distributed as an Overwolf app.
- The page now hedges: "No fixed performance result applies to every PC" and "Hone applies reversible Windows and game optimizations".
- Source for all of the above — [Hone Premium](https://hone.gg/premium)
- Marketing leans on esports and creator testimonials. Most are Fortnite pros (XSET, Elite Esports, Dignitas), for example "up to 45% FPS increase". The homepage also highlights Valorant optimization. — [hone.gg](https://hone.gg/)
- The Epic Games Store listing claims benchmark FPS boosts: "Valorant +51%; Fortnite +36%..." — [Epic Games Store](https://store.epicgames.com/p/hone-b51a2d)
- Hone has per-game landing pages (SEO), e.g. "Fortnite Optimizer – FPS Booster for PC... cut PC-side causes of ping spikes" — [hone.gg/game/fortnite](https://hone.gg/game/fortnite)
- Trustpilot: an AI summary of 544 reviews says reviewers "overwhelmingly had a great experience". This sharply contrasts with Reddit sentiment. — [Trustpilot](https://www.trustpilot.com/review/hone.gg)
- Esports-media coverage is favourable: "Is Hone worth it? An honest look..." from Elite Esports. Elite Esports is also a Hone testimonial org, so this is a potential conflict of interest. — [eliteesports.gg](https://eliteesports.gg/news/is-hone-worth-it); [hone.gg](https://hone.gg/)

**Razer Cortex**
- Free. Marketed as "Game Booster For PC and Laptops... boosts your system performance for higher framerates and faster load times". — [Razer](https://www.razer.com/cortex)
- Users report mostly no visible improvement; see section 1.

**NVIDIA App (Game Optimizer, successor to GeForce Experience "Optimal settings")**
- XDA (Feb 24, 2026): "The NVIDIA App's Game Optimizer is genuinely magic, and it's not appreciated enough... It has beaten manual tweaking and online guides multiple times." Only the headline and dek were retrievable. — [XDA](https://www.xda-developers.com/the-nvidia-apps-game-optimizer-is-not-appreciated-enough/)
- Older community view (GFE era): "It's usually not the best, better to tune yourself" — [Steam/Cyberpunk 2077 (older)](https://steamcommunity.com/app/1091500/discussions/0/4129305318295732843/); "What is the point in the Geforce Experience Optimal Settings?" — [r/nvidia (older, 2019)](https://www.reddit.com/r/nvidia/comments/at2mp1/what_is_the_point_in_the_geforce_experience/); "What does... 'Optimise' button optimise for?" — [Arqade](https://gaming.stackexchange.com/questions/409843/what-does-nvidia-geforce-experiences-optimise-button-optimise-for)

**IObit Advanced SystemCare**
- Malwarebytes detects it as "PUP.Optional.AdvancedSystemCare" — [Malwarebytes](https://www.malwarebytes.com/blog/detections/pup-optional-advancedsystemcare)
- ESET and Panda reportedly also list it. The IObit–Malwarebytes dispute dates to at least 2010 (older). — [SecurityBrief](https://securitybrief.com.au/story/iobit-malwarebytes-spat-continues-legitimate-program-blacklisted-pup)
- Users complain about unclosable ad pop-ups — [r/assholedesign](https://www.reddit.com/r/assholedesign/comments/yl58yq/advanced_systemcare_contains_a_trojan_virus_which/)
- One user reports it deleting about 100 GB of MSFS official content (older). This "cleaner deletes game files" story directly supports RigOptimizer's "never touches game files" rule. — [MSFS forums](https://forums.flightsimulator.com/t/beware-iobit-advanced-systemcare-software-it-destroys-your-msfs-installation/493431)
- Paying users can't install it because Malwarebytes quarantines it — [IObit forums](https://forums.iobit.com/topic/18485-why-does-malwarebytes-keeps-quarantining-advanced-systemcare-15-pro/)

**Process Lasso (Bitsum)**
- Free indefinitely, with a startup reminder. "Pro unlocks everything, with a lifetime license that is a one-time payment."
- Pro-only features: CPU Limiter, Watchdog, Keep Running, timer resolution at boot, per-app power profiles, automatic updates, older versions and premium support.
- Positioning: "Independent Windows software since 2002", and "Your purchase directly funds the continued development".
- Source (page modified 2026-11-10) — [Bitsum](https://bitsum.com/process-lasso-free-vs-pro/)
- Counterpoint: a Steam user wrote, "My licence mysteriously stopped and I thought it was a lifetime licence... Now it is subscription only. I do not trust it." This conflicts with Bitsum's current "lifetime, one-time" page and may reflect an older licensing change or a misunderstanding. Changing licence terms visibly costs trust. — [Steam](https://steamcommunity.com/discussions/forum/11/2254560552287106204/)

**WinUtil (Chris Titus Tech, free OSS)**
- The 2026 version "Removes AI integrations, bloatware, and pre-installed apps from the Windows image" — [christitus.com (2026)](https://christitus.com/winutil-in-2026/)
- It publishes a Known Issues page covering PowerShell execution-policy blocks and PowerShell 7 errors — [WinUtil Known Issues](https://winutil.christitus.com/knownissues/)
- Breakage reports are in section 1.

### Inferences
- Hone is the closest direct competitor: gamer-branded, per-game, reversible, Fortnite/Valorant-centred. Its weak points match RigOptimizer's strengths:
  - Overwolf distribution and ads, against RigOptimizer's "no telemetry".
  - A paywall after 10 optimizations.
  - Large marketing FPS claims (+51% Valorant) with no per-user verification, against RigOptimizer's per-user PresentMon before/after with confidence margins.
- "Removing AI integrations" (Copilot/Recall) is a 2026 debloat selling point that WinUtil markets. RigOptimizer's declutter could offer a safe, reversible version, while still not touching Defender or Update.

### Gaps
- Not researched in this pass: AMD Software HYPR-RX, Intel PresentMon app, CCleaner Performance Optimizer pricing, Ashampoo, Win11Debloat, GameBoost-type paid services, YouTuber "FPS boost packs", Outplayed/Overwolf privacy terms, Microsoft Store ratings, and Razer Cortex telemetry.
- Hone's telemetry and privacy policy was not read.
- I don't have Hone's monthly price, only the yearly ($39.99).
- I found no tech-press (PCWorld, Tom's Hardware, How-To Geek, PC Gamer) 2025–26 reviews of optimizers in this pass.

## 3. Per-game settings guidance and open data

### Takeaway
NVIDIA's Game Optimizer is the only widely shipped per-GPU "optimal settings" product. It gets 2026 praise from XDA alongside a long history of "tune it yourself" scepticism, and it only covers NVIDIA GPUs. PCGamingWiki has a free Cargo/MediaWiki API. Since August 2026 it includes a GameData table with config-file and save locations per game. That makes it a realistic open data source for "find and back up this game's config file", but not for recommended settings values.

### Cited Findings
- PCGamingWiki API changelog:
  - "August 22, 2026: A new Cargo table, GameData, have been created that gets automatically populated by paths and details to the location of configuration files and save game data." It can be queried via the MediaWiki API (`action=cargoquery&tables=Game,GameData...where=Game.Steam_AppID HOLDS ...`).
  - "September 21, 2026: Cargo queries case-insensitive again."
  - Other tables, e.g. Video, expose fields like 4K, HDR and ultrawide support.
  - Source — [PCGamingWiki:API](https://www.pcgamingwiki.com/wiki/PCGamingWiki:API)
- Config paths are documented per platform (Steam, Epic, EA app, Microsoft Store, GOG, Ubisoft Connect) in a structured template — [PCGamingWiki editing guide](https://www.pcgamingwiki.com/wiki/PCGamingWiki:Editing_guide/Game_data)
- NVIDIA App Game Optimizer is praised in 2026 — [XDA](https://www.xda-developers.com/the-nvidia-apps-game-optimizer-is-not-appreciated-enough/). Older GFE scepticism is cited in section 2.
- Hone sells "Premium game presets" ("Save or import grouped settings for supported games") — [Hone Premium](https://hone.gg/premium)

### Inferences
- RigOptimizer gap: AMD and Intel GPU owners, and anyone not using the NVIDIA App, lack a per-game settings advisor. RigOptimizer could stay read-only and honest here:
  - locate the config file via PCGamingWiki GameData
  - back it up
  - show the current settings
  - suggest settings with an evidence label, then verify them with its own PresentMon before/after
- PCGamingWiki is CC BY-NC-SA licensed (my prior knowledge, not verified in this pass). Check the licence before using its data commercially, and attribute it.
- Competitive-shooter config files sit next to anti-cheat-protected games. RigOptimizer's "never touches game files" rule may conflict with writing config files. A "show and suggest; the user applies it in-game" model keeps the promise.

### Gaps
- I did not verify whether PCGamingWiki's licence permits use in a monetised app.
- I did not research community config sources (e.g. per-game "competitive settings" databases such as prosettings.net).
- I did not verify whether NVIDIA App covers BO7 or Battlefield 6.

## 4. Games, regions and languages driving demand

### Takeaway
The evidence points to Fortnite and Valorant as the core marketing games for optimizers. Hone's testimonials and claims are almost all Fortnite and Valorant, and Hone has an Epic Games Store listing. Low-end PCs and laptops are where people ask whether optimizers help. I found no hard data on regions or UI languages.

### Cited Findings
- Hone testimonials are overwhelmingly Fortnite pros and creators. Its EGS listing headlines Valorant +51% and Fortnite +36%. — [hone.gg](https://hone.gg/); [Epic Games Store](https://store.epicgames.com/p/hone-b51a2d)
- Low-end questions:
  - r/buildapc "useful on low-end PCs?" — [r/buildapc](https://www.reddit.com/r/buildapc/comments/1qkra1z/are_apps_like_hone_actually_useful_on_lowend_pcs/)
  - r/lowspecgamer, a laptop playing Valorant (older) — [r/lowspecgamer](https://www.reddit.com/r/lowspecgamer/comments/ohztpd/can_gaming_optimizer_software_help_me/)
  - Razer Cortex explicitly markets "PC and Laptops" — [Razer](https://www.razer.com/cortex)
- Hone prices by region ("Premium pricing depends on your region"), which suggests a meaningful audience outside the US. — [Hone Premium](https://hone.gg/premium)

### Inferences
- RigOptimizer's anti-cheat readiness checks cover CoD, Battlefield 6 and Valorant, but not Fortnite, the game the market leader centres on. Adding Fortnite (Easy Anti-Cheat) and possibly CS2 / Apex / Roblox would cover the games with the most optimizer search demand.

### Gaps
- No data found on regional demand (e.g. Brazil, India, SEA, Turkey, Eastern Europe) or which UI languages matter. This needs Google Trends, competitors' language lists, or Steam hardware survey language data.

## 5. Monetisation and trust models for small indie utilities

### Takeaway
Two working templates:
- **Process Lasso:** free forever with a nag, plus a one-time lifetime Pro licence; independent since 2002.
- **Hone:** $39.99/yr subscription, freemium cap, ads, Overwolf distribution.

The Process Lasso model fits a privacy and no-telemetry promise far better than ads or Overwolf. Trust breaks when licence terms change after purchase.

### Cited Findings
- Process Lasso: one-time lifetime licence. Free tier keeps most features with a startup reminder. Pro sells convenience and power features: automatic updates, older versions, premium support, watchdog. — [Bitsum](https://bitsum.com/process-lasso-free-vs-pro/)
- Trust damage from perceived licence changes, per a Steam user — [Steam](https://steamcommunity.com/discussions/forum/11/2254560552287106204/)
- Hone: subscription, an optimization cap, a referral mechanic (one extra optimization per referral, up to 15), "Ads are shown" on Free, Overwolf distribution — [Hone Premium](https://hone.gg/premium)
- IObit's aggressive upsell and ad behaviour led to PUP classification by AV vendors, which then blocks paying users from installing — [Malwarebytes](https://www.malwarebytes.com/blog/detections/pup-optional-advancedsystemcare); [IObit forums](https://forums.iobit.com/topic/18485-why-does-malwarebytes-keeps-quarantining-advanced-systemcare-15-pro/)

### Inferences
- Upselling patterns such as nag screens, scary "issues found" counts and in-app ads are what get a utility classified as a PUP. A paid tier must avoid them or RigOptimizer risks AV flags. A Process Lasso-style lifetime licence with honest free features fits the brand.
- One option is to keep all safety and undo features plus the benchmark free, and sell convenience: auto-profiles per game, scheduled re-checks, a deeper benchmark history, priority Discord support. The "no telemetry" promise survives if licensing is offline or key-based.

### Gaps
- I found no sourced data on donation (Ko-fi/Patreon) revenue for gaming utilities, or on conversion rates for one-time versus subscription models.

## 6. Website and onboarding: what makes users trust an unsigned optimizer download

### Takeaway
Being unsigned is a measurable trust handicap: Hone uses "digitally signed" as a safety argument and still gets AV complaints. Code signing is now cheap via Azure Artifact Signing (about $9.99/month), but eligibility outside the US and Canada may need company papers.

### Cited Findings
- Azure Artifact Signing (formerly Trusted Signing):
  - Basic tier is about $9.99/month ($119.88/yr) with 5,000 signatures/month and needs a paid Azure subscription — [dawloom (2026)](https://dawloom.com/blog/code-signing-certificate-cost/); [shattered.io (2026)](https://shattered.io/code-signing-certificate-azure-artifact-signing-vs-ssl-com-digicert-sectigo-2026/); [Azure pricing](https://azure.microsoft.com/en-us/pricing/details/artifact-signing/)
  - Microsoft says it "Enables Smart App Control, SmartScreen, and other protections that block unsigned or tampered executables" — [Azure](https://azure.microsoft.com/en-us/products/artifact-signing)
- Solo-developer eligibility: an r/electronjs user reports Azure "requires you to have legal company papers if you live outside USA or Canada". A reply says the docs list organisations in the USA and Canada. An SSL.com IV certificate (~$129/yr) is an alternative. — [r/electronjs](https://www.reddit.com/r/electronjs/comments/1vb02xu/hello_what_is_the_least_expensive_way_to_sign_my/); [shattered.io](https://shattered.io/code-signing-certificate-azure-artifact-signing-vs-ssl-com-digicert-sectigo-2026/)
- OSS projects request signing explicitly "to remove SmartScreen warnings and gain more trust" — [GitHub Recordly #494](https://github.com/webadderallorg/Recordly/issues/494)
- Hone cites signing as its main safety reassurance and still faces AV-flag threads — [r/hone](https://www.reddit.com/r/hone/hot/)
- WinUtil's openness does not prevent breakage complaints. Open source alone is not enough; known-issues transparency is part of its trust model. — [WinUtil Known Issues](https://winutil.christitus.com/knownissues/)

### Inferences
- With about 36 downloads, the unsigned exe plus SmartScreen "Windows protected your PC" warning is probably a top conversion killer.
- Priority fixes for RigOptimizer:
  1. Code-sign: Azure Artifact Signing if eligible, otherwise an OV/IV cert.
  2. Publish SHA-256 hashes and a VirusTotal link per release.
  3. Add a public "what it changes" list per tweak, including registry keys and undo steps.
  4. Add a Known Issues page in the WinUtil style.
  5. Turn /results into a real, anonymised, user-submitted before/after table that includes null results.
- Optionally, open-source the tweak definitions or the restore/undo engine while keeping the app closed. That answers "closed-source with admin rights" without giving away the whole product.

### Gaps
- No sourced data on how much VirusTotal links or YouTuber reviews lift download conversion.
- No 2025–26 tech-press roundups were retrieved.
