# Trust, signing, distribution and updates for a small closed-source Windows app (late 2026)

Research date: 2026-11-29. Research stopped after 15 tool calls when the search provider's credits ran out, so the
Microsoft Store EXE package requirements page, Velopack docs, winget policy and crash-reporting tools were not read
in full. Anything marked "prior knowledge" below was NOT verified in this session and should be checked before it
is relied on.

## 1. Code signing in 2026: Artifact Signing, OV/EV, cloud HSMs, SignPath, validity limits

### Takeaway
An individual developer outside the US/Canada cannot use Microsoft Artifact Signing (individual eligibility is
US and Canada only; organisations are limited to the US, Canada, EU and UK). That developer's realistic route is
a standard OV/IV certificate kept in a cloud HSM: Certum (from roughly EUR 49 for its cloud *Open Source* tier, which
RigOptimizer does not qualify for) or SSL.com IV at $129/yr plus eSigner at $180/yr or more. EV is no longer worth
paying extra for, because Microsoft removed EV's instant SmartScreen reputation in 2024. Certificates issued since
2026-03-01 last at most 460 days, so plan to renew every year. SignPath Foundation's free signing needs an
OSI-licensed public repository, so a closed-source app does not qualify.

### Cited Findings
**Artifact Signing (formerly Trusted Signing)**
- Pricing: Basic $9.99/month for up to 5,000 signatures; Premium $99.99/month for up to 100,000; $0.005 per extra signature — [Azure product page FAQ](https://azure.microsoft.com/en-us/products/artifact-signing); [Azure pricing page](https://azure.microsoft.com/en-us/pricing/details/artifact-signing/). A Nov-2026 third-party comparison puts Basic at $119.88/yr, billed from account creation — [my-ssl.com, Nov 2026](https://my-ssl.com/learn/azure-trusted-signing-vs-code-signing-certificate).
- Eligibility (Microsoft Learn, page updated 2026-11-10): "Azure Artifact Signing is available to organizations in the USA, Canada, the European Union, and the United Kingdom. Individual developers are currently limited to the USA and Canada. If you are an individual developer outside those regions, see OV certificates" — [Microsoft Learn: Code signing options](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options).
- Quickstart prerequisites: "Individual developers must be located in the United States or Canada"; for individual validation, "the legal name and sold-to address on the billing account must match the information on the government-issued ID used for identity validation" — [Microsoft Learn quickstart](https://learn.microsoft.com/en-us/azure/artifact-signing/quickstart).
- A paid Azure subscription is required to create an Artifact Signing account and certificate profiles — [Artifact Signing FAQ](https://learn.microsoft.com/en-us/azure/artifact-signing/faq); [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/6020935/artifact-signing).
- A sole proprietorship in an EU country (Greece) is eligible only through the *organisation* path, not the individual path — [Microsoft Q&A answer](https://learn.microsoft.com/en-us/answers/a/13038544).
- Conflicting count: my-ssl.com says Microsoft's prerequisites now list "12 countries and regions" for organisations — [my-ssl.com](https://my-ssl.com/learn/azure-trusted-signing-vs-code-signing-certificate). Microsoft's own code-signing-options page says "USA, Canada, EU, UK" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options). Check the live quickstart list.
- Individual identity documents reported by one developer: a government-issued photo ID plus a utility bill, or a similar proof of address — [hendrik-erz.de blog](https://www.hendrik-erz.de/post/code-signing-with-azure-trusted-signing-on-github-actions). Microsoft says to "plan for a few business days for verification" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options).
- The GitHub Action is **Azure/artifact-signing-action** (renamed from trusted-signing-action). It runs on Windows 10+ runners with PowerShell 5+ — [GitHub: Azure/artifact-signing-action](https://github.com/Azure/artifact-signing-action). Issue #42 on that repo reports that "Renewal of Identity Validation is not available if you do not meet the current onboarding requirements", so earlier-onboarded individuals who no longer qualify can lose access at renewal — [GitHub issue #42](https://github.com/Azure/artifact-signing-action/issues/42?timeline_page=1). This comes from the issue snippet only.
- Some users report validation stuck on "Action Required" — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/a/13061732).

**OV vs EV after the HSM rule**
- Since June 2023 the CA/Browser Forum requires OV private keys to be stored on an HSM or hardware token. Microsoft puts OV at about $150–300/yr and EV at $400+/yr — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options).
- "EV certificates no longer bypass SmartScreen… Paying a premium for EV solely to avoid SmartScreen warnings is no longer justified" — [Microsoft Learn: SmartScreen reputation](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) (updated 2026-05). The behaviour was "removed in 2024" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options); also [ToDesktop PSA](https://www.todesktop.com/blog/posts/windows-apps-psa-ev-certs-do-not-grant-immediate-reputation-anymore) and [DigiCert KB](https://knowledge.digicert.com/alerts/ev-signed-application-showing-microsoft-defender-smartscreen-warnings).
- Microsoft calls OV "functionally equivalent to Azure Artifact Signing for SmartScreen purposes" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options).

**Cloud HSM and CA prices (USD/EUR, retrieved Nov 2026)**
- SSL.com OV code signing: $129.00/yr for 1 year, $116.10/yr for 2 years, $109.65/yr for 3 years — [SSL.com OV page](https://www.ssl.com/products/software-integrity/code-signing/ov/). An IV (individual) certificate is $129 for one year — [shattered.io, Nov 2026](https://shattered.io/code-signing-certificate-azure-artifact-signing-vs-ssl-com-digicert-sectigo-2026/).
- SSL.com eSigner cloud signing for IV/OV, tier 1 (1 credential, 20 signings/month): $20/month or $180/yr on the annual plan; $1.00 per extra signing. EV tier 1 is $100/month or $900/yr — [SSL.com eSigner pricing](https://www.ssl.com/guide/esigner-pricing-for-code-signing/). The alternative is a $379 physical token, which makes year one $508 — [shattered.io](https://shattered.io/code-signing-certificate-azure-artifact-signing-vs-ssl-com-digicert-sectigo-2026/).
- Certum Open Source code signing: from EUR 49 in the cloud (SimplySign) or EUR 25 for an activation code on your own card. It is for individuals with a public non-commercial open-source project; the publisher is shown as "Open Source Developer" plus the name; Certum revokes it if used for commercial software — [my-ssl.com](https://my-ssl.com/learn/open-source-code-signing-certificate); [msz.it review](https://www.msz.it/a-cheap-code-signing-certificate-for-open-source-projects-by-certum-asseco-an-honest-review-walkthrough/) (EUR 25 + VAT physical, EUR 49 + VAT cloud).
- "Certum lists no country restriction" for CA certificates, and individuals outside the US and Canada can apply — [my-ssl.com](https://my-ssl.com/learn/azure-trusted-signing-vs-code-signing-certificate).
- Other resellers: Certera OV $215.99/yr; Comodo Individual $219.99/yr — [signmycode.com](https://signmycode.com/blog/what-does-code-signing-certificates-cost/) (reseller, so treat as indicative).
- Certum SimplySign is usable from CI. One public project migrated its release workflow "from SSL.com eSigner to Certum SimplySign" — [reactiveui/Extensions Actions run](https://github.com/reactiveui/Extensions/actions/runs/26328349171).

**SignPath Foundation**
- Free code signing for OSS. Applicants report the criteria as an OSI-approved licence, source code in a public repository and free downloads. The project must publish a code-signing policy page naming authors, reviewers and approvers, and include the statement "Free code signing provided by SignPath.io, certificate by SignPath Foundation" — [signpath.org](https://signpath.org/); [signpath.org terms](https://signpath.org/terms.html); [zenn.dev applicant write-up](https://zenn.dev/shm_7ec/articles/signpath-oss-code-signing?locale=en). Microsoft describes it as "OV-level certificate signing through a managed pipeline" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options).

**Validity**
- CA/B Forum Ballot CSC-31: code signing certificates issued on or after 2026-03-01 must not exceed 460 days (down from 39 months) — [CA/B Forum CSBR §6.3.2](https://cabforum.org/working-groups/code-signing/requirements/); [Ballot CSC-31, 2025-11-17](https://cabforum.org/2025/11/17/ballot-csc-31-maximum-validity-reduction/); [DigiCert blog](https://www.digicert.com/blog/understanding-the-new-code-signing-certificate-validity-change).

### Inferences
- RigOptimizer does not qualify for SignPath Foundation, because it is closed source. It also does not qualify for Certum's Open Source tier, which needs a public open-source project; that would be breached and the certificate revoked.
- If the developer is an individual outside the US/Canada, there are two paths:
  - **(a)** A standard OV/IV certificate in a cloud HSM. Certum Standard cloud, or SSL.com IV at $129 plus eSigner at $180 ≈ $309/yr. Signing from GitHub Actions via the CA's CLI or a signtool KSP.
  - **(b)** Form a legal entity in the US, Canada, EU or UK and use Artifact Signing at $119.88/yr plus the Azure subscription. The entity cost is not covered here.
- A US/Canadian individual, or an EU/UK organisation, should use Artifact Signing at $9.99/month. It is the cheapest option and has a first-party Action.
- 460-day validity means a yearly renewal and re-validation. Keep the same subject name and CA so publisher reputation carries over.
- Signing time stamps (RFC 3161) keep signatures valid after the certificate expires. This is prior knowledge: standard Authenticode behaviour, not re-verified this session.

### Gaps
- The exact price of Certum's *Standard* (non-open-source) cloud certificate for individuals was not found. A 2026 price of roughly EUR 69–110/yr is prior knowledge only.
- DigiCert KeyLocker pricing was not retrieved.
- The current full organisation-country list for Artifact Signing ("12 countries" vs "US/CA/EU/UK") is unresolved.
- I could not confirm whether Artifact Signing still issues 3-day certificates, and whether the publisher name reflects the individual's legal name.

## 2. SmartScreen reputation and Smart App Control today

### Takeaway
Signing alone does not remove the warning. A signed new file still shows "unrecognized", but with a verified
publisher name instead of "Unknown publisher". Reputation builds from download volume, and Microsoft says that
can take "several weeks and hundreds of clean installs". Consumer developers cannot submit a file to speed up
SmartScreen reputation. Signing matters most because reputation attaches to the certificate and carries over to
later versions; unsigned builds reset to zero on every release. Smart App Control on Windows 11 blocks unsigned
executables outright unless they have positive reputation, so an unsigned RigOptimizer will not run at all on
those PCs.

### Cited Findings
- SmartScreen weighs (1) publisher reputation and (2) file-hash reputation. "Even when signed, a newly created binary could still show a SmartScreen warning until its hash or publisher certificate accumulates sufficient evidence of positive reputation" — [Microsoft Learn: SmartScreen reputation](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation) (ms.date 2026-05-04).
- "When a file is not signed, SmartScreen reputation must build for each new version of your files, starting with zero reputation. Reputation cannot transfer from previous versions unless both were signed using the same publisher identity" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).
- Behaviour on first download, by signature type:
  - Store: no warning.
  - OV/EV: warning, but the verified publisher name is displayed.
  - Unsigned: "Windows protected your PC", and the user must click "Run anyway"; enterprise policy can block it entirely.
  - Self-signed: the same as unsigned.

  Source: [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).
- "There is no exact threshold, but it can take several weeks and hundreds of clean installs from a wide audience" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).
- "There is no need (or mechanism) to manually submit a file for SmartScreen reputation review for consumer endpoints." Enterprise IT admins may submit through the WDSI portal for managed deployments — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation). Note: this contradicts the common folk advice to "submit to WDSI to clear SmartScreen". WDSI is for Defender detections, not consumer SmartScreen reputation.
- Microsoft's practical advice:
  - Sign every release.
  - Don't modify files after signing.
  - Don't sign PUA-like behaviour, or the certificate can gain *negative* reputation.
  - Keep a consistent signing identity.
  - Warn beta users to expect the prompt.

  Source: [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).
- Smart App Control: "may supersede SmartScreen Application Reputation. Smart App Control will block execution of unsigned files unless the file has a positive reputation… signature checks apply to all executable files, not just those downloaded from the Internet" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation). "If the app is unsigned, or the signature is invalid, Smart App Control will consider it untrusted and block it" — [Microsoft Support SAC FAQ](https://support.microsoft.com/en-us/windows/security/threat-malware-protection/smart-app-control-frequently-asked-questions).
- Late-2026 change (secondary sources): reports say Smart App Control can now be re-enabled without a Windows reset — [WindowsForum](https://windowsforum.com/news/windows-11-smart-app-control-re-enables-without-a-reset.443403/). An October 2026 Windows update reportedly interfered with SAC — [PCWorld](https://www.pcworld.com/article/3263770/windows-11s-october-update-blocks-smart-app-control-heres-the-fix.html). Neither was verified against Microsoft release notes. If SAC can now be switched back on after setup, the number of PCs that hard-block unsigned apps could grow.
- A third-party tester confirmed that unsigned builds are blocked on PCs with SAC On, "including programs compiled on that same PC" — [iTechtics](https://www.itechtics.com/smart-app-control/).
- A community tool exists to probe whether a new release will trigger SmartScreen — [r/dotnet thread](https://www.reddit.com/r/dotnet/comments/1wvnhn5/ev_certs_no_longer_skip_smartscreen_so_how_do_you/) (not evaluated).

### Inferences
- At about 36 downloads, RigOptimizer will not build hash reputation in any reasonable time. Every release resets the count because it is unsigned. Signing is the only lever that lets reputation accumulate across versions.
- RigOptimizer is a single exe that requires admin. Under SAC it is blocked, and users can only bypass that by turning SAC off. Document this on the website and in the FAQ.
- The release notes should explain the SmartScreen prompt honestly, as Microsoft suggests, and show how to verify the SHA-256. They should also show the publisher name once the app is signed.

### Gaps
- No quantitative data (download counts or days) on how quickly a new OV certificate reaches "no warning" status in 2026. Microsoft gives only "several weeks / hundreds of installs".

## 3. Antivirus false positives for tweak/optimizer tools

### Takeaway
Submit every release proactively. Microsoft's WDSI has a "Software developer – false positive" route that needs a
Microsoft account and lets you track status. Other vendors have web forms or email addresses, collected in maintained
lists by AV-Comparatives and Bamboo Deploy. Signing, and avoiding packers and runtime-unpacked payloads, reduce the
heuristic hits that a single-file, admin-requiring tweak tool attracts.

### Cited Findings
- Microsoft WDSI: use the "Software developer" persona and the false-positive option. A Microsoft account is required and lets you track submission status; Software Assurance customers get priority — [WDSI file submission](https://www.microsoft.com/en-us/wdsi/filesubmission); [Bamboo Deploy list](https://www.bamboodeploy.com/false-positives).
- Vendor routes (consumer):
  - Avast and AVG: forms. Gen Digital's `DL-Virus@gendigital.com` covers Avast, AVG, Avira and Norton.
  - Bitdefender: FP form, or `virus_submission@bitdefender.com`.
  - ESET: KB141 form, or `samples@eset.com`.
  - Kaspersky: OpenTIP upload, or `newvirus@kaspersky.com`.
  - Malwarebytes: forum, or a support request with type "False-positive".
  - Trend Micro: re-evaluation form, typically 3–5 business days.
  - CrowdStrike: `VTscanner@crowdstrike.com`, 1–2 weeks.
  - Symantec: symsubmit.
  - Sophos: `samples@sophos.com`.

  Source: [Bamboo Deploy vendor table](https://www.bamboodeploy.com/false-positives); [AV-Comparatives list](https://av-comparatives.org/dealing-with-false-positives-reporting-issues-to-antivirus-vendors/).
- GData licenses the Bitdefender engine, so some detections need a Bitdefender fix too. Lone ML hits from Deep Instinct or SentinelOne Static ML "often indicate unusual file structure rather than malicious intent". Include the VirusTotal report URL when emailing vendors such as Tencent — [Bamboo Deploy](https://www.bamboodeploy.com/false-positives).
- Microsoft warns that signing files with PUA-like behaviour can earn the certificate negative reputation — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).

### Inferences
- **Triggers (prior knowledge, not verified this session; consistent with the Deep Instinct note above):** heuristic detections typically fire on:
  - UPX- or PyInstaller-style packed or self-extracting single-file bundles;
  - executables written to %TEMP% and launched at runtime, such as an unpacked PresentMon;
  - `powershell.exe -EncodedCommand` or hidden-window launches;
  - mass HKLM edits, service or scheduled-task changes, and Defender/Windows Update setting changes;
  - an admin manifest combined with unsigned code.

  Mitigations:
  - Sign the main exe and keep PresentMon's Intel signature intact.
  - Avoid encoded PowerShell; use the registry and WMI APIs directly.
  - Avoid writing child executables to %TEMP%. Ship PresentMon beside the exe, or extract it to a fixed Program Files/AppData path and check its signature before launch.
  - Avoid tweaks that disable Defender or Windows Update. These match PUA "system modifier" heuristics.
- **CI step:** after the existing Defender scan in GitHub Actions, upload the release to VirusTotal through the API, post the permalink in the release notes, and file FPs for any engine with a hit. A VirusTotal public API key is free with rate limits (prior knowledge).
- For a 64 MB self-contained .NET single-file exe, the bundle extraction behaviour of `IncludeNativeLibrariesForSelfExtract` may matter. Shipping a folder or installer instead of a self-extracting exe can reduce hits. This is prior knowledge and unverified.

### Gaps
- No 2025–2026 study found that quantifies FP rates for game optimizer tools specifically.
- The VirusTotal Terms of Service limit on public-API use in CI was not retrieved.

## 4. Distribution channels: winget, Scoop, Chocolatey, Microsoft Store

### Takeaway
winget is the cheapest trust and discoverability win. **vedantmgoyal9/winget-releaser**, which wraps
**russellbanks/Komac**, submits a manifest PR to microsoft/winget-pkgs on every GitHub release. The Microsoft Store
is Microsoft's own recommendation for avoiding SmartScreen entirely. Individual developer accounts have been free
since 2024–2025 and need ID plus selfie verification. But Microsoft does not re-sign a Win32 EXE/MSI Store
submission, so it still needs a CA certificate. And whether the Store accepts an admin-requiring game "optimizer"
is unconfirmed.

### Cited Findings
- **winget:**
  - Komac is "a fast, intelligent CLI to create and submit WinGet manifests" (`komac update Package.Identifier --version … --urls …`).
  - The WinGet Releaser Action runs Komac on `release: released`, using `identifier`, `token: ${{ secrets.WINGET_TOKEN }}` and an optional `installers-regex: '\.exe$'`.

  Source: [GitHub: russellbanks/Komac](https://github.com/russellbanks/Komac); [GitHub Marketplace: WinGet Releaser](https://github.com/marketplace/actions/winget-releaser).
- WinGet Releaser requires a classic GitHub Personal Access Token — [CapSoftware/cap issue #1714](https://github.com/CapSoftware/cap/issues/1714). winget does not provide install statistics — [dyad-sh/dyad issue #3154](https://github.com/dyad-sh/dyad/issues/3154).
- **Microsoft Store:**
  - "The simplest way to avoid SmartScreen warnings is to publish through the Microsoft Store. Store-distributed apps are signed by a Microsoft certificate" — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).
  - The detail is that for **MSIX**, Microsoft re-signs and signing is free. For a **Win32 MSI/EXE installer** "Microsoft does not re-sign your installer. The installer and its PE files must be signed with a certificate chaining to a CA in the Microsoft Trusted Root Program — self-signed certificates are not accepted"; Store installs show no SmartScreen prompt, "UAC may still appear" — [Microsoft Learn: Code signing options](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/code-signing-options).
- Free individual developer registration is live — [Microsoft Learn: free registration](https://learn.microsoft.com/en-us/windows/apps/publish/whats-new-individual-developer); "Requires a free developer account… The account is permanent" — [Microsoft Learn: Publish your first app](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/publish-first-app).
- Individual verification needs "a government-issued photo ID and a selfie, captured on a mobile device" — [Microsoft Learn: prepare developer account](https://learn.microsoft.com/en-us/windows/apps/publish/prepare-developer-account).
- Account type: individual accounts are for developers whose distribution "is not in relation to their business, trade, or profession" (hobbyist or non-commercial). Freelancers acting in their trade need a company account — [Microsoft Learn: Get started](https://learn.microsoft.com/en-us/windows/apps/publish/get-started); [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/6063744/can-i-use-an-individual-microsoft-store-developer).
- Store EXE submissions have been rejected under policy 10.2.7 (uninstall behaviour) — [Microsoft Q&A](https://learn.microsoft.com/en-us/answers/questions/1178926/submitting-exe-to-microsoft-store-uninstall-policy).
- Microsoft's update table: an "EXE installer or self-contained EXE" needs a "manual implementation" of updates, while the Store provides built-in updates — [Microsoft Learn: Publish your first app](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/publish-first-app).

### Inferences
- winget points users at the same GitHub release URL and checks the hash, so it does not remove SmartScreen. Prior knowledge: winget-installed files generally don't carry Mark-of-the-Web, so users often see no SmartScreen prompt, though SAC still applies. It adds a reviewed manifest, a SHA-256 pin, and a recognised install command (`winget install RigOptimizer`).
- winget-pkgs validation runs a Defender scan in its pipeline. Portable exes are accepted with `InstallerType: portable` (prior knowledge).
- Scoop: an "extras"-style bucket, or your own bucket repo with a JSON manifest and `checkver`/`autoupdate`. It costs nothing, but a closed-source tweak tool may not be accepted into the official Extras bucket.
- Chocolatey community moderation includes a VirusTotal check and human review.

  These two points are prior knowledge and not verified this session.
- Microsoft Store via the Win32 EXE route still needs the paid certificate, so the Store does not remove the signing cost for this app. Packaging as MSIX with full trust is what gets free Microsoft signing. Whether a full-trust MSIX can require elevation, and whether tweak tools that change system settings pass certification, was not verified.
- Recommended order: (1) sign; (2) winget via winget-releaser; (3) a Scoop bucket in the releases repo; (4) evaluate the Store after the requirements page is read.

### Gaps
- Microsoft Store policies on "PC optimization" or system-tweak apps, and on apps requiring `requireAdministrator`, were not retrieved. The search returned nothing relevant and the scrape of the MSI/EXE package-requirements page failed because credits ran out. URL to read: https://learn.microsoft.com/en-us/windows/apps/publish/publish-your-app/msi/app-package-requirements
- The winget-pkgs policy on unsigned portable exes and on closed-source apps was not verified.
- Scoop and Chocolatey acceptance rules for closed-source tweak tools were not verified.

## 5. Auto-update frameworks and safe update mechanics

### Takeaway
Velopack is the actively maintained successor to Squirrel/Clowd.Squirrel. Updates apply and relaunch in about
2 seconds with no UAC prompt. It has built-in delta packages, a GitHub Releases source, and signing hooks,
including Azure Trusted/Artifact Signing. It updates from public static files, so "no data sent" can stay true:
the only request is a GET of a release feed from GitHub.

### Cited Findings
- Velopack: "Installer and automatic update framework for cross-platform desktop applications… Updates apply and relaunch in ~2 seconds with no UAC prompts… integrates easily with code signing" — [GitHub: velopack/velopack](https://github.com/velopack/velopack).
- Deltas: with GitHub Releases, "any one GitHub release must only have 1 full package and 1 delta update" — [Velopack docs: Delta Updates](https://docs.velopack.io/packaging/deltas). GitHub Releases is a supported update source — [Velopack docs: Integrating overview](https://docs.velopack.io/integrating/overview).
- Velopack release notes include "Windows signing: pass /d (content description) for Azure Trusted Signing" (PR #1047) and "Add code sign tests" — [velopack releases](https://github.com/velopack/velopack/releases).
- Example CI practice from a Velopack-based project (Oct 2026):
  - a protected `release-signing` GitHub environment restricted to release tags;
  - secrets passed via environment variables, never as arguments;
  - the signing template signs installer artifacts and every remaining unsigned PE;
  - "There is no unsigned fallback";
  - previous releases are kept available so old installs can get their update paths.

  Source: [ChrisPulman/Velopack.UI CI.md](https://github.com/ChrisPulman/Velopack.UI/blob/main/docs/CI.md).
- A self-hosted Velopack server (faynosync) adds rollbacks and a "which version is live" view beyond what bucket or GitHub Releases hosting offers — [faynosync blog](https://faynosync.com/blog/self-hosted-velopack-update-server).
- The Microsoft Store gives built-in updates; a self-contained EXE needs its own update mechanism — [Microsoft Learn](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/publish-first-app).

### Inferences
- **Admin conflict:** Velopack installs per-user (prior knowledge: under %LocalAppData%) and advertises "no UAC prompts". RigOptimizer requires admin. The likely pattern is a non-elevated installed app plus a self-elevating tweak process via `runas`, or a manifest-elevated main exe that Velopack's Update.exe launches. Test this before adopting.
- **Alternatives (prior knowledge, not verified this session):**
  - WinSparkle: C/C++, appcast XML, EdDSA (ed25519) signatures on updates.
  - NetSparkle: a .NET Sparkle port, Ed25519-signed appcasts, any UI framework.
  - Squirrel.Windows: largely unmaintained; Velopack supersedes it.
  - Clowd.Squirrel: deprecated in favour of Velopack.

  Either Sparkle variant suits "check, then ask the user" flows with a signed manifest. Velopack relies on HTTPS plus Authenticode on the packages.
- **Safe mechanics for RigOptimizer:**
  - Keep the update check opt-in or user-initiated, as now, or make the first-run prompt explicit.
  - Fetch only a static feed: GitHub's `releases.win.json` or `latest`. Send no identifiers and add no query parameters, and disclose that GitHub sees the IP address.
  - Verify the downloaded package before applying it: an Authenticode signature with the expected subject plus the SHA-256 from a signed manifest, or an Ed25519 appcast signature as in NetSparkle and WinSparkle.
  - Keep the previous version for rollback, and never auto-apply while a tweak session is active.
- Delta updates matter little at 64 MB and low volume. Their main value would be reducing exposure to re-scans by AV on every full download.

### Gaps
- Velopack's handling of `requireAdministrator` apps, its rollback support, and whether it verifies Authenticode before applying were not confirmed from its docs.
- The current WinSparkle and NetSparkle release status in 2026 was not checked.

## 6. Supply-chain transparency: attestations, SLSA, SBOM, reproducibility, VirusTotal

### Takeaway
GitHub artifact attestations (`actions/attest` v4, or `actions/attest-build-provenance`) give a Sigstore-signed
SLSA provenance statement. It ties the exe's SHA-256 to the exact workflow, repository and commit that built it,
and users can verify it with `gh attestation verify`. For a closed-source app this proves "built by this CI from this
commit", not "the source is benign". It only works on a private source repository with GitHub Enterprise Cloud, so a
closed-source app must build in a public repo, such as the public releases repo, for free attestations.

### Cited Findings
- Usage: `uses: actions/attest@v4` with `subject-path`. Verify with `gh attestation verify PATH -R OWNER/REPO`; SBOM attestations verify with `--predicate-type https://spdx.dev/Document/v2.3` — [GitHub Docs: artifact attestations](https://docs.github.com/actions/security-for-github-actions/using-artifact-attestations/using-artifact-attestations-to-establish-provenance-for-builds).
- Required permissions: `id-token: write`, `contents: read`, `attestations: write` — [Andrew Lock](https://andrewlock.net/creating-provenance-attestations-for-nuget-packages-in-github-actions/); [GitHub Blog](https://github.blog/security/supply-chain-security/configure-github-artifact-attestations-for-secure-cloud-native-delivery/).
- The provenance predicate is `https://slsa.dev/provenance/v1`. It records the build repo, workflow path, ref, commit digest and runner type (`github-hosted`). Signatures chain to GitHub's or the public Sigstore Fulcio, with roots managed by TUF — [Ian Lewis](https://www.ianlewis.org/en/understanding-github-artifact-attestations); [Andrew Lock](https://andrewlock.net/creating-provenance-attestations-for-nuget-packages-in-github-actions/).
- "Private and internal repositories need GitHub Enterprise Cloud" for attestations — [Safeguard.sh](https://safeguard.sh/resources/blog/github-actions-artifact-attestations-signing-and-provenance) (secondary; check against GitHub Docs).

### Inferences
- **Order of steps:** attest the *signed* exe (sign, then attest), so the attested digest matches what users download. Re-signing after attesting would break the match.
- **Supply-chain level:** GitHub-hosted runners plus attest-build-provenance are generally described as meeting SLSA Build L2, and L3 with reusable workflows (prior knowledge, not verified this session).
- **What the provenance exposes:** if the build moves to the public releases repo, the provenance names that repo's workflow and the commit of the releases repo, not the private source. It proves "built by GitHub-hosted CI from this workflow", which is still useful against a tampered download or a compromised developer laptop.
- **SBOM:** generate a CycloneDX SBOM with `anchore/sbom-action` (syft) or `CycloneDX/cyclonedx-dotnet`, publish it with the release, and attest it with `actions/attest-sbom`. For a closed-source app an SBOM shows the third-party components and PresentMon version without revealing code. The action names are prior knowledge.
- **Reproducible builds:** reproducible .NET builds (`Deterministic`, `ContinuousIntegrationBuild`) let anyone with the source compare hashes. They bring little trust without public source, but they help self-audits.
- **VirusTotal and release notes:** the daily fingerprint check RigOptimizer already runs, plus a published VirusTotal permalink per release, plus a short `SECURITY.md`/"How to verify" page covering SHA-256, the Authenticode publisher and `gh attestation verify`, is the cheapest credible set of transparency artefacts for a closed-source app.

### Gaps
- GitHub's own docs page on plan requirements for attestations in private repos was not read directly.
- SLSA level claims were not verified against slsa.dev.

## 7. Optional privacy-respecting crash reporting

### Takeaway
Not researched in this session because search credits ran out. Only prior-knowledge suggestions are listed below,
and they are unverified.

### Cited Findings
- None retrieved this session.

### Inferences
- **Options (prior knowledge, unverified):**
  - GlitchTip: open-source, Sentry-SDK-compatible, self-hostable.
  - Sentry: self-hosted under its licence, heavy to run.
  - Backtrace: commercial.
- **Lowest-friction approach for a "no data sent" promise:** keep crash.log local, and add a "Copy/attach crash report" button that opens a pre-filled GitHub issue or Discord post. The user then sees and sends the text themselves; nothing is sent automatically, and paths and usernames are scrubbed.
- **If automatic reporting is added:** make it opt-in and off by default, send no PII, and show the exact payload before sending.

### Gaps
- GlitchTip and Sentry 2026 pricing and features, and examples of how comparable privacy-first Windows utilities (e.g. open-source tweakers) handle crash reports, are not researched.
