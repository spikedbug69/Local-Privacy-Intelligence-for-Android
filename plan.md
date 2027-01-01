# Implementation Plan: TKN — Local Privacy Intelligence for Android

- **App Name:** **TKN** *(from "TAKEN")* — Local Privacy Intelligence for Android
- **Architecture:** Hybrid **Kotlin + Rust** (native Android app + memory-safe Rust core engine via UniFFI/JNI)
- **Target Due Date:** **Sunday, June 6, 2027** *(pre-exam safe milestone: Gate 3 Non-AI MVP by **Sun, Apr 25, 2027** — see `schedule.md`)*
- **Repository:** `Local-Privacy-Intelligence-for-Android`
- **References:** `Documention.md`, `schedule.md`, `papers/1.Main_papers_list.pdf`, `papers/s10515-025-00589-3.pdf` (Khedkar et al., 2026), `papers/popets-2025-0042.pdf` (Koch et al., 2025), `papers/popets-2025-0056.pdf` (Rodriguez et al., 2025)
- **Status:** Approved & locked in (planning complete; implementation starts Jan 4, 2027)

> **Delta from `Documention.md`:** `Documention.md` originally used working title "LPI" and suggested pure Kotlin with native code deferred. This plan adopts the product name **TKN** and upgrades the hot path (TUN packet parsing, local forwarding, DNS/SNI extraction, domain suffix-trie matching, and flow aggregation) to **Rust** for memory safety on untrusted network bytes, zero-GC overhead in continuous monitoring, and desktop-testable/fuzzable core logic, while keeping Android OS integration, persistence, UI, and LiteRT-LM inference in **Kotlin**.

---

## 1. Goal & Core Invariants

Build **TKN**, a lightweight, offline-first Android app combining **Kotlin** (platform/UI/AI host) and **Rust** (packet/intelligence/aggregation engine) to observe privacy-relevant signals exposed by Android, correlate them with a local tracker/SDK domain intelligence database, and use an **optional** on-device small language model (SLM) to explain evidence in plain language.

### Non-negotiable product principles

1. **Always-on lightweight monitoring; occasional on-device AI analysis.** Continuous packet processing and flow bucketing run inside deterministic, low-allocation Rust code with batched flushes to Kotlin/Room. The SLM runs only on demand, on meaningful rule triggers, or via scheduled `WorkManager` jobs.
2. **Strict epistemic honesty.** Every finding separates:
   - **Observed** — direct OS/VPN metadata event
   - **Known Association** — domain matched in local intelligence DB
   - **Inferred** — possible purpose based on rules/context
   - **Unknown** — e.g., encrypted HTTPS payload, DoH/DoT domains
   - **Unavailable** — OS does not expose this signal to third-party apps (or API too old)
   
   Never claim payload contents were inspected or that adjacent events prove personal data transmission.
3. **100% useful without AI.** Full monitoring, timeline, attribution, rules, and reports work with the SLM disabled or no model installed.
4. **Offline-first, zero cloud backend.** Optional tracker-list updates are never required for core monitoring.

---

## 2. Current Environment & Android Compatibility Matrix

### Repository state
- Docs-only on `main` (`Documention.md`, `README.md`, `LICENSE`, `testing.txt`, `plan.md`, `schedule.md`).

### Local machine check (Windows)
- **Installed:** `git`, `python`, **`rustc 1.98.1`**, **`cargo`**, **`rustup`** (target: `x86_64-pc-windows-msvc`).
- **To install (Prep Weekend, Jan 2–3, 2027):**
  1. Android Studio (JDK 17+, Android SDK 35/36, **Android NDK r28+**, Build-Tools, Platform-Tools/`adb`).
  2. Rust Android targets & `cargo-ndk`:
     ```powershell
     rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
     cargo install cargo-ndk
     ```

### Android Version Compatibility Matrix (`minSdk = 26`, `targetSdk = 35/36`)

Testing covers **Android 15/16 (primary)** and **Android 12 or older (compatibility)** — yes, version differences significantly affect how TKN must be built and verified:

| Android Version (API) | Key Impact on TKN | Required Handling |
|---|---|---|
| **Android 15 / 16 (API 35–36)** *(Primary)* | Mandatory `specialUse` FGS, strict `BOOT_COMPLETED` FGS blocks, **16 KB ELF page-size alignment** requirement for native `.so` libraries | Use NDK r28+ / linker flag `-Wl,-z,max-page-size=16384` for Rust `.so`; do not promise silent auto-start after reboot; verify with `readelf -l` / Android Studio APK Analyzer |
| **Android 14 (API 34)** | `foregroundServiceType` enforced; third-party VPNs cannot use `systemExempted` | Declare `foregroundServiceType="specialUse"`, `FOREGROUND_SERVICE_SPECIAL_USE`, and `android.app.PROPERTY_SPECIAL_USE_FGS_SUBTYPE` |
| **Android 13 (API 33)** | Runtime `POST_NOTIFICATIONS` permission; new `PackageManager.PackageInfoFlags` API | Request notification permission before starting monitoring; guard API 33+ `PackageManager` overload |
| **Android 12 / 12L (API 31–32)** *(Compat target)* | Earlier foreground-service launch restrictions; `<queries>` enforced; legacy FGS type rules | Test VPN persistence, OEM battery killers, and `PackageManager` visibility without assuming Android 14+ behavior |
| **Android 10–11 (API 29–30)** | `ConnectivityManager.getConnectionOwnerUid()` available (API 29+); `<queries>` enforced (API 30+) | Use primary UID attribution path; keep `<queries>` declared |
| **Android 8.0–9 (API 26–28)** *(Floor)* | `getConnectionOwnerUid()` **unavailable**; some older phones are 32-bit `armeabi-v7a` | Gracefully fall back to `UNATTRIBUTED` / `DNS_CACHE_CORRELATED` (never crash); optionally bundle `armeabi-v7a` `.so` if testing 32-bit hardware |

### Other critical platform & boundary constraints
- **Local VPN forwarding & `protect()` callback:** routing traffic into TUN (`0.0.0.0/0`) without forwarding packets breaks internet access. Every outbound forwarding socket opened in Rust **must** invoke Kotlin's `VpnService.protect(fd)` **before** `connect()` / packet send.
- **Coarse-grained FFI boundary:** pass `tunFd` once at start, receive **batched** 60-sec flow snapshots every 5–10s (or N=200 records) over UniFFI — **never** cross JNI per packet field, and **never** hold a Rust mutex across a JNI callback.
- **ABI packaging & binary size:** ship `arm64-v8a` (+ `armeabi-v7a` for older 32-bit compat; `x86_64` for emulator debug builds). Release Cargo profile: `opt-level = "z"`, `lto = true`, `codegen-units = 1`, `strip = true`, and 16 KB page alignment.
- **`AppOpsManager` visibility:** third-party apps do **not** get unrestricted real-time permission-access history for other apps. Gate 1 empirically probes each target API level and labels unavailable signals honestly.
- **Single active VPN limit:** only one VPN per user/profile; handle `onRevoke()` cleanly by stopping the Rust TUN loop and explaining the conflict in UI.
- **LiteRT-LM Kotlin dependency:** `com.google.ai.edge.litertlm:litertlm-android` requires `minSdk >= 24`; align project Kotlin version with artifact metadata; store `.litertlm` model files outside the APK on device storage.

---

## 3. Language Split: What Goes Where (and Why)

