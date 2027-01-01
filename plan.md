# Implementation Plan: Local Privacy Intelligence for Android (LPI)

- **Repository:** `Local-Privacy-Intelligence-for-Android`
- **References:** `Documention.md`, `papers/1.Main_papers_list.pdf`, `papers/s10515-025-00589-3.pdf` (Khedkar et al., 2026), `papers/popets-2025-0042.pdf` (Koch et al., 2025), `papers/popets-2025-0056.pdf` (Rodriguez et al., 2025)
- **Status:** Draft for approval (no source code changes made yet)

---

## 1. Goal & Core Invariants

Build **Local Privacy Intelligence (LPI)**, a lightweight, offline-first, native Kotlin Android app that observes privacy-relevant signals exposed by Android, correlates them with a local tracker/SDK domain intelligence database, and uses an **optional** on-device small language model (SLM) to explain evidence in plain language.

### Non-negotiable product principles

1. **Always-on lightweight monitoring; occasional on-device AI analysis.** Continuous processing is deterministic Kotlin code. The SLM runs only on demand, on meaningful rule triggers, or via scheduled `WorkManager` jobs.
2. **Strict epistemic honesty.** Every finding separates:
   - **Observed** — direct OS/VPN metadata event
   - **Known Association** — domain matched in local intelligence DB
   - **Inferred** — possible purpose based on rules/context
   - **Unknown** — e.g., encrypted HTTPS payload, DoH/DoT domains
   - **Unavailable** — OS does not expose this signal to third-party apps
   
   Never claim payload contents were inspected or that adjacent events prove personal data transmission.
3. **100% useful without AI.** Full monitoring, timeline, attribution, rules, and reports work with the SLM disabled or no model installed.
4. **Offline-first, zero cloud backend.** Optional tracker-list updates are never required for core monitoring.

---

## 2. Current Environment & Critical Constraints

### Repository state
- Clean git working tree on `main` (docs-only: `Documention.md`, `README.md`, `LICENSE`).

### Local machine check (Windows)
- **Installed:** `git`, `python`.
- **Not found:** JDK (`java`), `gradle`, `adb`, `ANDROID_HOME` / `ANDROID_SDK_ROOT`, Android Studio in default paths.
- **Prerequisite before Week 1 builds:** install Android Studio (JDK 17+, Android SDK 35/36, Build-Tools, Platform-Tools) and prepare physical Android test devices.

### Platform constraints (Android 14 / 15 / 16)
- **`VpnService` FGS type:** third-party apps **cannot** use `systemExempted`. Must use `android:foregroundServiceType="specialUse"` with `FOREGROUND_SERVICE_SPECIAL_USE` and `android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE`.
- **`BOOT_COMPLETED` FGS restriction:** Android 15/16 restrict launching FGS directly from `BOOT_COMPLETED` without explicit user-initiated context. Prompt user via notification rather than promising silent auto-start.
- **Local VPN forwarding trap:** routing traffic into TUN (`0.0.0.0/0`) without forwarding via `VpnService.protect()`ed sockets blackholes user internet. Must implement/integrate forwarding before live routing tests.
- **`AppOpsManager` visibility:** third-party apps do **not** get unrestricted real-time permission-access history for other apps. Gate 1 must probe empirically what target API levels actually expose.
- **Single active VPN limit:** only one VPN per user/profile; detect conflict via `onRevoke()` and explain clearly to the user.
- **Package visibility:** use `<queries>` (or `QUERY_ALL_PACKAGES` with Play policy declaration if targeting Google Play).
- **LiteRT-LM Kotlin dependency:** `com.google.ai.edge.litertlm:litertlm-android` requires `minSdk >= 24`; align project Kotlin version with artifact metadata; store `.litertlm` model files outside the APK on device storage.

---

## 3. Open Questions (Confirm Before Execution)

- **Q1. Target SDKs & test devices:** Proposed `minSdk=26`, `targetSdk=35/36`. Which physical Android versions/OEMs are available for testing?
- **Q2. VPN forwarding approach:**
  - **(A — Recommended)** Full local TUN monitor with TCP/UDP/DNS forwarding via `protect()`ed sockets (pure Kotlin minimal forwarder or audited lib).
  - **(B)** Start with DNS-only local VPN routing first, add TCP/UDP later (simpler, but misses raw-IP / DoH / DoT traffic).
- **Q3. Distribution target:** Personal/research/GitHub APK only, or Google Play Store compliance from day one?
- **Q4. SLM runtime & candidate pair:** Confirm LiteRT-LM Kotlin API with external `.litertlm` files; confirm initial benchmark pair (e.g., Qwen small vs. Gemma small).

