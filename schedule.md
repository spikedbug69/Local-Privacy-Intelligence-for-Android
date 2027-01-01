# TKN — Personalized 2027 Schedule, Learning Plan & Due Date

- **App Name:** **TKN** *(from "TAKEN")* — Local Privacy Intelligence for Android
- **Stack:** **Kotlin** (Android/Compose/Room/LiteRT-LM) + **Rust** (`tkn-net`/`tkn-intel`/`tkn-core`/`tkn-ffi`/`tkn-cli`) + **Python** (offline SLM eval)
- **Final Project Due Date:** **Sunday, June 6, 2027** *(relaxed ~6–8 hrs/wk outside exam blackouts)*
- **Pre-Exam Safe Milestone (Gate 3 — Non-AI MVP):** **Sunday, April 25, 2027**
- **Test Matrix:** **Android 15/16** *(primary)* + **Android 12 or older** *(compatibility)*

---

## 1. Starting Skill Baseline

| Skill | Current Level | Schedule Impact |
|---|---|---|
| **Python** | Known | **0 weeks learning** — jump straight to `scripts/eval_slm.py` |
| **MySQL** | Known | **~0.5 week** only — skip SQL basics; learn Android Room DAOs/`Flow`/migrations |
| **Rust** | Most of official learning path done | **~1 week targeted ramp** — focus on `serde`, `thiserror`, byte slices, `cargo-ndk`, UniFFI |
| **Java** | Familiar (rusty) | **~1.5 weeks** for **Kotlin** — focus on null safety, data/sealed classes, coroutines & `Flow` |
| **Jetpack Compose** | New | **~1.5–2 weeks** — declarative UI, state hoisting, `ViewModel`/`StateFlow`, Navigation, Material 3 |

*Local tools already installed:* `rustc 1.98.1`, `cargo`, `rustup`, `git`, `python`.  
*No C/C++ learning required.*

---

## 2. Protected Blackout Windows

- **GATE 2027 Prep & Exam:** **Mon, Jan 25 – Sun, Feb 7, 2027** *(exam expected ~Feb 6–7, exact date TBD)* → **0 hrs/week project load** (slide ±1 week if official date changes).
- **May 2027 Semester Exams:** **Mon, May 3 – Sun, May 23, 2027** *(exact dates TBD)* → **0 hrs/week project load** (adjust once official timetable releases).
- **Misc Life Buffer:** Built-in lighter weeks (4–6 hrs/wk before GATE; flexible **W17** buffer Apr 26 – May 2) and relaxed **~6–8 hrs/wk** post-GATE budget.

---

## 3. Prep Weekend: Sat Jan 2 – Sun Jan 3, 2027 (~3–4 hrs)

- [ ] Install **Android Studio** (JDK 17+, Android SDK 35/36, **Android NDK r28+** for 16 KB page-size support, Build-Tools, Platform-Tools/`adb`).
- [ ] Add Rust Android targets and `cargo-ndk`:
  ```powershell
  rustup target add aarch64-linux-android armv7-linux-androideabi x86_64-linux-android
  cargo install cargo-ndk
  ```
- [ ] Enable USB debugging on your **Android 15/16** device and **Android 12 or older** device; confirm `adb devices` lists them.
- [ ] Log device details (model, Android version, API level, CPU ABI `arm64-v8a`/`armeabi-v7a`, OEM) in `docs/devices.md`.

---

## 4. Milestone Summary

| Milestone | Target Date | Definition of Done |
|---|---|---|
| **M0: Learning Complete & UniFFI Proof** | Sun, Feb 21, 2027 | Kotlin + Compose + Room + API/VPN basics learned; `tkn-ffi` `classifyDomain` round-trip runs on phone |
| **GATE 1: Permission & API Probe** | Sun, Mar 7, 2027 | `docs/gate1_probe.md` populated on Android 15/16 **and** Android 12/older |
| **GATE 2: Live VPN & Attribution** | Sun, Mar 28, 2027 | Stable internet under `TknVpnService`, Rust forwarding + `protect(fd)` + API 29+ UID lookup + `onRevoke()` tested |
| **GATE 3: Non-AI MVP (Pre-Exam Lock)** | **Sun, Apr 25, 2027** | Full 5-tab UI, tracker/SDK DB, rules, timeline, daily summaries, Export/Delete — **100% useful without AI** |
| **GATE 4: Grounded Optional SLM** | Sun, May 30, 2027 | `LiteRT-LM` integrated, Rust `OutputValidator` verified, Python eval comparing 2 models (`docs/slm_eval.md`) |
| **GATE 5: FINAL PROJECT DUE DATE** | **Sun, Jun 6, 2027** | Multi-version benchmarks (battery/RAM/ABI/16 KB/DB), false-positive & security audit, demo, tagged `v0.1.0-prototype` |

---

## 5. Week-by-Week Action Plan (~6–8 hrs/wk outside blackouts)

### Stage 1: Light Pre-GATE Start (Weeks 1–3)