| Responsibility | Language | Rationale |
|---|---|---|
| TUN packet reading, IPv4/IPv6/TCP/UDP/DNS parsing, optional TLS SNI | **Rust** (`tkn-net`) | Memory safety on untrusted bytes, zero-copy slices, zero GC pause |
| Local TCP/UDP/DNS forwarding loop + ring-buffer flow bucketing | **Rust** (`tkn-net`) | Predictable low RAM/CPU for continuous background monitoring |
| Reverse-label suffix trie & tracker/SDK database loader/validator | **Rust** (`tkn-intel`) | Fast lookups, compact memory, reusable in CLI & Android |
| Deterministic rule engine, context weighting, evidence JSON builder & output validator | **Rust** (`tkn-core`) | Single tested implementation shared by Android + desktop CLI/fuzzing |
| Offline PCAP/fixture replay, tracker-list validation & benchmarks | **Rust** (`tkn-cli`) | Fast desktop verification without an Android device |
| Android `VpnService` (`specialUse`), `protect(fd)` callback, `onRevoke()` | **Kotlin** | Direct Android framework APIs |
| `PackageManager`, `AppOpsManager`, `UsageStatsManager`, `getConnectionOwnerUid()` | **Kotlin** | OS-bound APIs requiring Android `Context` |
| Room SQLite persistence, migrations, retention purge, SAF JSON export | **Kotlin** | First-party Jetpack persistence & lifecycle integration |
| `WorkManager` scheduling (daily summaries, cleanup, optional list updates) | **Kotlin** | OS background job scheduler |
| `LiteRT-LM` on-device SLM inference (`litertlm-android`) | **Kotlin** | Official Android Kotlin SDK |
| Jetpack Compose UI, ViewModels, `StateFlow`, Navigation, consent UX | **Kotlin** | Native Android UI |
| Offline LLM eval/prompt scoring harness | **Python** (`scripts/`) | Uses existing Python skill for quick model benchmarking |

---

## 4. Open Technical Decisions (To Confirm Before Phase 2/4)

- **FFI binding layer:** *(Default)* **UniFFI** (`uniffi-rs`) for type-safe generated Kotlin bindings; alternative is manual `jni` crate.
- **VPN forwarding strategy:** *(Default)* Full local TUN monitor in Rust with `protect(fd)` TCP/UDP/DNS forwarding; fallback is DNS-only routing first if schedule tightens.
- **Distribution target:** GitHub/personal APK vs. Google Play Store (`QUERY_ALL_PACKAGES` & `VpnService` `specialUse` policy declarations).
- **SLM benchmark pair:** `litertlm-android` with external `.litertlm` files (e.g., Qwen small vs. Gemma small — finalize before W17).

---

## 5. High-Level Architecture & Repository Layout

```text
+-------------------------------------------------------------------------+
|                           TKN ANDROID APP (KOTLIN)                      |
|  [Jetpack Compose UI (5 tabs)]  <-->  [ViewModels / StateFlow]          |
|         |                                        |                      |
|         v                                        v                      |
|  [Consent & FGS Controls]             [Room TknDatabase (WAL, Indexed)] |
|    |         |         |                ^             ^             |   |
|    v         v         v                |             |             v   |
| [PkgMgr] [AppOps/   [TknVpnService]     |       [WorkManager]  [SLM    |
|          UsageStats] (specialUse)       |       DailySummary   LiteRT-LM|
|              |        |    ^            |       Cleanup        (Opt.)   |
|              |     TUN fd  | protect(fd)|                               |
|              |        |    | + uid lookup (API 29+)                     |
|              |        |    |            |                               |
+--------------|--------|----|------------|-------------------------------+
               |        |    |            |
   ==========  UniFFI / JNI Boundary (coarse-grained, batched)  ==========
               |        |    |            |
+--------------|--------v----|------------|-------------------------------+
|              |     [RUST WORKSPACE (cargo-ndk -> .so, 16KB align)]      |
|              |                                                          |
|              |  [tkn-net]                                               |
|              |   - Zero-copy IPv4/IPv6/TCP/UDP/DNS (+ opt. TLS SNI)     |
|              |   - TTL DNS cache (IP -> domain)                         |
|              |   - Local TCP/UDP/DNS forwarder (calls protect(fd))      |
|              |   - 60-sec flow aggregator / bounded ring buffer         |
|              |                        |                                 |
|              |                        v                                 |
|              |  [tkn-intel]                                             |
|              |   - Compact reverse-label suffix trie (SDK/org DB)       |
|              |                        |                                 |
|              |                        v                                 |
|              |  [tkn-core]                                              |
|              |   - RuleEngine, contextual weighting, baseline diffs     |
|              |   - EvidenceBuilder JSON + OutputValidator guardrails    |
|              |                                                          |
|              |  [tkn-ffi] (cdylib exported via UniFFI to Kotlin)        |
|              |  [tkn-cli] (desktop replay, DB validator, benchmarks)    |
+-------------------------------------------------------------------------+
```