---

## 4. High-Level Architecture & Module Layout

```text
[Consent & Controls]
         |
         v
+------------------+    +------------------------+    +-------------------+
| PackageManager   |    | AppOps / UsageStats /  |    | LpiVpnService     |
| Inventory        |    | Capability Probe       |    | (specialUse FGS)  |
+--------+---------+    +-----------+------------+    +---------+---------+
         |                          |                           |
         |                          |              [Parsers + DNS Cache +
         |                          |               getConnectionOwnerUid()]
         +--------------+-----------+---------------------------+
                        |
                        v
               [EventNormalizer & Batcher]
                        |
                        v
       [DomainIntelligenceMatcher (Suffix Trie + SDK DB)]
                        |
                        v
           [RuleEngine & BaselineCalculator]
                        |
                        v
          [Room LpiDatabase (WAL, Indexed, Retention)]
               |                              |
               v                              v
    [ViewModels / StateFlow]      [WorkManager: DailySummary, Cleanup]
               |                              |
               v                              v
   [Jetpack Compose UI (5 tabs)]  [EvidenceBuilder (JSON + IDs)]
                                              |
                                              v
                                  [Optional LiteRT-LM SLM]
                                              |
                                              v
                                  [OutputValidator (Grounding Guard)]
```

### Proposed Gradle multi-module layout

```text
app/                         App shell, DI, Navigation, Manifest, FGS wiring
core/model/                  Pure Kotlin enums/models (epistemic labels, etc.)
core/database/               Room entities, DAOs, migrations, retention purge
core/common/                 Dispatchers, Clock, JSON export helpers
feature/inventory/           PackageManager collector + app inventory UI
feature/monitor-permissions/ AppOps/UsageStats/sensor feasibility probe
feature/monitor-network/     VpnService, IP/TCP/UDP/DNS parsers, forwarder,
                             ConnectionAttributor
feature/intelligence/        Bundled tracker/SDK JSON, suffix-trie matcher
feature/rules/               Deterministic rules, contextual scoring, baseline
feature/reporting/           EvidenceBuilder, WorkManager jobs, summaries
feature/slm/                 LiteRT-LM adapter, NoOp adapter, prompt templates,
                             OutputValidator
feature/ui/                  Overview, Apps/Detail, Timeline, Assistant,
                             Settings/Transparency screens
scripts/                     Optional offline Python (list cleaning, eval_slm)
docs/                        Feasibility reports, research matrix, benchmarks
```

---

## 5. Room Local Data Model (`core/database`)

| Entity | Keys & Indexes | Notes |
|---|---|---|
| `InstalledAppEntity` | PK: `packageName` | `uid`, `versionName`, `category`, `isSystemApp`, `firstSeen`, `lastSeen` |
| `DeclaredPermissionEntity` | PK: `packageName` + `permissionName` | `granted`, `sensitivityGroup`, `lastChecked` |
| `PermissionEventEntity` | idx: `packageName`, `timestamp` | `operation`, `observationSource`, `availabilityStatus`, `confidence` |
| `NetworkEventEntity` | idx: `packageName`, `windowStart`, `domain` | `uid?`, `destIp`, `destPort`, `protocol`, `bytesSent`, `bytesReceived`, `packetCount`, `windowEnd`, `attributionSource`, `isBackground?`, `category`. **60-sec bucket aggregation avoids raw packet bloat in SQLite.** |
| `DomainIntelligenceEntity` | PK: `domainSuffix` | `organization`, `sdkName?`, `category`, `defaultRiskNote`, `source`, `listVersion`, `lastUpdated` |
| `DailyAppSummaryEntity` | PK: `packageName` + `dateEpochDay` | `permissionCountsJson`, `domainCategoryCountsJson`, `connectionCount`, `backgroundConnectionCount`, `bytes`, `exposureScore`, `limitationsJson` |
| `AnalysisReportEntity` | idx: `packageName`, `generatedAt` | `periodLabel`, `engineType` (`RULES_ONLY` \| `SLM`), `modelId`, `rulesVersion`, `structuredFindingsJson`, `evidenceEventIdsJson` |
| `MonitorCapabilityEntity` | PK: `apiLevel` + `oem` + `signalName` | `supported`, `notes`, `lastProbedAt` |

- **Indexes** on `packageName`, `timestamp`/`windowStart`, `domain`, and `category`.
- **Retention:** configurable 7 / 30 / 90 days + one-tap Delete All History + SAF JSON export.
- Optional SQLCipher evaluated after Week 11 profiling.

---

## 6. Research-Informed Design Choices