| Week | Dates | Hrs | Focus | Concrete Actions & Exit Check |
|---|---|---|---|---|
| **W01** | Mon Jan 4 – Sun Jan 10 | 5 | **Tooling + Rust Targeted Ramp** | Finish Android Studio/NDK/`cargo-ndk` setup if pending. Refresh `serde`, `thiserror`, byte slices (`&[u8]`). Build tiny IPv4 header parser crate + `cargo test`. |
| **W02** | Mon Jan 11 – Sun Jan 17 | 6 | **Kotlin Fast-Track (from Java)** | Learn null safety (`?`/`?:`), `data class`, `sealed interface`, extension functions, lambdas, coroutines & `Flow`/`StateFlow`. Write TKN epistemic enums + `Flow` batcher test. |
| **W03** | Mon Jan 18 – Sun Jan 24 | 4 | **Jetpack Compose Intro** *(light taper)* | Learn `@Composable`, `Column`/`Row`/`LazyColumn`, `remember`, `mutableStateOf`, state hoisting, Material 3. Run a 1-screen TKN starter app on your phone via `adb`. |

### Stage 2: GATE 2027 Blackout (Weeks 4–5 — PROTECTED)

| Week | Dates | Hrs | Focus |
|---|---|---|---|
| **W04** | Mon Jan 25 – Sun Jan 31 | **0** | **GATE 2027 Final Revision** — Project paused |
| **W05** | Mon Feb 1 – Sun Feb 7 | **0** | **GATE 2027 Exam Week** *(~Feb 6–7)* — Project paused |

### Stage 3: Finish Learning + UniFFI Bridge (Weeks 6–7)

| Week | Dates | Hrs | Focus | Concrete Actions & Exit Check |
|---|---|---|---|---|
| **W06** | Mon Feb 8 – Sun Feb 14 | 7 | **Compose Architecture + Room** | Learn `ViewModel` + `StateFlow` UDF, Navigation Compose (5-tab TKN shell: Overview, Apps, Timeline, Assistant, Settings). Learn Room `@Entity`/`@Dao`/`@Database` + `Flow` queries (skipping SQL basics thanks to MySQL). Read Khedkar et al. (2026) key sections. |
| **W07** | Mon Feb 15 – Sun Feb 21 | 7 | **Android Privacy/VPN APIs + UniFFI Proof** | Study `PackageManager` (API 33+ flags vs. legacy), `<queries>`, `POST_NOTIFICATIONS` (API 33+), `AppOpsManager`, `UsageStatsManager`, `VpnService` (`specialUse`, `protect(fd)`), and **UniFFI**. **M0 Check:** call Rust `classifyDomain` from Kotlin on your Android 15/16 phone (`cargo-ndk`, 16 KB aligned). |

### Stage 4: Core Build & Pre-Exam Non-AI MVP (Weeks 8–16)

| Week | Dates | Hrs | Phase / Gate | Concrete Actions & Exit Check |
|---|---|---|---|---|
| **W08** | Mon Feb 22 – Sun Feb 28 | 7 | **B1: Inventory & Room DB** | Scaffold `rust/` workspace (`tkn-core`, `tkn-intel`, `tkn-net`, `tkn-ffi`, `tkn-cli`) + `android/` modules. Implement `AppInventoryCollector` (shared-UID safe, API 33+ guarded), Room `TknDatabase` (WAL, indexed, retention), and Installed Apps list UI. |
| **W09** | Mon Mar 1 – Sun Mar 7 | 7 | **B1: Permission Probe → GATE 1** | Build `PermissionSignalProbe` & `MonitorCapabilityEntity`. Test on **Android 15/16** and **Android 12/older** vs. Privacy Dashboard. **GATE 1 (Sun, Mar 7):** `docs/gate1_probe.md` documents exact per-version visibility. |
| **W10** | Mon Mar 8 – Sun Mar 14 | 7 | **B2: Rust `tkn-net` Parsers** | Zero-copy IPv4/IPv6/TCP/UDP/DNS (+ opt. TLS SNI) parsers, TTL DNS cache, 60-sec flow bucketing. Add byte fixtures + `cargo test` + `cargo clippy`. |
| **W11** | Mon Mar 15 – Sun Mar 21 | 7 | **B2: Rust Forwarder & Fuzzing** | Implement local TCP/UDP/DNS forwarding loop calling Kotlin `protectSocket(fd)` callback; add `cargo fuzz` smoke check on packet parser. Skim MVPNalyzer notes. |
| **W12** | Mon Mar 22 – Sun Mar 28 | 8 | **B2: `TknVpnService` & UID → GATE 2** | Wire `TknVpnService` (`specialUse`, consent sheet, `POST_NOTIFICATIONS`, Pause/Stop notification, `addDisallowedApplication(self)`, `onRevoke()` cleanup). Implement API 29+ `getConnectionOwnerUid()` with graceful fallback on API 26–28. **GATE 2 (Sun, Mar 28):** stable browsing/video, Wi-Fi↔cell & VPN conflict verified on both Android versions. |
| **W13** | Mon Mar 29 – Sun Apr 4 | 7 | **B3: Domain/SDK Intel (`tkn-intel`)** | Build `data/tracker_intelligence_v1.json` (SDK-level tags informed by Koch & Rodriguez 2025). Finish reverse-label suffix trie, hot-swap validator, `tkn-cli validate-intel`. |
| **W14** | Mon Apr 5 – Sun Apr 11 | 7 | **B3: Rules & Evidence (`tkn-core`)** | Implement `RuleEngine`, contextual scoring (Alkinoon 2025), `BaselineCalculator`, `EvidenceBuilder` JSON + token cap. Verify with `cargo test --workspace`. |
| **W15** | Mon Apr 12 – Sun Apr 18 | 8 | **B3: Full 5-Tab Compose UI** | Complete Overview, Apps/Detail (declared vs. observed, domains, background ratio, rule breakdown, limitations), Timeline (epistemic badges, no causal arrows), Assistant (deterministic SQL mode), Settings/Transparency. |
| **W16** | Mon Apr 19 – Sun Apr 25 | 7 | **B3: Workers & MVP Lock → GATE 3** | Wire `DailySummaryWorker`, `RetentionCleanupWorker`, SAF JSON Export & Delete All History. Smoke-test full offline flow on Android 15/16 + Android 12/older. **GATE 3 / PRE-EXAM MVP (Sun, Apr 25):** tag `v0.1.0-mvp`. |
| **W17** | Mon Apr 26 – Sun May 2 | 0–5 | **Buffer / Exam Transition** | Absorb any slip from W08–W16, record MVP demo video, or stop early to prep for May semester exams. |

