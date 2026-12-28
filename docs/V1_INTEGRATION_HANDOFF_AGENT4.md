# AetherDroid Unified v1.0 Engineering Candidate — Agent 4 Independent Verification Handoff

**Date:** 2026-12-28  
**Integration Authority:** Agent 1 / Head (`release/v1.0-integration`)  
**Safety Compliance:** **ZERO VMs launched** while user gaming (`RobloxPlayerBeta.exe`) was active; zero driver/registry/system modifications; sibling workspaces untouched.

---

## 1. Unified Candidate Repositories & Exact Revisions

| Repository | Unified Branch | Integrated Contributions | Status |
| :--- | :--- | :--- | :--- |
| **`legendary-cookie/aetherdroid`** | `release/v1.0-integration` | Agent 1 `release/v0.9.2-rc @ 6c240f6` + Agent 2 `feat/v092-rc-consumer-integration @ e7fe569` (WASAPI audio, built-in pinned TLS, per-device `DeviceNonceCache`, desktop audio RBAC, runtime-gen audio binding, TLS pairing UI, Android 11/12L plan) + Agent 3 `feat/v092-rc-visual-integration @ 994c943` (live visual-macros/keymaps/agent GUI, sealed offline `--qa-fixture` client, `aether-home` v1.0) + v1.0 `K32GetPerformanceInfo` Private Commit telemetry, Gaming/Balanced/Eco/AFK profiles, Level-4 strict compat harness, Licensing ADR, `PairingAttemptPermit` & `ReparseSafeDir` hardening | **Built, Tested & Ready for Agent 4** |
| **`legendary-cookie/aetherlink-android`** | `release/v1.0-integration` (`58a1e4a2b27dcfe2e7d6d7688fdb233c924d3707`) | Agent 1 `release/v0.9.2-rc @ 76e68d1` (`H264StreamPlayer.kt` NAL overflow + `zeroCount` + type-5 IDR hardening) + Agent 2 `feat/v092-rc-consumer-integration @ b6095ee` (strict URI/no-redirect `PinnedTls.openAuthenticatedConnection`, stream nonces, strict boolean `releaseInputs` ack, two-thread `AudioStreamPlayer`, `AudioJitterBuffer`) + Agent 3 `feat/v092-rc-visual-integration @ fe148cf` (`AetherLinkVisualTest.kt`, `ViewOnly` gates, 150% font scale) + v1.0 hard-bounded coalescing `BoundedInputQueue` with release retry & per-frame `VideoClockSnapshot` monotonic A/V sync | **Gradle Unit + Robolectric + APK PASS** |
| **`legendary-cookie/aether-os`** | `main` (`663e3652a33260aa536d3eb20c5b8a9a2bb0a6cf`) | Linux `6.12.38-android16-aetheros+` kernel provenance, 96 GKI + 44 Goldfish closed-set router, containment-hardened `export-kernel-corresponding-source.sh`, published 239 MB GPLv2 §3 corresponding-source release (`https://github.com/legendary-cookie/aether-os/releases/tag/kernel-v6.12.38-aetheros-r1`, `11/11` `sha256sum -c` PASS) | **Published & Verified** |
| **`legendary-cookie/aetherdroid-docs`** | `main` | Mirrors all v0.9.2 & v1.0 engineering docs, Agent 3 `design/` system/tokens/wallpapers/screenshots (`123db36`), and all v0.9.2 + v1.0 benchmark JSONs | **Mirrored & Pushed** |

**Canonical Unified Draft PRs for Agent 4 & User Review:**
- `https://github.com/legendary-cookie/aetherdroid/pull/7` (`release/v1.0-integration` -> `main`, Codex `gpt-6.3-astra` **`VERDICT: PASS` — 0 P0 / 0 P1 / 0 P2**)
- `https://github.com/legendary-cookie/aetherlink-android/pull/7` (`release/v1.0-integration` -> `main`, Codex `gpt-6.3-astra` **`VERDICT: PASS` — 0 P0 / 0 P1 / 0 P2**)

### Exact Deduplication Summary (Zero Duplicate Frameworks Retained)
- **Safety coordinator:** Canonical `crates/aetherdroid-lab` ONLY (`backend/src/lab_safety.rs` and duplicate `gui/src/lab_safety.rs` remain retired).
- **Backup/restore & installer:** Retained hardened v0.9.2-rc `aetherdroid-storage` (versioned SHA-256 manifest + identity-bound atomic restore journal) and `aetherdroid-setup` (strict external `--checksums`, 1:1 staging, full rollback).
- **AetherLink H.264 parser:** Preserved `76e68d1` `discardingOversizedNal` + preserved `zeroCount` + type-5 IDR gating while adding PR #4's `PinnedTls` + `X-Aether-Stream-Clock-Us`.
- **Android tests:** Preserved BOTH Agent 3's Robolectric `AetherLinkVisualTest.kt` AND Agent 2's `AudioJitterBufferTest.kt`, `BoundedInputQueueTest.kt`, `PinnedTlsTest.kt`.

---

## 2. Verified Release Binary SHA-256 Manifest (`CFG=True`, `ASLR=True`, `DEP=True`, `path_leak=False`)

Built with `CARGO_ENCODED_RUSTFLAGS` (`-C control-flow-guard=yes` + `--remap-path-prefix`) and zero `CARGO_MANIFEST_DIR` path embeds:

| Binary | SHA-256 Prefix (16) | Full SHA-256 | CFG / ASLR / DEP | Local User Path Leak |
| :--- | :--- | :--- | :---: | :---: |
| `target\release\aetherdroidd.exe` | `15c48bc895d4d5ec` | `15c48bc895d4d5ec74fea4145d3e9d2d54f2350fd55828181329c279b2b594b8` | **True / True / True** | **False** |
| `target\release\aether-lab.exe` | `2e4d2608170ac236` | `2e4d2608170ac23604504e79c66f276fc284bcd369984f36facfd41cec1016e6` | **True / True / True** | **False** |
| `target\release\AetherDroid-Setup.exe` | `d092272a894bbe0d` | `d092272a894bbe0d5a196b0f0c9937d51c69893db033abee8b31da142f6fcefc` | **True / True / True** | **False** |
| `target\release\AetherDroid.exe` | `fa92cd9890b3e19b` | `fa92cd9890b3e19babf8059467cb587018ccef8e0a0056f8486d1b4c0a454253` | **True / True / True** | **False** |

---

## 3. Executed Automated Verification Gates (Exact Candidate)

| Verification Gate | Command / Artifact | Result |
| :--- | :--- | :---: |
| **Rust Format & Lint** | `cargo fmt --all -- --check && cargo clippy --workspace --all-targets -- -D warnings` | **PASS (0 warnings)** |
| **Rust 20-Crate Test Suite** | `cargo test --workspace` | **165/165 PASS (0 failed)** |
| **AetherLink Android (Unified)** | `gradle :app:testDebugUnitTest :app:assembleDebug --no-daemon` (`aetherlink-android @ 58a1e4a`) | **BUILD SUCCESSFUL** |
| **AetherHome Android v1.0** | `gradle :app:testDebugUnitTest :app:assembleDebug --no-daemon` (`aether-home`) | **BUILD SUCCESSFUL** |
| **Python Agent SDK** | `PYTHONPATH=sdk/python uv run python -m unittest discover -s sdk/python/tests -v` | **3/3 OK** |
| **PowerShell AST Check** | All `packaging/*.ps1`, `scripts/*.psm1`, `scripts/*.ps1` | **`PS_AST_ERRORS=0`** |
| **v0.9.2 Zero-VM Regressions** | `benchmarks/v092_zero_vm_regression_results.json` | **19/19 PASS (`vm_launched: false`)** |
| **Agent 4 Zero-VM Suite** | `benchmarks/v092_agent4_zero_vm_suite_results.json` | **29/29 fuzz + 17/17 security + 13/13 installer PASS** |
| **DEF-RT-003/004 Contract Harness** | `benchmarks/v092_def_rt_003_004_regression.json` | **6/6 APK SHA-256 + `daemon_contract_self_test.passed: true`** |
| **v1.0 Strict Compat & Unified Contracts** | `benchmarks/v10_strict_compat_and_contracts.json` | **PASS (Level-4 grader 8/8, Lab preflight predicate 4/4, 6/6 APK SHA-256, pinned TLS handshake, Gaming/Balanced/Eco/AFK profiles, Win32 `K32GetPerformanceInfo` commit truth, paired-device audio RBAC 401/403)** |
| **Dependency & Secret Scans** | `osv-scanner --lockfile=Cargo.lock` & `gitleaks git` | **0 Critical/High/Med/Low CVEs; 0 secret leaks** |
| **Kernel GPLv2 §3 Source Bundle** | `export-kernel-corresponding-source.sh` (`aether-os @ 663e365`) | **239 MB bundle, `11/11` `sha256sum -c` OK** |

---

## 4. Explicit Open Release Gates (Required Before Final Public Release / `GOAL_COMPLETE`)

Per the v1.0 Completion Policy, this candidate is **ready for Agent 4 independent verification and user design review**, and does **not** prematurely claim public binary release readiness while these five external gates remain open:
1. **Agent 4 Independent Verification of Exact Candidate:** Execute `docs/V1_CONTROLLED_HARDWARE_VALIDATION_PLAN.md` against `release/v1.0-integration` once a dedicated non-gaming window is approved.
2. **RX 9070 XT Hardware GPU Stability Validation:** Controlled single-VM and multi-VM hardware-Vulkan validation (zero crashes/TDRs/freezes) + real Private Commit / System Commit comparison against MuMuPlayer & LDPlayer.
3. **Physical S22 Ultra Unlocked E2E Verification:** Live MediaCodec H.264 + decoupled WASAPI audio + pinned TLS local Wi-Fi test on the unlocked Galaxy S22 Ultra.
4. **Public Binary Redistribution Licensing Clearance (`DEF-LIC-001`):** Public binary redistribution of `aether-vm-x86_64.exe`, `aether-qemu-img.exe`, `bin64/*`, and `kernel-ranchu` remains **BLOCKED** pending the `crosvm` WHPX + FFMPEG-free `gfxstream` transition selected in `docs/V1_LICENSING_ARCHITECTURE_DECISION.md`, clean-checkout kernel hosting, and legal sign-off.
5. **User Visual Design Approval:** Final user review and approval of the unified Fluent v1.0 desktop application, AetherHome v1.0, and unified AetherLink mobile UI.