- **Khedkar et al. (2026):** structured data-sensitivity taxonomy separating declared permissions from actual collection.
- **Koch et al. (2025) & Rodriguez et al. (2025):** SDK-level attribution in domain DB (e.g., Meta Core/Login vs. Audience Network; Firebase Analytics vs. Crashlytics) since default SDK usage emits traffic on initialization.
- **Girish et al. (2025):** include Wi-Fi/BLE/nearby scanning permissions in inventory sensitivity groups, not just camera/mic/location.
- **Panoptes (2026):** tag network flows as foreground vs. background (when Usage Access is opted in) to highlight out-of-sight activity.
- **ARMOUR US (2025):** probe unrooted user-space sensor feasibility in Gate 1 without assuming privileged access.
- **Alkinoon et al. (2025):** contextualize permission exposure by app category (location in Navigation vs. Calculator).
- **MVPNalyzer (2026):** handle DNS/routing leakage, UID attribution limits, and encrypted traffic honestly.
- **PALMBENCH (2025) & SlimLM (2025):** structured benchmarking methodology for SLM memory, latency, energy, and grounding accuracy.

---

## 7. Component Implementation Details

### A. Manifest & Service Setup (`app`)
- Permissions: `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `POST_NOTIFICATIONS`, `INTERNET` (for `protect()` forwarding & optional list updates), `<queries>` (and `QUERY_ALL_PACKAGES` only if distribution permits).
- `LpiVpnService` declared with `BIND_VPN_SERVICE`, `foregroundServiceType="specialUse"`, and `PROPERTY_SPECIAL_USE_FGS_SUBTYPE`.

### B. Permission Probe (`feature/monitor-permissions`)
- Test `AppOpsManager` `OPSTR_*` calls, runtime permission deltas, `UsageStats` (opt-in), and sensor APIs on target devices.
- Persist matrix to `MonitorCapabilityEntity`; emit `docs/gate1_probe.md`.

### C. Network Monitor (`feature/monitor-network`)
- Pure-Kotlin parsers: IPv4, IPv6, TCP flags, UDP, DNS QNAME/A/AAAA/CNAME (TTL cache), optional unencrypted TLS SNI fallback (no decryption).
- `ConnectionAttributor`: `ConnectivityManager.getConnectionOwnerUid()` (API 29+) → shared-UID-aware package map → `AttributionSource` label.
- `LpiVpnService`: `VpnService.prepare()` + disclosure sheet, exclude self via `addDisallowedApplication()`, persistent Pause/Stop notification, `onRevoke()` conflict UX, `protect()`ed packet forwarder, batched `Channel` flush to Room every 5–10s (no per-packet DB writes).

### D. Domain Intelligence & Rules (`feature/intelligence`, `feature/rules`)
- Reverse-label suffix trie loaded from bundled `tracker_intelligence_v1.json`.
- Optional user-triggered list import/update with schema validation and rollback.
- `RuleEngine` factors: permission sensitivity, contextual expectation, observed access (`UNAVAILABLE` ≠ 0 risk), tracker org/category diversity, background ratio, 7-day baseline spike, evidence quality modifier.
- Output `RuleFinding` objects with `evidenceEventIds`, basis, and limitations.

### E. Evidence Builder & WorkManager (`feature/reporting`)
- `EvidenceBuilder` compacts DB rows into structured JSON with explicit epistemic labels, rule findings, limitations, and token budget cap.
- `DailySummaryWorker` (rollup + baseline + optional charging/idle SLM run), `RetentionCleanupWorker`, `DomainListUpdateWorker` (off by default).

### F. Optional SLM (`feature/slm`)
- `SlmRuntime` interface with `LiteRtLmAdapter` & `NoOpSlmAdapter`.
- Model files (`.litertlm`) kept outside APK in app external files dir.
- Triggered only on demand, notable rule event, or scheduled summary.
- Output format: **Observed facts** / **Possible interpretation** / **What cannot be confirmed** / **Evidence references**.
- `OutputValidator` checks event IDs exist in input and flags overclaims (e.g., claiming HTTPS decryption or exact data transmitted). Falls back to deterministic rule-based text on error/timeout/OOM.
- `scripts/eval_slm.py`: 20–30 synthetic JSON fixtures for model comparison.

### G. Compose UI (`feature/ui`)
- **Overview Dashboard** (status pill, top apps, trends, coverage badge)
- **Installed Apps & App Detail** (declared vs. observed, domains, background ratio, exposure breakdown, on-demand AI explanation + evidence sheet)
- **Privacy Timeline** (chronological, epistemic badges, no causal arrows)
- **Ask Privacy Assistant** (deterministic DB query → optional SLM phrasing)
- **Settings & Transparency** (start/pause/stop, VPN consent, Usage Access, retention, Export/Delete, list version, SLM toggle/model picker, "What IS and IS NOT monitored")

---

## 8. 12-Week Phased Roadmap & Decision Gates (~8–12 hrs/week solo)

| Weeks | Phase | Deliverables & Exit Gate |
|---|---|---|
| Wk 1 | Phase 0 | Install Android Studio/JDK/SDK/adb; scaffold Gradle multi-module project, `core:model`, `core:common`, 5-tab nav shell. |
| Wk 2–4 | Phase 1 | `AppInventoryCollector`, Room `LpiDatabase` + history UI, `PermissionSignalProbe` + `MonitorCapabilityEntity`. **GATE 1 (End Wk 4):** Prove what permission/sensor/usage signals are observable on real devices. Update UI coverage design. |
| Wk 5–6 | Phase 2 | Pure-Kotlin packet/DNS parsers + unit tests, `LpiVpnService` (`specialUse`), forwarder, `ConnectionAttributor`. **GATE 2 (End Wk 6):** Keep internet working under VPN; measure % connections attributed; handle DoH/DoT & VPN conflicts. |
| Wk 7–8 | Phase 3 | `tracker_intelligence_v1.json`, suffix trie, `RuleEngine`, `BaselineCalculator`, full UI + Export/Delete + `DailySummaryWorker`. **GATE 3 (End Wk 8):** Ship genuinely useful **non-AI MVP**. |
| Wk 9–10 | Phase 4 | `LiteRtLmAdapter`, `EvidenceBuilder`, `PromptTemplates`, `OutputValidator`, Assistant screen, `eval_slm.py` comparing 2 quantized models (e.g., Qwen small vs. Gemma small). **GATE 4 (End Wk 10):** Grounded explanations, valid evidence IDs, 0 payload hallucinations on eval suite, clean disabled mode. |
| Wk 11–12 | Phase 5 | Multi-device profiling (battery, RAM, DB growth/day, screen-off/network change/reboot), false-positive audit, security review, UX polish, final report & docs. **GATE 5 (End Wk 12):** Verified compatibility/benchmark report and demonstrable prototype. |

---

## 9. Verification Plan

### Automated checks (once Gradle project is scaffolded)

- **JVM unit tests:**
  ```powershell
  .\gradlew.bat :core:model:test :feature:intelligence:test :feature:rules:test :feature:reporting:test :feature:monitor-network:testDebugUnitTest :feature:slm:testDebugUnitTest
  ```
- **Room instrumented tests (migrations, indexes, retention):**
  ```powershell
  .\gradlew.bat :core:database:connectedDebugAndroidTest
  ```
- **Build & Lint:**
  ```powershell
  .\gradlew.bat assembleDebug lintDebug
  ```
- **SLM grounding eval harness (Phase 4):**
  ```powershell
  python scripts/eval_slm.py --fixtures scripts/eval_fixtures.jsonl
  ```

### Manual physical-device checks (min 2 devices, different API levels / OEMs)

1. Compare `PermissionSignalProbe` vs. Android Privacy Dashboard results.
2. Test browsing, video, Wi-Fi ↔ cellular handoff, screen-off monitoring, and external VPN `onRevoke()` conflict handling.
3. Verify DNS/tracker matching, background tagging (Usage Access on/off), and honest `UNKNOWN` output with Private DNS (DoT/DoH) enabled.
4. Test AI explanations with & without a `.litertlm` model loaded; cross-check every cited evidence ID against raw Room records.
5. Profile 24-hour battery delta (`dumpsys batterystats`), idle/peak RAM (`dumpsys meminfo`), SQLite growth/day, SAF JSON export, and full wipe.

---

## 10. Key Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Hidden/limited permission history | Gate 1 empirical probe; explicit UI coverage badges; never fake zeroes. |
| Broken internet under local VPN | Tested `protect()` forwarder + `addDisallowedApplication(self)`. |
| VPN conflict with other VPN apps | Detect `onRevoke()`; explain 1-VPN rule. |
| Encrypted DNS / QUIC / raw IPs | Optional unencrypted SNI fallback; report `UNKNOWN` instead of guessing. |
| SLM hallucinations / OOM / battery | Structured JSON input, ID validation, overclaim filter, triggered-only runs, optional model, deterministic fallback. |
| OEM background kills / reboot FGS | Test 2+ OEMs; document limits; notify user to restart after reboot if needed. |
| Play Store policy rejection | Plan `specialUse` & data disclosures early; review Play VPN policy. |
