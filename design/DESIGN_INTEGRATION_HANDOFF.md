# AetherDroid Product Design — Integration Handoff & Coordination Contract

> **Author:** Agent 3 (Product Design & UI/UX Engineering)  
> **Branches:** `feat/professional-product-design` across `aetherdroid`, `aetherlink-android`, and `aetherdroid-docs`  
> **Merge Policy:** Isolated reviewable PRs only — **NOT** merged to `main`, **NOT** modifying Agent 1 (`feat/independent-engine`) or Agent 2 (`feat/v090-parallel-integration`) branches, and **NOT** claiming primary project `GOAL_COMPLETE`.

---

## 1. Recorded Baseline Provenance

| Repository | Recorded `main` SHA | Coordinated Agent 2 Draft PR | Agent 3 Design Branch |
|---|---|---|---|
| `legendary-cookie/aetherdroid` | `449dc486c5880a628a0d2871c05cbeb9c9482b2a` | PR #1 (`feat/v090-parallel-integration` @ `0a78809102`) | `feat/professional-product-design` |
| `legendary-cookie/aether-runtime` | `3607a57367b793f38b57efdb799db23efe70618a` | — | Untouched (read-only) |
| `legendary-cookie/aether-os` | `2d21beccb8809abd008c434da402e430b4302727` | — | Untouched (handoff guidelines in `AETHEROS_VISUAL_GUIDELINES.md`) |
| `legendary-cookie/aether-os-manifest` | `f4a942a4c5a157e9edb2a82753e04e7c929ef9a0` | — | Untouched (read-only) |
| `legendary-cookie/aetherlink-android` | `ddcbad3b099dd9a502a54caedeca300af5fc426d` | PR #1 (`feat/v090-parallel-integration` @ `1535e0ffc9`) | `feat/professional-product-design` |
| `legendary-cookie/aetherdroid-docs` | `e36351c6735f5c6bcc5466e4cbfea47ca2fa8e52` | — | `feat/professional-product-design` |

---

## 2. Backend & Feature Integration Contracts (Coordinating with Agent 1 & Agent 2)

Agent 3 strictly preserved the existing pure-Rust daemon client architecture (`crates/aetherdroid-gui/src/client.rs`) and introduced zero competing backend services. Where Agent 2's draft PR #1 adds new endpoints not yet merged into `main`, the UI consumes existing `main` routes cleanly and documents the exact additive hook points below:

