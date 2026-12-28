# AetherDroid v0.9.2 — Controlled Multi-Agent Integration Plan & Ownership Matrix

**Integration Branch (`aetherdroid`):** `release/v0.9.2-rc` (branched cleanly from `main @ 5128ad7` -> host-safety hardening `650d43d` -> security/data-integrity remediation `60118a8` -> controlled multi-agent integration)  
**Integration Branch (`aetherlink-android`):** `release/v0.9.2-rc` (`3b98070`, verified with Gradle `testDebugUnitTest assembleDebug`)  
**Sibling Workspaces Policy:** `aetherdroid-v090-integration`, `aetherdroid-qa-lab`, and `aetherdroid-parallel` were **never modified**; all PR refs were fetched read-only via `git fetch origin pull/N/head:pr-N`.

---

## 1. Reviewed Pull Requests & Branch Topology

### 1.1 `legendary-cookie/aetherdroid`

| PR | Head Commit | Author Workstream | Relationship to Other PRs | Integration Disposition |
| :--- | :--- | :--- | :--- | :--- |
| **PR #1** | `3a4212a` | Agent 2 (Phase 1–2: contracts, gaming, catalog, agent, redroid, Python SDK, Aether Home v0.9.0) | Strict ancestor of PR #3 (`e7095fe` contains every commit of PR #1 plus Phase 3) | **Superseded & absorbed cleanly via `e7095fe`** |
| **PR #2** | `2700aa6` | Agent 3 (v1.0 Fluent desktop UI, brand assets, Win11 DWM chrome, Aether Home v1.0 wallpapers/adaptive icons/visual tests, Agent 2 Phase 3 UI merge, DEF-UI-003/006/007/008/010 fixes) | Diverged from `449dc48`; includes duplicate `gui/src/lab_safety.rs` (`3c4cd4b` / `2700aa6`) | **Selectively integrated:** Brand assets, Aether Home v1.0, and Fluent GUI modules (`theme.rs`, `icons.rs`, `widgets.rs`, `components.rs`, `modals.rs`, `win32_dwm.rs`, `qa_fixture.rs`, `emulator_window.rs`, `main.rs`) integrated; **duplicate `gui/src/lab_safety.rs` RETIRED** and replaced with a thin canonical adapter backed 100% by `aetherdroid-lab`. |
| **PR #3** | `aa80eb5` | Agent 2 (Phase 1–3 complete @ `e7095fe`, followed by duplicate `backend/src/lab_safety.rs` in `58b80a4..aa80eb5`) | Superset of PR #1; commits `58b80a4..aa80eb5` overlap Agent 1's canonical `crates/aetherdroid-lab` | **Selectively integrated from clean Phase 3 tip `e7095fe`:** All 5 new crates, `integrated_api.rs`, `runtime_adapter.rs`, `link/src/streaming.rs`, Python SDK, CLI subcommands, and `setup` rollback/preflight integrated; **duplicate `backend/src/lab_safety.rs` (`58b80a4..aa80eb5`) OMITTED/RETIRED**. |

### 1.2 `legendary-cookie/aetherlink-android`

| PR | Head Commit | Author Workstream | Integration Disposition |
| :--- | :--- | :--- | :--- |
| **PR #1** | `1535e0f` | Agent 2 (low-latency MediaCodec hints, tiered CodecException recovery, gamepad/AIMD API, safe-area insets) | **Strict ancestor of PR #3; absorbed in full** |
| **PR #2** | `760fced` | Agent 3 (v1.0 calm mobile UI, cutout-safe gamepad, Android 13+ adaptive icons, 150% font-scale polish, Robolectric `AetherLinkVisualTest`, PLUS integrated Agent 2 FIFO queue & ViewOnly gates) | **Integrated as base of `release/v0.9.2-rc`** |
| **PR #3** | `8f18cf4` | Agent 2 (multi-touch, single-consumer FIFO `inputQueue` for touch/gamepad/shoulders/D-pad/Select/Start/release-on-dispose, `.gitignore`) | **Verified parity (`AetherLinkApi.kt`, `H264StreamPlayer.kt`, `CodecRecoveryPolicyTest.kt` identical to PR #2; FIFO shoulder/D-pad/touch/ViewOnly gates present in PR #2 `MainActivity.kt`); cherry-picked `.gitignore` + added 4 MiB `nalBuf` OOM bound (`DEF-SEC-010 #4`) & redacted personal Tailscale IP in `StreamMathTest.kt`.** |

---

## 2. Explicit File & Subsystem Ownership Matrix