### Proposed Repository Layout

```text
Local-Privacy-Intelligence-for-Android/
├── rust/
│   ├── Cargo.toml                   # Cargo workspace (resolver = "2")
│   ├── tkn-core/                    # Shared types, epistemic enums, RuleEngine, EvidenceBuilder, OutputValidator
│   ├── tkn-intel/                   # Suffix trie, SDK/tracker JSON loader, schema validation
│   ├── tkn-net/                     # Zero-copy IPv4/IPv6/TCP/UDP/DNS/SNI parsers, DNS cache, forwarder, flow buckets
│   ├── tkn-ffi/                     # cdylib + UniFFI definitions exposing coarse-grained API to Kotlin
│   └── tkn-cli/                     # Desktop CLI: PCAP/fixture replay, tracker DB checks, benchmarks
├── android/
│   ├── app/                         # Application shell, DI, Navigation, Manifest, FGS wiring, .so packaging
│   ├── core/
│   │   ├── model/                   # Kotlin UI models & mapping from UniFFI types
│   │   ├── database/                # Room entities, DAOs, migrations, retention purge
│   │   ├── native-bridge/           # Generated UniFFI Kotlin bindings, RustEngineController, VpnCallback impl
│   │   └── common/                  # Dispatchers, Clock, JSON export helpers
│   └── feature/
│       ├── inventory/               # PackageManager collector + app inventory UI
│       ├── monitor-permissions/     # AppOps/UsageStats/sensor feasibility probe
│       ├── monitor-network/         # TknVpnService, ConnectionAttributor (API 29+ guarded), conflict UX
│       ├── reporting/               # WorkManager jobs, summaries, SAF export
│       ├── slm/                     # LiteRT-LM adapter, NoOp adapter, prompt templates
│       └── ui/                      # Overview, Apps/Detail, Timeline, Assistant, Settings/Transparency screens
├── data/
│   └── tracker_intelligence_v1.json # Versioned bundled tracker/SDK list
├── scripts/
│   └── eval_slm.py                  # Offline SLM prompt/grounding benchmark (Python)
├── docs/                            # Gate 1 probe matrix, threat model, progress log, benchmarks
├── gradle/libs.versions.toml        # Pinned Android/Kotlin/LiteRT-LM versions
├── plan.md                          # Technical implementation plan (this file)
└── schedule.md                      # Personalized 2027 calendar schedule & due dates
```

---

## 6. Kotlin ↔ Rust FFI Interface Contract (`tkn-ffi` ↔ `core/native-bridge`)

### Kotlin → Rust calls
- `initEngine(intelJsonBytes, config)` — loads suffix trie and rules version once at startup/update.
- `startVpnEngine(tunFd, callbacks: VpnHostCallbacks)` — spawns Rust worker thread reading/writing `tunFd`; returns handle.
- `stopVpnEngine()` — signals clean shutdown, joins worker, flushes final flow batch.
- `updateIntelDatabase(intelJsonBytes)` — atomic hot-swap with schema validation and rollback on error.
- `classifyDomain(domain) -> DomainMatch` — on-demand lookup for UI/testing.
- `drainFlowBatch(maxRecords) -> List<AggregatedFlow>` — batched pull (or push callback every 5–10s) of 60-sec aggregated flows.
- `evaluateRules(input: AppEvaluationInput) -> List<RuleFinding>` — deterministic scoring and context weighting.
- `buildEvidenceJson(input: EvidenceInput) -> String` — token-budgeted JSON payload for SLM / export.
- `validateSlmOutput(text, allowedEventIds) -> ValidationResult` — verifies cited IDs and flags payload-decryption overclaims.

### Rust → Kotlin callbacks (`VpnHostCallbacks`)
- `protectSocket(fd: Int): Boolean` — wraps `VpnService.protect(fd)` so forwarded outbound sockets bypass the TUN loop.
- `resolveConnectionOwnerUid(protocol: Int, localIp: String, localPort: Int, remoteIp: String, remotePort: Int): Int?` — wraps `ConnectivityManager.getConnectionOwnerUid()` on **API 29+**, returns `null` on API 26–28; called once per **new flow** and cached in Rust.
- `onFlowBatchReady(batch: List<AggregatedFlow>)` — delivers aggregated flows to Kotlin for Room batch insert.
- `onEngineError(code: String, detail: String)` — surfaces fatal/recoverable errors to UI & persistent notification.