| UI Surface | Current `main` Route Used | Agent 2 PR #1 Additive Route / Schema | Merge Integration Action |
|---|---|---|---|
| **Isolated Env Overrides** | `AETHERDROID_DAEMON_PORT`, `AETHERDROID_DATA_DIR`, `AETHERDROID_DAEMON_BIN` (aligned cleanly with PR #1) | Identical in `PR #1 client.rs` | Zero-conflict alignment |
| **Dedicated `Images` Rail Tab** | `GET /api/v1/images`, `POST /api/v1/images/install`, `POST /api/v1/images/uninstall` | `GET /api/v1/catalog` (adds `api_level`, `availability`, `arm32_supported`, `security_patch`, `installed_size_mb`), `POST /api/v1/apks/inspect` | Point `Images` poller to `/api/v1/catalog` when PR #1 merges; UI already parses all catalog fields cleanly with graceful defaults |
| **Visual Keymapping & Gamepad** | `POST /api/v1/keymaps`, `POST /api/v1/instances/{id}/touch`, `/key`, `/release-inputs` | `aetherdroid-gaming` 10-kind `KeymapEngine` (`slots 1..=5`), XInput (`slots 6..=9`), AndroidBox JSON import | Wire Keymapping `Import JSON` button and `Aim` pin directly to PR #1 `/api/v1/keymaps/import` |
| **Multi-Instance Sync & Macros** | `POST /api/v1/instances/sync/touch`, `/sync/key`, `POST /api/v1/macros` | `POST /api/v1/instances/sync/batch`, `MacroRecorder` / `MacroPlayer` | Bind Record/Play macro buttons directly to PR #1 macro runner endpoints |
| **Opt-In Aether Agent Tab** | Honest disabled-by-default posture + local toggle notice | `/agent/v1/*` (mounted ONLY with `--enable-agent`) | Wire toggle status & Emergency Stop button directly to `/agent/v1/emergency-stop` & `/agent/v1/status` |
| **Aether Home (`aether-home/`)** | Self-contained `MainActivity.kt` + 4 new wallpapers (`horizon`, `glacier`, `obsidian`, `dusk`) + unified adaptive icon shapes + portrait/landscape grid | PR #1 modularized `WorkspaceRepository`, `IconPackParser`, `WidgetHostController`, `AppShortcutProvider` | Apply `WallpaperStyle`, `IconShape`, frosted dock, and portrait/landscape grid directly atop PR #1's modular `aether-home` |
| **AetherLink (`aetherlink-android/`)** | Visual polish, v1.0 palette, non-overlapping `LIVE` pill, hidden raw encoder strings on Home, auto-hiding session bar, safe-area insets, full Controller Layout Editor | PR #1 low-latency `MediaCodec`, `CodecRecoveryPolicy`, gamepad/AIMD API | Cherry-pick PR #1 `H264StreamPlayer.kt` & `AetherLinkApi.kt` cleanly alongside Agent 3's `MainActivity.kt` UI |
| **AetherOS Guest Overlay (`aether-os/`)** | Guidelines in `AETHEROS_VISUAL_GUIDELINES.md` §4 | Agent 1 owns `aether_x86_64.mk` | Coordinate default wallpaper (`wallpaper_aether_horizon.jpg`), gesture nav default (`config_navBarInteractionMode=2`), and Material You seed `#2E9BFF` |

---

## 3. Reviewable File Map (Agent 3 Changes Only)

- **`aetherdroid` (`feat/professional-product-design`):**
  - `assets/brand/` — Original folded-prism `AetherDroid` transparent PNG icon suite (`16..1024px`), multi-res `aetherdroid.ico`, and 4 original 16:9 `AetherOS` wallpapers.
  - `crates/aetherdroid-gui/src/win32_dwm.rs` — Zero-dep native Windows 11 DWM rounded corners, drop shadow, dark/light chrome sync, and subtle window border.
  - `crates/aetherdroid-gui/src/theme.rs`, `icons.rs`, `widgets.rs`, `components.rs`, `modals.rs`, `emulator_window.rs`, `client.rs`, `main.rs`, `qa_fixture.rs` — Full Direction C Desktop UI + `--component-showcase` 8-state QA surface.
  - `aether-home/` — Upgraded modern Android 16 tablet launcher with 4 original wallpapers, unified adaptive icon masking, responsive portrait/landscape grids, and frosted dock.
- **`aetherlink-android` (`feat/professional-product-design`):**
  - `app/src/main/java/dev/aetherdroid/link/MainActivity.kt` — OSLink/Moonlight-class tonal UI, clean consumer copy, auto-hiding session toolbar, full cutout/nav-bar safe-area protection, and dedicated Controller Layout Editor.
- **`aetherdroid-docs` (`feat/professional-product-design`):**
  - All 12 design deliverables under `design/`, W3C DTCG tokens (`design/tokens/aether-design-tokens.json`), editable SVG brand family (`design/brand/*.svg`), zero-CDN interactive concept board (`design/concepts/index.html`), and real before/after visual QA screenshots (`design/screenshots/`).

---

## 4. User Visual Approval Gate (Required Before Any Merge)

Per Section 20 Completion Policy, the following remain **pending explicit user visual sign-off**:
- [ ] User approves Direction C Desktop Device Manager (Dark, Light, Compact List, Preview Grid, Dedicated Images, Tools).
- [ ] User approves Emulator Player Window (34px titlebar, customizable auto-hide toolbar, keymapping overlay, zero duplicate nav).
- [ ] User approves Aether Home wallpapers (`Horizon`, `Glacier`, `Obsidian`, `Dusk`) and unified adaptive icon layout.
- [ ] User approves AetherLink Mobile Home, Multi-Instance Grid, and Safe-Area Landscape Gaming + Controller Editor.


---

## Host Stability, Aether Lab Coordinator & Release Policy Alignment (2026-12-28 Critical Directive)

Following the December 28, 2026 workstation freeze incidents, Agent 3's design branch enforces the following mandatory safety and release rules:

1. **Aether Lab Coordinator Fail-Closed Adoption:** `crates/aetherdroid-gui/src/lab_safety.rs` integrates read-only coordinator discovery, SHA-256 stale-binary blocking (`AetherDroid.exe` and `aetherdroidd.exe`), Emergency Stop blocking, GPU concurrency caps, and snapshot gating during active gaming or driver faults. See `AETHER_LAB_COORDINATOR_UI_CONTRACT.md`.
2. **4-Mode Runtime Graphics Policy:** Exposes `Safe software QA`, `Single-instance hardware testing`, `Approved multi-instance hardware testing`, and `Normal consumer gaming` cleanly without sacrificing consumer hardware acceleration or assuming a CLI flag guarantees hardware-Vulkan avoidance.
3. **Shared Incident Report Contribution:** Exact Windows Event Log timestamps, RX 9070 XT driver inventory, and Agent 3 workspace checksums (confirming zero VM/Vulkan/snapshot launches from `aetherdroid-design-lab`) are documented in `HOST_STABILITY_INCIDENT_CONTRIBUTION_AGENT3.md`.
4. **Release Blockers Honored:**
   - **Agent 4's independent `FAIL` verdict** remains a hard production release blocker until reconciled against the exact integrated candidate.
   - **No public binary redistribution** while licensing blockers remain unresolved.
   - **No agent may independently declare the overall project complete**; all Agent 3 PRs remain Draft PRs awaiting user visual approval and coordinated multi-agent integration.