### Stage 5: May Semester Exams Blackout (Weeks 18–20 — PROTECTED)

| Week | Dates | Hrs | Focus |
|---|---|---|---|
| **W18–W20** | Mon May 3 – Sun May 23 | **0** | **Semester Exams** *(exact dates TBD)* — Project paused |

### Stage 6: Post-Exam SLM, Multi-Version Benchmarks & Final Ship (Weeks 21–22)

| Week | Dates | Hrs | Phase / Gate | Concrete Actions & Exit Check |
|---|---|---|---|---|
| **W21** | Mon May 24 – Sun May 30 | 10 | **B4: Optional SLM & Eval → GATE 4** | Skim PALMBENCH/SlimLM notes. Integrate `litertlm-android` (`LiteRtLmAdapter` + `NoOpSlmAdapter` + external `.litertlm` picker), prompt templates, and Rust `OutputValidator`. Use your **Python** skills to run `scripts/eval_slm.py` (20–30 synthetic fixtures) comparing 2 quantized small models. **GATE 4 (Sun, May 30):** `docs/slm_eval.md` saved; 0 payload-decryption hallucinations. |
| **W22** | Mon May 31 – Sun Jun 6 | 10 | **B5: Benchmarks, Audit & Ship → GATE 5** | Full **Android 15/16 vs. Android 12/older** matrix (`docs/benchmarks.md`): 24-hr battery delta (`dumpsys batterystats`), total+native RAM (`dumpsys meminfo`), APK size/ABI, **16 KB page alignment check**, DB growth/day. Run `cargo audit`, `clippy`, Android Lint; false-positive audit on 10–15 apps; polish README & demo; tag `v0.1.0-prototype`. **FINAL DUE DATE: Sun, Jun 6, 2027.** |

---

## 6. Practical Rules for Final Semester

1. **Sunday 10-minute reset:** check off the week's exit check and log actual hours/blockers in `docs/progress_log.md`.
2. **Hard exam blackouts:** zero coding guilt during **GATE (Jan 25 – Feb 7)** and **May semester exams (May 3 – May 23)**.
3. **Commit every session** so resuming after an exam break takes 5 minutes.
4. **Scope valve:** if a week slips by >50%, trim optional extras (e.g., TLS SNI fallback, scheduled background SLM runs) — never compromise **Gate 3 (Non-AI MVP)**.

---

## 7. Final Acceptance Checklist (Sun, Jun 6, 2027)

- [ ] `cargo test --workspace`, `cargo clippy`, `cargo audit`, `cargo ndk` (`arm64-v8a` + compat ABI, 16 KB aligned), `.\gradlew.bat assembleDebug testDebugUnitTest lintDebug` all pass
- [ ] `docs/gate1_probe.md`, `docs/slm_eval.md`, and `docs/benchmarks.md` populated from **Android 15/16** and **Android 12 or older** devices
- [ ] App works completely offline and without the SLM enabled
- [ ] VPN disclosure, `POST_NOTIFICATIONS` prompt (API 33+), Pause/Stop notification, `onRevoke()`, Export JSON, and Delete All verified
- [ ] Tagged GitHub release `v0.1.0-prototype` pushed