---

## 7. Room Local Data Model (`core/database` — Kotlin)

| Entity | Keys & Indexes | Notes |
|---|---|---|
| `InstalledAppEntity` | PK: `packageName` | `uid`, `versionName`, `category`, `isSystemApp`, `firstSeen`, `lastSeen` |
| `DeclaredPermissionEntity` | PK: `packageName` + `permissionName` | `granted`, `sensitivityGroup`, `lastChecked` |
| `PermissionEventEntity` | idx: `packageName`, `timestamp` | `operation`, `observationSource`, `availabilityStatus`, `confidence` |
| `NetworkEventEntity` | idx: `packageName`, `windowStart`, `domain` | Populated from Rust 60-sec `AggregatedFlow` batches (`uid?`, `destIp`, `destPort`, `protocol`, `bytesSent`, `bytesReceived`, `packetCount`, `windowEnd`, `attributionSource`, `isBackground?`, `category`) |
| `DomainIntelligenceEntity` | PK: `domainSuffix` | Mirrors active list version, provenance, and metadata for UI inspection (runtime matching executes in Rust `tkn-intel` trie) |
| `DailyAppSummaryEntity` | PK: `packageName` + `dateEpochDay` | `permissionCountsJson`, `domainCategoryCountsJson`, `connectionCount`, `backgroundConnectionCount`, `bytes`, `exposureScore`, `limitationsJson` |
| `AnalysisReportEntity` | idx: `packageName`, `generatedAt` | `periodLabel`, `engineType` (`RULES_ONLY` \| `SLM`), `modelId`, `rulesVersion`, `structuredFindingsJson`, `evidenceEventIdsJson` |
| `MonitorCapabilityEntity` | PK: `apiLevel` + `oem` + `signalName` | `supported`, `notes`, `lastProbedAt` — captures Android 15/16 vs. Android 12/older differences |

- **Retention:** configurable 7 / 30 / 90 days + one-tap Delete All History + SAF JSON export.
- Optional SQLCipher evaluated after profiling.

---

## 8. Research-Informed Design Choices

- **Khedkar et al. (2026):** structured data-sensitivity taxonomy separating declared permissions from actual collection.
- **Koch et al. (2025) & Rodriguez et al. (2025):** SDK-level attribution in `tkn-intel` / `tracker_intelligence_v1.json` (e.g., Meta Core/Login vs. Audience Network; Firebase Analytics vs. Crashlytics).
- **Girish et al. (2025):** include Wi-Fi/BLE/nearby scanning permissions in inventory sensitivity groups, not just camera/mic/location.
- **Panoptes (2026):** tag network flows as foreground vs. background (when Usage Access is opted in).
- **ARMOUR US (2025):** probe unrooted user-space sensor feasibility in Gate 1 without assuming privileged access.
- **Alkinoon et al. (2025):** contextualize permission exposure by app category inside `tkn-core`.
- **MVPNalyzer (2026):** handle DNS/routing leakage, UID attribution limits, and encrypted traffic honestly inside `tkn-net`.
- **PALMBENCH (2025) & SlimLM (2025):** structured benchmarking methodology for SLM memory, latency, energy, and grounding accuracy.

---

## 9. Schedule & Due Dates

Full calendar-dated schedule (accounting for **GATE 2027** Jan 25 – Feb 7 and **May 2027 semester exams** May 3 – May 23) lives in **`schedule.md`**.

- **Pre-Exam Safe Milestone (Gate 3 — Non-AI MVP):** **Sunday, April 25, 2027**
- **Final Project Due Date (Gate 5 — Full TKN Kotlin + Rust + Optional SLM + Multi-Version Compatibility):** **Sunday, June 6, 2027**

---

## 10. Verification Plan

### Automated checks