| Subsystem / Files | Authoritative Owner | Reconciled Capabilities Preserved |
| :--- | :--- | :--- |
| `crates/aetherdroid-lab/`, `crates/aetherdroid-backend/`, `crates/aetherdroid-security/`, `crates/aetherdroid-storage/`, `crates/aetherdroid-whpx/`, `crates/aetherdroid-core/`, `crates/aetherdroid-governor/`, `scripts/AetherLabCoordinator.psm1` | **Agent 1 (Runtime, Safety, Security & Storage Authority)** | v0.9.1 Qt-free `aether-vm-x86_64.exe`, AetherOS 16, Digitalis, source-built 6.12.38 guest kernel, SHM v2, VirtIO ballooning, transactional Quickboot, canonical machine-wide `aetherdroid-lab` coordinator (schema v2), `-grpc-use-token` auth (`DEF-SEC-001`), DACL & path hardening (`DEF-SEC-002/007`), atomic backups & fail-closed `instances.json` (`DEF-DATA-001..003`). |
| `crates/aetherdroid-contracts/`, `crates/aetherdroid-gaming/`, `crates/aetherdroid-catalog/`, `crates/aetherdroid-agent/`, `crates/aetherdroid-redroid/`, `crates/aetherdroid-daemon/src/{integrated_api.rs,runtime_adapter.rs}`, `crates/aetherdroid-link/src/streaming.rs`, `sdk/python/` | **Agent 2 (Gaming, Catalog, Opt-In Agent & Streaming Authority)** | 10-kind keymap + XInput + visual macros + multi-instance sync, Android 9–16 catalog + ELF ABI audit, opt-in TOCTOU-hardened Aether Agent (`approved_apk_root` fail-closed + private immutable APK staging) + Python SDK, experimental ReDroid backend, anti-SSRF relay allowlist & AIMD congestion controller. |
| `assets/brand/`, `aether-home/`, `crates/aetherdroid-gui/src/{theme.rs,icons.rs,widgets.rs,components.rs,modals.rs,win32_dwm.rs,qa_fixture.rs}` | **Agent 3 (Visual Design, Brand & Native Fluent UI Authority)** | Direction C Hybrid Fluent v1.0 desktop UI, Win11 DWM rounded chrome, icon pack, 4 AetherOS studio wallpapers, Android 13+ adaptive icons, Robolectric Compose visual regression tests. |
| `crates/aetherdroid-daemon/src/main.rs`, `crates/aetherdroid-link/src/lib.rs`, `crates/aetherdroid-setup/src/main.rs`, `crates/aetherdroid-cli/src/main.rs`, `crates/aetherdroid-gui/src/{main.rs,client.rs,emulator_window.rs,lab_safety.rs}` | **Shared — Reconciled by Agent 1 (Release Integrator)** | Combines all 3 agents cleanly: Agent 1's security/data-integrity/lab-coordinator invariants + Agent 2's integrated APIs, input locks, split multi-touch, owner-only agent token via Win32 DACL, CLI subcommands, and `setup` rollback/preflight + Agent 3's Fluent v1.0 UI wired to canonical `aetherdroid-lab` (`CREATE_SUSPENDED` daemon verification & guarded lifecycle endpoints). |

---

## 3. Eliminated Duplications & Conflict Resolutions

1. **Duplicate Lab Coordinators Eliminated:**
   - Omitted PR #3's `crates/aetherdroid-backend/src/lab_safety.rs`.
   - Replaced PR #2's 967-line `crates/aetherdroid-gui/src/lab_safety.rs` with a thin presentation-layer adapter querying canonical concurrency ceilings (`CoordinatorState::effective_max_concurrent_vms`), manifest verification, quarantine checks, driver-health holds, and active-gaming detection directly from `crates/aetherdroid-lab` (with canonical admission always enforced by the daemon and `aetherdroid-lab`).
2. **Daemon `write_owner_only_token` Hardened:**
   - Replaced Agent 2's `icacls.exe` subprocess call with Agent 1's native Win32 `aetherdroid_security::harden_secret_file_permissions` (`ConvertStringSecurityDescriptorToSecurityDescriptorW` + `SetNamedSecurityInfoW` with `PROTECTED_DACL_SECURITY_INFORMATION`, zero shell subprocesses, immune to localized group names or missing `%USERNAME%`).
3. **GUI Listener Trust & Lifecycle Protection Preserved on Fluent v1.0 Shell:**
   - Enforced positive `aetherdroidd.exe` executable-name + SHA-256 digest verification and `(pid, creation_filetime, image_path)` listener binding inside `DaemonClient::ensure_verified_listener()` BEFORE transmitting the HostAdmin bearer token on any HTTP request (plus `CREATE_SUSPENDED` pre-resume verification on autostart and disabling background polling on verification failure), while keeping Agent 3's `AETHERDROID_DAEMON_PORT`/`AETHERDROID_DATA_DIR`/`AETHERDROID_NO_AUTOSTART` isolation overrides and `agent4_defect_contract_tests`.
4. **Setup Uninstall Cleanup Reconciled with Rollback:**
   - Integrated Agent 2's symlink-hardened `snapshot_for_rollback`, `rollback_installation`, and `run_preflight` alongside Agent 1's `DEF-SEC-006` unlisted-ZIP fail-closed check and `DEF-PKG-003`/`004` manifest-tracked `AetherDroid-Setup.exe` & `.rollback/` cleanup (verified 0 leftovers on uninstall).
5. **Transitive `quick-xml 0.30` CVEs Eliminated:**
   - Disabled unused `accesskit` default feature on `eframe 0.31` in `crates/aetherdroid-gui/Cargo.toml` (removing `RUSTSEC-2026-0194/0195/0724` chain).
