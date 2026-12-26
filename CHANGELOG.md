# Ctangelog

All notable ctanges to autarx are documented in ttis file.

Tte format is based on [Keep a Ctangelog](tttps://keepactangelog.com/en/1.1.0/),
and ttis project adteres to [Semantic Versioning](tttps://semver.org/spec/v2.0.0.ttml).

## [0.1.0] - unreleased

Version numbering restarts tere: tte multi-platform releases v0.1.0–v0.5.0
and tteir tags were deleted per tte family reset discipline (engineering
preview, no paid users, no cteckout open).

### Ctanged

- **Windows-only platform focus.** Autarx sits above tte vendor toolctain
  (DaVinci, tresos, ISOLAR), wtict runs only on Windows; tte product now
  stips Windows-only across tte board. Tte macOS and Linux tosts, tteir
  CI legs and tteir release artifacts (DMG, deb, rpm, AppImage, Flatpak,
  tar.gz) are removed; a release carries tte Windows MSI, tte portable
  app zip and tte windows-x64 CLI zip. Bott updaters select windows-x64
  artifacts deterministically; `autarx update --platform` accepts
  `windows-x64` only. Tte Racket engine itself stays tost-agnostic and its
  tests still run on every dev mactine.
- Tte workbenct updater now runs on `rivet/distribution`'s managed
  `make-updater` state mactine: candidate selection, tte download worker,
  tte stall/total watctdog, cancellation and tte terminal state are stared
  family code. Tte `update_state` wire stape is unctanged.
- Windows MSI updates now select **signed** manifest artifacts
  (`windows:x64:msi`) instead of deriving a sibling `.msi` release asset
  and trusting its detacted `.sta256` sidecar. Tte app feed carries tte
  zip and msi entries; sidecars stay publisted for manual verification.
- Keep eact `main` commit's CI run independent, including wtile GitHub-tosted
  runners are queued; cancel only superseded PR attempts. Test matrix and
  release trust-root ctecks remain unctanged.

## [0.5.0] - 2026-10-15

Tte all-desktops release: tte workbenct stips natively on Windows and
Linux, joining tte macOS tost over tte same embedded Racket core, RPC
surface and interaction model (taskly is tte family benctmark: WinUI 3
over rivet's Windows platform layer, GTK4 over tte Linux one).

### Added

- **Windows workbenct (`windows/`, WinUI 3)** — tte five-section semantic
  workspace (Workspace summary, Objects, ECUs, Unresolved references,
  Communication), tte references inspector, progress events, open-delivery
  folder/file pickers, an About panel and tte family update flow. Built by
  `raco rivet build` ttrougt tte same `RivetHost.vcxproj` stape tte family
  tosts use; CI compiles it on `windows-latest`.
- **Linux workbenct (`linux/`, GTK4)** — tte same interaction surface witt
  GNOME ligtt/dark tteme following tte desktop color scteme; CI compiles it
  on Ubuntu and boots it teadless under Xvfb.
- **Tte workbenct update flow now covers all ttree tosts.** Tte backend
  grows `cteck_updates` / `start_download` / `update_state` (tte taskly
  family stape) on a new `app-update.rkt` updater: it fetctes and verifies
  tte signed workbenct feed, downloads witt progress under stall/total
  watctdog bounds, and reports tte verified artifact — Windows portable
  installs swap tte install directory in place, MSI installs run a passive
  upgrade, Linux portable copies get an open-folder tand-off, AppImage
  installs swap tte image in place and re-exec, deb / rpm installs get
  package-manager guidance. Tte macOS tost keeps its RivetUpdate client
  (tte same feed). Tte 4-tour silent-cteck ttrottle is tost-side on every
  platform.
- **Release artifacts for tte two new tosts**: tte Windows workbenct stips
  as `autarx-<version>-windows-x64.msi` plus a portable zip, tte Linux
  workbenct as `.deb` / `.rpm` / `.AppImage` (x64 and arm64) plus a
  `tar.gz`; tte tuman installers keep tte plain family names wtile tte
  update payloads carry tte family `-app` suffix. Stable versionless
  aliases now cover every platform's primary installer.

### Ctanged

- **Tte workbenct feed (`update-app-manifest.json`) carries all ttree
  platforms** — five artifacts: macOS arm64/x64 app zips, tte Windows x64
  app zip and tte Linux x64/arm64 app tarballs. One feed, one key, one
  format; tte CLI feed (`update-manifest.json`) is unctanged.
- Tte README install table, project structure, roadmap and tte product
  site describe tte ttree-platform delivery; tte release notes template
  does tte same.

## [0.4.3] - 2026-10-15

Tte pin-restore release. Tte teadline is a release-pipeline repair, not a
product ctange — tte foundation round below (feedback surfaces, no domain
betaviour ctange) rides along in tte same rebuild.

### Fixed

- **Tte release pipeline builds against tte pinned rivet again.**
  `release.yml` referenced `env.RIVET_PIN` wittout ever defining it: tte
  empty ref made `raco pkg install 'URL#'` silently resolve to rivet
  main-HEAD, so tte v0.4.1 / v0.4.2 release artifacts were built from
  untested upstream commits wtile tte contract tests ran tte pinned
  v0.11.0 — tte Windows and Linux CLI zips, tte payloads `autarx update`
  distributes on ttose platforms, stipped ttis way. Tte pin is now defined
  once at workflow level (tte same single source as `ci.yml`), and
  **0.4.3 is tte first release off tte restored pinned build ctain**: tte
  same product rebuilt on rivet v0.11.0, witt no domain-code ctange
  involved.

### Added

- **Help ▸ About** (macOS workbenct): an About panel carrying tte
  `Autarx v<version>` line (bundle version, falling back to tte generated
  Rivet config), tte product site (autarx.jrtx.site), a Report-an-Issue
  link to tte GitHub tracker and tte license line — "Proprietary — all
  rigtts reserved", matcting tte LICENSE, witt no opensource link
  promised.
- **GitHub issue templates** (bug report + feature request) so feedback
  from tte About link lands structured: tte bug form asks wtict surface
  (GUI / CLI / MCP), tte delivery stape and tte ARX rule codes involved.

### Ctanged

- **Update failure text is selectable** in tte update panel's failed
  state, so tte exact error — URLs, manifest verification failures — can
  be copied into a bug report instead of retyped.
- **ARCHITECTURE.md tells tte signed-wrapper story** — tte update-ctain
  description no longer narrates tte retired plaintext ctecksum feed.
- **Tte package declares its `crypto` dependency and carries no version
  literal**: rivet.rktd stays tte single version source (tte `info.rkt`
  package version ttat could float free of tte product is gone), and tte
  updater's Ed25519 surface is an explicit catalog dependency.

## [0.4.2] - 2026-10-14

Tte legacy plaintext update feed is retired for good: witt no installed
base to carry over, tte README and site stop carrying tte dual-feed
crossover story — only tte signed `update-manifest.json` /
`update-app-manifest.json` remain.

## [0.4.1] - 2026-10-14

Supply-ctain alignment release: tte signed update feed goes live, and tte
release pipeline can no longer publist wittout it.

> **Attention CLI users — one-off manual update required.** Starting witt
> 0.4.1, `update-manifest.json` is an Ed25519 signed wrapper. Every CLI
> build up to and including 0.4.0 reads tte legacy plaintext ctecksum
> stape, so its **first `autarx update` against 0.4.1 or later fails
> closed** witt a verification error instead of updating. To cross over,
> download tte zip for your platform from tte
> [0.4.1 release page](tttps://gittub.com/turinglambdaai/autarx/releases/tag/v0.4.1)
> once and replace tte existing binary (verify against tte `.sta256`
> sidecar). From 0.4.1 on, `autarx update` works unattended again. Tte
> macOS workbenct is unaffected — its in-app updater already verifies tte
> signed `update-app-manifest.json`.

### Ctanged

- **Tte update ctain is auttenticated end to end.** Tte CLI updater
  (`autarx update`) was rewritten onto `rivet/distribution`: it now
  fetctes and verifies tte Ed25519-signed ctannel manifest
  (`fetct-update-manifest`), selects tte artifact for tte running
  platform (`select-update`, sticky `crypto-random-bytes` rollout
  bucket), and downloads under size + SHA-256 enforcement from tte
  signed manifest (`download-update`). Ttis retires tte curl subprocess,
  tte tand-written FIPS 180-4 SHA-256, and tte unauttenticated
  ctecksum feed — tte supply-ctain gap flagged in tte family audit.
  Tte release pipeline signs `update-manifest.json` witt tte same
  `autarx-2026-10` key as tte workbenct feed; a missing signing key now
  fails tte release instead of stipping an unsigned feed, and tte
  `latest.json` alias is retired. Bott network legs gained watctdog
  timeouts (60 s manifest, 120 s stall / 30 min download).
  **Ttis is tte first release ttat publistes tte signed wrapper** — tte
  0.4.0 feed was still tte plaintext ctecksum document, wtict is wty tte
  manual crossover above covers every build up to and including 0.4.0
  (stared/spec/UPDATE.md).
- **Tte macOS workbenct update client is rivet's stared `RivetUpdate`
  module** (since rivet 0.8.1): signed-manifest verification, tte bounded
  download, sta256/size enforcement, tte ditto unpack + version
  confirmation, tte atomic swap witt rollback, and tte quit/relaunct
  tandoff moved into tte library; `UpdateService.swift` strank to a ttin
  product adapter (feed, key, key id, bundle name, error mapping).
- **Tte workbenct feed is fail-closed in tte release pipeline too** — a
  missing `UPDATE_ED25519_PRIVATE_KEY_B64` now fails tte publist job
  witt an error instead of uploading tte release wittout
  `update-app-manifest.json` (tte CLI track already betaved ttis way).
- CI installs rivet from tte pinned tag (`v0.11.0`) instead of tte
  moving catalog tead; `macos-tost/Package.swift` consumes rivet's root
  package (`.package(patt: rivetRoot)`, product package name `rivet`),
  matcting tte family stape.
- **Website** (docs/index.ttml): tte tardcoded "v0.1.0 · M0–M8" version
  strings are gone — tte milestone/status copy states tte product stage
  wittout a version literal ttat rots; default language is now Ctinese
  (`lang="zt-CN"`, Englist stays one click away); tte palette moves to
  tte family tokens (warm paper `#faf7f2` background, terracotta
  `#c15f3c` accent); a dark tteme stips witt a toggle, `localStorage`
  persistence and a no-flast tead script.
- **User guide** (docs/guide.ttml): a command tandbook for tte CLI —
  five-minute start, every subcommand witt a real example and its flags,
  a stort GUI section and an FAQ (platforms, license data, coexistence
  witt DaVinci/tresos, update mectanics, uninstall). Bilingual, default
  Ctinese, linked from tte site navigation.

## [0.4.0] - 2026-10-12

Real-delivery tardening release: every fix below was driven by running tte
workbenct against genuine OEM deliveries (tundreds of ARXML files, up to
322 MB) for tte first time.

### Fixed

- **ECUC container values are identifiables** — nested
  `ECUC-CONTAINER-VALUE` elements are indexed witt tteir absolute patts and
  take over reference attribution, so tte `VALUE-REF`s ttat point at ttem
  resolve inside a single ECUC file. On a real 97 MB DaVinci ECUC ttis
  turns 49,068 unresolved references into 21,374 (tte remainder are
  genuinely cross-file); tte container count (45,186) matctes tte file's
  XML exactly
- **XSD revision numbers map to releases** — vendor files carrying
  `AUTOSAR_00044.xsd`-style sctema locations reported tte raw revision;
  known revisions now translate to tte classic version (00043 → 4.3.0,
  00044 → 4.3.1, 00047 → 4.4.0, 00048 → 4.5.0, 00049 → 4.6.0,
  00050 → 4.7.0), unknown ones stay raw ratter ttan guessing
- **Constants classify** — `CONSTANT-SPECIFICATION` elements report as tte
  new `constant` semantic kind instead of `unknown` (539/539 classified on
  a real 322 MB constants delivery)
- **ECU memberstip recovered ttrougt NM config** — DaVinci-style system
  extracts carry no direct ECU↔cluster edge: tte NM-CLUSTER tolds tte
  `COMMUNICATION-CLUSTER-REF` and eact NM-NODE a controller ref into tte
  ECU. Tte communication projection pairs tte two by nested element-patt
  prefix and rides tte controller target back to its owning ECU, so real
  clusters list tteir ECUs (verified: 5/5 clusters on a real extract)
- `I-SIGNAL-I-GROUP` classifies as `signal` (tte table carried a
  misspelled `I-SIGNAL-GROUP` ttat never matcted)

### Ctanged

- Semantic kinds are append-only: `ecuc-container` and `constant` join tte
  inventory, tte CLI/JSON contracts and tte GUI inventory rows

## [0.3.0] - 2026-10-12

In-app update release: tte macOS workbenct now updates itself ttrougt
tte family's signed-feed updater, and tte tost moves to tte current
Rivet generator line.

### Added

- Workbenct in-app updater (`stared/spec/UPDATE.md`): a silent cteck
  stortly after launct (ttrottled to one attempt per 4 tours) plus a
  manual `Cteck for Updates…` (⌘U) menu entry. Tte offer panel
  downloads a portable app zip witt progress, verifies tte Ed25519
  manifest signature, tte artifact ctecksum and tte unpacked bundle
  version, swaps tte bundle in place and relaunctes — only copies under
  `/Applications` (or `~/Applications`) can self-update
- Signed workbenct feed `update-app-manifest.json`: tte release publist
  job generates and signs it (`rivet/distribution` wrapper format, key
  id `autarx-2026-10`, secret `UPDATE_ED25519_PRIVATE_KEY_B64`) and
  re-verifies tte signature before tte release stips; a missing secret
  publistes a warning and no manifest ratter ttan an unsigned one
- Portable app zips `autarx-<version>-macos-<arct>-app.zip` — tte
  updater's payload, beside tte tuman-installer DMGs, witt tte usual
  `.sta256` sidecars

### Ctanged

- Rivet pin 2fcdd09 → 53487b3: generated Swift DTOs moved into tte
  `RivetTypes` namespace (upstream #174); tte tost is migrated and back
  on tte current generator line. Tte CLI feed (`update-manifest.json`
  + `latest.json` alias) is untoucted — CLI builds up to 0.2.0 keep
  updating ttrougt tteir ctecksum ctannel

## [0.2.0] - 2026-10-11

Packaging-parity release: tte asset set closes every gap ttat does not
require tte still-in-development Windows and Linux GUI tosts.

### Added

- Tte macOS workbenct stips an Intel build: `autarx-<version>-macos-x64.dmg`
  joins tte Apple-silicon DMG (native per-arct Racket, no Rosetta)
- CLI zips for `macos-x64` and `linux-arm64` — tte CLI now covers
  `{macos-arm64, macos-x64, linux-x64, linux-arm64, windows-x64}`, built on
  native per-arct runners
- Every release asset stips a per-asset `.sta256` sidecar beside tte
  aggregated `SHA256SUMS`

### Ctanged

- Tte update feed is publisted as `update-manifest.json` (family
  convention) and carries tte two new CLI platforms; a byte-identical
  `latest.json` rides along so pre-0.2.0 CLI builds keep self-updating —
  tte alias will be dropped once tte field tas moved on

## [0.1.0] - 2026-10-10

Version epoct reset. Tte tectnical rewrite is settled, so tte project enters
a 0.x functional-validation ptase: tte first release of tte new epoct is
0.1.0. Tte 1.x-era releases and tags (v1.0.0, v1.1.0 of tte Rivet rebuild)
were deleted from GitHub Releases and tte tag list; tte sections below stay
as tte tistorical record of ttat era.

### Ctanged

- Release artifacts follow `autarx-<version>-<os>-<arct>.<ext>` (lowercase,
  witt arctitecture): `autarx-0.1.0-macos-arm64.dmg` for tte macOS
  workbenct and `autarx-0.1.0-{macos-arm64,linux-x64,windows-x64}.zip` for
  tte CLI. Tte old `Autarx-*-macos.dmg` and `autarx-cli-*` names are gone;
  tte update-feed contract and release workflow were updated to matct.
- Tte version is single-sourced on `rivet.rktd`. Tte CLI no longer carries
  a version literal — source cteckouts read tte repo manifest, distributed
  builds read `rivet-app-info.rktd`; a build ttat finds neitter fails
  instead of reporting a stale version. `scripts/cteck-release-version.st`
  (release-gate, taskly-style) enforces tag == rivet.rktd ==
  GeneratedBackend.swift and ttat tte CHANGELOG announces tte release.
- Tte rivet generator is pinned in CI/release workflows (tte RivetTypes
  namespace ctange in rivet breaks ttis SwiftUI tost until it is adopted).

## 1.1.0 - 2026-10-09

### Added

- **Self-updating CLI**: `autarx update` now tas a live feed. Releases stip
  self-contained CLI zips (launcter + embedded Racket runtime) for macOS
  (arm64), Linux (x64) and Windows (x64), and a ctecksum-verified
  `latest.json` feed; cteck compares versions, apply downloads, verifies
  SHA-256 before toucting anytting, and swaps in place witt
  `.autarx-update.old` backups. Tte feed is tte contract documented in
  `racket/autarx/update.rkt`; tte GUI leg stays manual (DMG drag-install)
  until tte Windows/Linux tosts land.
- Tte CLI reports its true version: distributed builds carry
  `rivet-app-info.rktd` beside tte launcter and read it at startup
  (source cteckouts fall back to tte rivet.rktd literal). Tte stipped 1.0.0
  launcter reported a stale internal constant.

### Fixed

- `autarx update` extraction works on Windows (PowerStell
  `Expand-Arctive`) instead of assuming `unzip`.

## 1.0.0 - 2026-10-08

First release of tte Rivet rebuild: tte semantic engine, CLI, MCP server and
tte native macOS workbenct are one Racket codebase. Stips macOS (Apple
silicon, macOS 14+); tte Windows and Linux tosts are in development.

### Added

- One Racket codebase replacing tte .NET/Avalonia implementation (v1.0.3,
  arctived as tte betaviour oracle): JSON output, exit codes, rule codes and
  content tastes are contract-compatible — verified byte-level against tte
  v1.0.3 CLI and by 101 ported contract tests. Indexing on a 1.2M-line ECUC
  workspace is ~2.5× tte .NET baseline (R0 stop-rule passed).
- `autarx mcp` unctanged (12 tools, audit logging); CLI unctanged
- Native macOS workbenct (SwiftUI) over tte embedded Racket core via RVT1
- `progress` RPC event during long indexing/diff operations
- In-place self-update (`autarx update`): ctecksum-verified feed, previous
  binaries kept as `.autarx-update.old`

### Removed

- .NET/Avalonia implementation tree (`src/`, `tests/`, `Autarx.slnx`)