```powershell
# Rust desktop unit tests, lints & DB validation
cargo test --manifest-path rust/Cargo.toml --workspace
cargo clippy --manifest-path rust/Cargo.toml --workspace --all-targets
cargo run --manifest-path rust/Cargo.toml -p tkn-cli -- validate-intel data/tracker_intelligence_v1.json

# Rust Android cross-compilation (include armeabi-v7a for older 32-bit compat if needed)
cargo ndk -t arm64-v8a -t armeabi-v7a -t x86_64 -o android/app/src/main/jniLibs build --manifest-path rust/Cargo.toml -p tkn-ffi --release

# Fuzzing malformed packets
cargo fuzz run parse_packet

# Security audit
cargo audit --file rust/Cargo.lock

# Kotlin/Android unit tests, Room tests, build & lint
.\gradlew.bat testDebugUnitTest assembleDebug lintDebug
.\gradlew.bat :core:database:connectedDebugAndroidTest

# SLM grounding eval harness
python scripts/eval_slm.py --fixtures scripts/eval_fixtures.jsonl
```

### Manual multi-version device verification
Test on **Android 15/16 (primary)** AND **Android 12 or older (compatibility)**:
1. Verify 16 KB ELF page-size alignment of packaged `.so` files (Android 15/16 requirement).
2. Compare `PermissionSignalProbe` vs. Android Privacy Dashboard across API levels; record differences in `docs/gate1_probe.md`.
3. Verify browsing, video streaming, Wi-Fi ↔ cellular handoff, screen-off continuity, notification permission flow (API 33+), and external VPN `onRevoke()` cleanup.
4. Verify API 26–28 graceful fallback when `getConnectionOwnerUid()` is unavailable (no crashes; explicit `UNATTRIBUTED` / `DNS_CACHE_CORRELATED` labels).
5. Verify DNS/tracker matching, background tagging (Usage Access on/off), and honest `UNKNOWN` output with Private DNS (DoT/DoH).
6. Test AI explanations with & without a `.litertlm` model loaded; cross-check every cited evidence ID against Room records.
7. Profile 24-hour battery delta (`dumpsys batterystats`), total/native RAM (`dumpsys meminfo`), APK size per ABI, SQLite growth/day, SAF JSON export, and full wipe.

---

## 11. Key Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Two-language build complexity (NDK / `cargo-ndk` / UniFFI) | Pin versions early; keep `tkn-ffi` surface minimal and coarse-grained; verify round-trip before building features. |
| 16 KB page-size load failure on Android 15/16 | Build with NDK r28+ and `-Wl,-z,max-page-size=16384`; verify ELF headers in CI/manual check. |
| Older Android API crashes (`getConnectionOwnerUid`, `PackageInfoFlags`, `POST_NOTIFICATIONS`) | Explicit SDK_INT guards + compatibility matrix testing on Android 12 or older (and API 26–28 emulator). |
| Memory/fd leaks or deadlocks across `protect(fd)` callback | Never hold Rust mutex across JNI callback; strict shutdown token; fuzz `tkn-net` parsers on desktop. |
| Cross-ABI APK bloat | Ship `arm64-v8a` (+ `armeabi-v7a` only if needed); enable `lto`, `opt-level = "z"`, `strip = true`. |
| Hidden/limited permission history | Gate 1 empirical probe; explicit UI coverage badges; never fake zeroes. |
| Broken internet under local VPN | Tested `protect(fd)` forwarder + `addDisallowedApplication(self)`. |
| VPN conflict with other VPN apps | Detect `onRevoke()`, stop Rust loop, explain 1-VPN rule. |
| Encrypted DNS / QUIC / raw IPs | Optional unencrypted SNI fallback in `tkn-net`; report `UNKNOWN` instead of guessing. |
| SLM hallucinations / OOM / battery | Structured JSON input, `OutputValidator` ID/overclaim check, triggered-only runs, optional model, deterministic fallback. |
| OEM background kills / reboot FGS | Test multiple OS versions/OEMs; document limits; notify user to restart after reboot if needed. |
| Play Store policy rejection | Plan `specialUse` & data disclosures early; review Play VPN policy. |
