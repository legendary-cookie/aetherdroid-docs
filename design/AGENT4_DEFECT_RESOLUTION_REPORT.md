# Agent 4 Visual & Functional UI Defect Resolution Report (`DEF-UI-*`)

**Owner:** Agent 3 (Product Design & Native UI/UX Engineering)
**Date:** 2026-12-28
**Audited Against:** Agent 4 `DEFECT_REGISTER.md` (`QA-DEF-001`) & `VISUAL_QA_REPORT.md` (`QA-UI-001`)
**Target Branches:**
- `legendary-cookie/aetherdroid` → `feat/professional-product-design` (Draft PR #2)
- `legendary-cookie/aetherlink-android` → `feat/professional-product-design` (Draft PR #2)
- `legendary-cookie/aetherdroid-docs` → `feat/professional-product-design` (Draft PR #1)

> **Release Policy Notice:** Agent 4's independent `FAIL` verdict remains a hard production release blocker until re-verified against the exact integrated candidate. Compilation, unit tests, and offline captures do **not** constitute final visual acceptance or live daemon sign-off.

---

## 1. Mandatory Target Defects Resolved (`DEF-UI-003`, `006`, `007`, `008`, `010`)

| Defect ID | Severity | Root Cause Confirmed by Reproduction Review | Concrete Implementation Fix | Verification Evidence |
|---|:---:|---|---|---|
| **`DEF-UI-003`** | P2 | `main.rs` called `al.as_array()` on `/api/v1/audit`, whereas daemon returns `{"entries": [...]}` — Audit Log panel was always blank. | Added `parse_audit_entries(&Value)` in `crates/aetherdroid-gui/src/main.rs` parsing `entries` first with legacy array fallback, wired directly into background poller. | Unit test `agent4_defect_contract_tests::def_ui_003_parses_wrapped_entries_and_legacy_array` **PASS** |
| **`DEF-UI-006` & `006b`** | P2 | Custom-painted Fluent controls in `components.rs` emitted zero `egui::WidgetInfo` accessibility metadata and lacked keyboard focus rings & keyboard activation on switches, checkboxes, subtle/danger/icon buttons, segmented controls, steppers, dropdowns, tabs, rail items, and filter pills. | Added `resp.widget_info(...)` (`WidgetInfo::labeled`, `WidgetInfo::selected`, `WidgetInfo::slider`), shared `paint_focus_ring(...)` (2px WCAG 2.4.7 ring), and `Space`/`Enter`/`Arrow` keyboard activation across **all 14 custom Fluent primitives** in `components.rs`. Added Jetpack Compose `Modifier.semantics { contentDescription = ... }` across `aether-home` and `aetherlink-android`. | `cargo clippy --all-targets -- -D warnings` **0 warnings**; code inspection of `components.rs` (`widget_info` + `paint_focus_ring` on all interactive controls); Gradle tests **PASS** |
| **`DEF-UI-007`** | P1 | Both Device Manager Batch `"Stop"` and Tools → Multi-Instance `"Stop all"` sent `POST /api/v1/instances/batch/stop` with `None` body; daemon requires `Json(BatchReq { ids })`. | Added `build_batch_stop_payload(ids)` returning `{"ids": [...]}` and wired both callsites in `main.rs`; Multi-Instance `"Stop all"` disables cleanly when 0 VMs are running. | Unit test `def_ui_007_batch_stop_payload_contains_ids` **PASS**; visual capture `v10_desktop_tools_sync.png` |
| **`DEF-UI-008`** | P1 | Both drag-and-drop APK install and Images/APKs `"Install"` button sent `{"apk_path": ...}`, whereas daemon `InstallApkReq` requires `{"path": ...}` (always HTTP 422). | Added `build_install_apk_payload(path)` returning `{"path": path}` and replaced both `"apk_path"` callsites in `main.rs`. | Unit test `def_ui_008_install_apk_uses_path_key_not_apk_path` **PASS** |
| **`DEF-UI-010`** | P1 | Remote Tab `"Generate pairing code"` omitted `allowed_instances`, causing daemon RBAC to deny every non-Admin paired phone with `403 Forbidden`. | Added `pair_allowed_instances` state, `build_pair_payload(...)`, and a Fluent `"Devices accessible to paired phone"` checklist (`Allow` checkboxes per instance) in `render_remote(...)`; disables pairing button if no device/desktop scope is selected. | Unit test `def_ui_010_pair_payload_includes_allowed_instances` **PASS**; visual capture `v10_desktop_remote_scopes.png` |

---

## 2. Additional Agent 4 UI, Accessibility & Delta-Audit Defects Resolved

| Defect ID | Summary | Concrete Fix | Verification Evidence |
|---|---|---|---|
| **`DEF-UI-002`** | Global preferences reset on restart | Persisted `accent`, `density`, `font_scale`, `reduced_motion`, and `batch_interval_secs` in `PersistedUiState` (`ui_state.json`) and restored on launch. | `main.rs` load/save cycle verified |
| **`DEF-UI-005`** | Split app directories (`%LOCALAPPDATA%\AetherDroid` vs `...\aetherdroid\AetherDroid\data`) | Unified `ui_state_path()` to live inside `client::default_data_dir()` with one-time legacy read fallback. | Unit test `def_ui_005_ui_state_path_lives_inside_unified_data_dir` **PASS** |
| **`DEF-UI-009`** | Incomplete Tools tabs (Macros lacked Run/Edit/Delete; Storage lacked Snapshot List/Restore) | Integrated Agent 2's Multi-Instance Synchronizer (`Master`/`Sync`/`Pause`/`Release all`), Visual Macro Editor (`Run`, `Save`, `0.5×/1.0×/2.0×` speed, repeat stepper, step delete), and Storage Snapshot `List` + fail-closed `Restore`. | Verified in `v10_desktop_tools_sync.png` and `v10_desktop_tools_macros.png` |
| **`DEF-PERF-001` (UI Copy)** | Misleading `"Reclaim idle guest pages"` subtitle on Win32 working-set trim | Updated `modals.rs` label/subtitle to honest `"Host working-set trim — Trims Windows OS working set (EmptyWorkingSet); does not shrink guest private commit"`. | Verified in `modals.rs` + `v10_desktop_settings_restart.png` |
| **`DEF-ABI-001`** | Missing 64-bit-only ABI disclosure prior to APK install | Added clear `"64-bit x86_64 + ARM64 Digitalis only — Legacy 32-bit-only ARM32/x86-32 APKs are unsupported"` notice in `Images -> Local APK Packages`. | Verified in `v10_desktop_images_dark.png` |
| **Delta Audit: Fixture Honesty** | Fixture included unverified `"SDK-Play-15"` Google Play claim and looked identical to live captures | Removed fake installed Google Play fixture entry (`AetherOS-Work` + un-installed `External SDK Catalog Entry` marked `No Google Play`) and added an explicit `"Offline QA fixture"` titlebar tag whenever `--qa-fixture` is active. | Verified in `v10_desktop_devices_dark_1280x720.png` & `v10_desktop_images_dark.png` |
| **Delta Audit: AetherLink 150% Font Scale** | `● RUNNING` pill crowded ~90% of Quick Resume thumbnail at 150% font scale | Replaced text pill with a crisp 18dp circular green status dot badge (`semantics { contentDescription = "Running" }`) whenever `fontScale >= 1.25f`, leaving >95% of the thumbnail clear. | Verified in refreshed `v10_aetherlink_home_font150.png` |
| **Delta Audit: Aether Home Fallback Icons** | Fixture icons rendered generic identical Android robot placeholders | Added category-matched adaptive squircle vector icons (`ShoppingBag`, `Language`, `SportsEsports`, `PrecisionManufacturing`, `Shield`, `Description`) when `app.icon == null` while always prioritizing genuine `PackageManager` bitmaps on real Android. | Verified in refreshed `v10_aether_home_horizon_landscape.png` |

---

## 3. Agent 2 Phase 3 Feature Integration Matrix

| Surface | Agent 2 Feature Integrated | Preservation & Verification |
|---|---|---|
| **Desktop (`crates/aetherdroid-gui`)** | Multi-Instance Synchronizer (`Master`, `Sync` followers, `Pause`, `Release all` `/sync/release-all`), Visual Macro Runner/Speed/Loops/Delete, Keymap Gamepad Deadzone slider (`0.05..0.35`), Snapshot List/Restore | Preserved cleanly inside Direction C Fluent components; `cargo clippy -D warnings` (0 warnings), **14/14 Rust unit tests PASS**; final `AetherDroid.exe` SHA-256 `888EA97F4657E50085421236AB216F8B9E9C3913CCEBABC52D743EEBA076F73A` |
| **Android Guest (`aether-home`)** | Imported Agent 2's modular `IconPackParser`, `LauncherModels`, `AppShortcutProvider`, `WorkspaceRepository`, `WidgetHostController`, and `LauncherCoreTest` | Both `LauncherCoreTest` and `AetherHomeVisualTest` **PASS** (`:app:testDebugUnitTest :app:assembleDebug`) |
| **Mobile (`aetherlink-android`)** | Imported Agent 2's `AetherLinkApi` (`sendMultiTouch`, `releaseInputs`, `sendGamepad`, `reportStreamQuality`), `H264StreamPlayer` (low-latency MediaCodec + `CodecRecoveryPolicy`), dedicated non-cancellable single-threaded FIFO `inputQueue`, and `CodecRecoveryPolicyTest` | `CodecRecoveryPolicyTest`, `StreamMathTest`, and `AetherLinkVisualTest` all **PASS** while retaining View-Only safety guards, cutout padding, and clamped layout editor |

---

## 4. Independent Cross-Family Risk-Gate Findings Resolved (`codex gpt-6.3-astra` — **PASS**)

| Finding | Severity | Root Cause Identified by Codex | Resolution Implemented & Verified |
|---|:---:|---|---|
| **P0-01** | P0 | Emulator-window `ApiPost` (`/restart`, `/start`), single restart, and batch restart bypassed full `evaluate_start_gate` (checksums, `allow_hw_vulkan`, concurrency). | Routed all start, restart, batch-restart, and emulator-window `/start`, `/restart`, `/snapshot` posts through `gate_and_reserve_vm_starts(...)` / `try_create_snapshot(...)`. |
| **P0-02** | P0 | Device context menu `"Snapshot"` directly called `spawn_post("/snapshot")`, bypassing `evaluate_snapshot_gate()`. | Replaced direct post in `render_device_context_menu` with `self.try_create_snapshot(id.clone())`. |
| **P1-01** | P1 | Rapid UI Start clicks before the 2s daemon poll refreshed could double-allocate a remaining host-GPU VM slot. | Added `pending_starts: BTreeMap<String, (GraphicsBackend, Instant)>` (15s TTL, pruned when online) inside `gate_and_reserve_vm_starts(...)`; verified by `codex_p0_p1_atomic_pending_start_and_restart_safety_gates`. |
| **P1-02** | P1 | `ImmersiveAndroidStreamScreen` virtual gamepad controls and session-menu Back/Home/Clipboard buttons still dispatched via `scope.launch` and did not enforce `ViewOnly` on Back/Home/Clipboard. | Added `enqueueInput(...)` gating on `inputMode != InputMode.ViewOnly && !editLayout` over the FIFO `inputQueue`, flushed `releaseInputs` on entering `ViewOnly`, disabled Back/Home/Clipboard icons in `ViewOnly`, and routed all virtual gamepad controls through `enqueueInput`. |
| **P1-03** | P1 | Search-clear button and dropdown items lacked `WidgetInfo`/`paint_focus_ring`/keyboard activation; `fluent_slider_u32` used 5% float steps that rounded back to the same integer on small ranges (`2..=12`). | Added `WidgetInfo`, `paint_focus_ring`, and `keyboard_activated` to search-clear & dropdown menu options, and added `fluent_slider_f32_with_step` with guaranteed `>= 1` integer keyboard step in `fluent_slider_u32`. |

---

## 5. Zero-VM Live-Daemon E2E Verification & Live Coordinator Alignment
- **Agent 1 Live Coordinator (`schema_version: 1`) Alignment (`lab_safety.rs`):** Verified against live `%LOCALAPPDATA%\AetherDroid\lab-coordinator\state.json` and `approved_runtimes.json` — parses nested `emergency_stop: { active, reason }`, `driver_health_hold: { active, reason }`, `hw_vulkan_qa_suspended`, `hw_approval_window`, and `quarantined_stale_binaries` (unit-tested in `parses_agent1_live_schema_v1_state_and_quarantined_binaries`).
- **Live Zero-VM Daemon Smoke Test (`127.0.0.1:49891`, disposable temp dir, 0 VMs):**
  - Caught & fixed a real `GraphicsBackend` wire-serialization bug (`"swiftshader"` → `"swift_shader"`, `"opengles"` → `"open_gl_es"`, and `serde_json::to_value` in `DeviceSettingsState::from_instance`), guarded by new `modals.rs` regression assertions.
  - Verified live HTTP responses: `/api/v1/images` (`13` items), `/api/v1/instances` creation (`swift_shader`), `DEF-UI-003` `/api/v1/audit` wrapped `entries`, `DEF-UI-007` `/batch/stop` HTTP 200, `DEF-UI-008` `/install-apk` `{"path": ...}` non-422 deserialization, `DEF-UI-010` `/link/pair` + `/link/complete` scoped controller token HTTP 200 (`visible count=1`), and `/api/v1/macros` CRUD.
  - Captured real live-daemon screenshot `screenshots/v10_desktop_live_daemon_devices.png` showing created instances and Agent 1's live `driver_health_hold` safety banner with zero `--qa-fixture` flags.

## 6. Remaining External / Coordinated Verification Items
1. **Live Integrated Daemon E2E Run:** Requires coordinated testing against Agent 1 + Agent 2's merged daemon binary under the Aether Lab Coordinator (validated software QA path first; hardware Vulkan remains suspended pending user-approved test window).
2. **Physical Galaxy S22 Ultra (`R5CT43RHBYV`) Capture:** Deferred until coordinated with Agent 2 so active testing on the physical phone is not overwritten.
3. **Human Visual Acceptance:** Mandatory user sign-off pending review of all refreshed screenshots, comparison boards, and walkthrough video.
