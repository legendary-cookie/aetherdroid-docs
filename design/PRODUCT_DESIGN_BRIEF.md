# AetherDroid Ecosystem — Product Design Brief

> **Owner:** Agent 3 (Product Design & Native UI/UX Engineering)  
> **Scope:** AetherDroid Desktop (Windows 11 Native Rust), AetherOS & Aether Home (Android 16 Tablet Guest), AetherLink (Android Kotlin/Compose Companion), and Aether Agent (Opt-In Automation Surface)  
> **Date:** 2026-12-28  
> **Design Approval Policy:** Compilation, unit tests, and automated/AI reviews do **not** constitute visual acceptance. Final visual sign-off belongs exclusively to the user.

---

## 1. Recorded Baseline Commits & Workspace Isolation

All design exploration, native prototypes, and production UI changes are executed inside an isolated clone workspace (`aetherdroid-design-lab/`) on dedicated branch `feat/professional-product-design`, with isolated Cargo target directory, Gradle home, temporary files, and daemon ports. Agent 1's active engine branch, Agent 2's integration PR branches, shared runtime processes, and active Android instances remain completely untouched.

| Repository | Default Branch / Recorded Baseline SHA | Active Parallel Branches / PRs Reviewed | Design Lab Branch |
|---|---|---|---|
| `legendary-cookie/aetherdroid` | `main` @ `449dc486c5880a628a0d2871c05cbeb9c9482b2a` | `feat/independent-engine` @ `2eee84fc03`; PR #1 (Draft) `feat/v090-parallel-integration` @ `0a78809102` | `feat/professional-product-design` |
| `legendary-cookie/aether-runtime` | `main` @ `3607a57367b793f38b57efdb799db23efe70618a` | — | Read-only baseline |
| `legendary-cookie/aether-os` | `main` @ `2d21beccb8809abd008c434da402e430b4302727` | — | `feat/professional-product-design` |
| `legendary-cookie/aether-os-manifest` | `main` @ `f4a942a4c5a157e9edb2a82753e04e7c929ef9a0` | — | Read-only baseline |
| `legendary-cookie/aetherlink-android` | `main` @ `ddcbad3b099dd9a502a54caedeca300af5fc426d` | PR #1 (Draft) `feat/v090-parallel-integration` @ `1535e0ffc9` | `feat/professional-product-design` |
| `legendary-cookie/aetherdroid-docs` | `main` @ `e36351c6735f5c6bcc5466e4cbfea47ca2fa8e52` | — | `feat/professional-product-design` |

---

## 2. Diagnosis of Previously Rejected Interfaces (Evidence-Based Pixel Audit)

Direct pixel inspection of the v0.6.0–v0.8.0 desktop, Android guest, and Galaxy S22 Ultra screenshots revealed **eight concrete root causes** behind why earlier interfaces felt boxy, sloppy, developer-made, and inferior to MuMuPlayer 12/NX and LDPlayer 9/14:

| # | Observed Surface | Pixel-Verified Defect | Design Remediation |
|---|---|---|---|
| **D1** | Desktop Device Manager (`v8_desktop_devices_dark.png`, `v8_desktop_devices_light.png`) | **Boxy chip-soup & oversized rows (~112px tall):** Every row stacked 4 separate pill boxes (`Android 14`, `Lite`, `2 Cores`, `2 GB`) next to a heavy dark `#0` + `Powered Off` rectangle, fitting only 4 rows per viewport. | Compact `66px` rows (or `76px` comfortable) with clean inline typographic specs (`AetherOS 16 · 4 Cores · 4 GB · 1280×720`), one quiet edition badge, refined 16:9 preview thumbnail without dark debug strips, subtle full-bleed hover tint, and whisper 1px hairlines. |
| **D2** | Desktop Modals (`v8_desktop_create.png`, `v8_desktop_settings.png`) | **Visible vertical clipping & box-in-box nesting:** `Operating mode` in Create Device and `Background FPS cap` in Device Settings were literally sliced in half by the modal footer; controls sat inside bordered cards inside bordered modals. | Responsive viewport-clamped modal heights (`avail_h - 48px`) with smooth `ScrollArea` and subtle top/bottom edge fade; borderless grouped surface rows inside clean elevation; explicit `"Restart required"` dirty indicator. |
| **D3** | Desktop Window Chrome & Iconography (`v8_desktop_devices_dark.png`) | **Jagged hand-drawn vector strokes & frameless square edges:** Low-segment polyline icons (bell, gear, maximize square `□`, close `×`) aliased visibly at 14–16px; window lacked native Windows 11 DWM rounded corners & OS drop shadow. | Real Windows 11 DWM integration (`DWMWA_WINDOW_CORNER_PREFERENCE = DWMWCP_ROUND`, `DWMWA_USE_IMMERSIVE_DARK_MODE`, `DWMWA_BORDER_COLOR`), optical pixel-snapped crisp icons, exact Segoe Fluent caption geometry, and original Aether prism brand mark. |
| **D4** | Emulator Player Window (`v8_desktop_emulator_play.png`) | **Developer jargon, duplicated navigation & uneven letterboxing:** Title bar showed raw `gRPC`; right sidebar repeated `< ● □` while Android gesture nav was already visible; sidebar lacked grouping, customization, and auto-hide; bottom had uneven black margin. | Hide raw transport jargon by default (clean optional `60 FPS` badge; transport in diagnostics/tooltip); Android nav buttons opt-in only (off by default to prevent duplication); grouped, customizable, auto-hiding side toolbar; tight aspect-ratio snapping. |
| **D5** | Desktop Idle Rendering (`main.rs`, `emulator_window.rs`) | **Continuous repaint polling:** Emulator window called `request_repaint_after(16ms)` unconditionally even on static frames, risking unnecessary idle GPU/CPU wakeups. | Event-driven repainting: trigger repaints strictly on new SHM/stream frames, pointer/keyboard interaction, or active animations/toasts. |
| **D6** | Aether Home Guest Launcher (`v8_aether_home_play_obsidian.png`) | **Sparse unbalanced grid & inconsistent icon masking:** Heavy top-right outlined search box, uneven adaptive icon shapes (circles mixed with rounded squares in dock), raw bordered 2×2 System folder, large empty void on right half. | Unified squircle/circle adaptive icon masking across grid and dock, 4 original high-res atmospheric wallpapers (`Horizon`, `Glacier`, `Obsidian`, `Dusk`), refined frosted search pill without harsh outlines, responsive tablet layout with optional Glance/Quick Games widget, polished folders, and multi-page workspace. |
| **D7** | AetherLink Home & Devices (`v6_s22_home_dark.png`, `v6_s22_devices_2col.png`, `v8_s22_*.png`) | **Raw technical jargon & repetitive outlined cards:** Home displayed `H.264 HW · h264_amf` to ordinary users; `LIVE` badge overlapped thumbnail clock; identical dark outlined rectangles left 55% dead space; v0.8.0 S22 captures were completely black. | Hide raw encoder strings on Home (`Low latency · 12 ms` instead; codec diagnostics inside Settings); elevated tonal M3 surfaces without repetitive outlines; clean non-overlapping status pills; seamless 1-instance hero and 2/3-col compact multi-instance monitoring grid; verified non-black captures. |
| **D8** | AetherLink Remote Gaming (`v6_s22_landscape_gaming.png`) | **Controller collision with system nav bar & flat wireframe controls:** `SELECT` / `START` collided with Android `< ● ■` bar; top status pill covered game titles and never auto-hid; lacked right stick, 8-way D-pad, and dedicated layout editor. | Full `WindowInsets` + display cutout safe-area margins; auto-hiding top session pill with edge pull tab; sculpted translucent dual sticks, 8-way D-pad, ergonomic ABXY, L1/L2/R1/R2 triggers; dedicated drag/scale/opacity/preset Controller Layout Editor; separate Windows Remote Desktop control bar. |

---

## 3. Product Design Principles

1. **Content & Android Display First:** The running Android viewport dominates >=94% of the emulator window and 100% of mobile landscape gaming. Chrome recedes into calm neutral surfaces.
2. **Surface Hierarchy Over Heavy Borders:** Separate regions using restrained luminance steps (`#0E1116` chrome → `#12151B` canvas → `#191D25` surface → `#202530` elevated popover) and 1px hairlines (`#232834`), never boxes inside boxes.
3. **Familiar Muscle Memory, Commercial Craft:** Preserve the proven mental models of **MuMuPlayer** (compact single-column manager, circular Start/Open action, right-edge toolbar + 2-column More Tools flyout, 9-category Settings) and **LDPlayer / LDMultiplayer / OSLink** (fast batch selection, window arrangement grid, multi-instance sync, 2/3-col remote monitoring, customizable touch/gamepad overlay) — without ads, bloat, or visual clutter.
4. **Progressive Disclosure:** Beginners see a fast, simple device list and 1-click launch; power users seamlessly unfold multi-instance batch ops, visual keymapping, macro editors, Android image catalog details, and opt-in Aether Agent monitoring.
5. **Honest Product Communication:** Never fake running streams, never imply an uninstalled catalog entry is ready, never imply Google Play is installed on AetherOS 16, and never leak raw transport/encoder internals onto consumer home screens.
6. **Lightweight Native Discipline:** Zero Electron, zero Chromium, zero WebView2. Maintain `<200 ms` desktop cold startup, `<100 MB` desktop idle working set, and near-zero idle CPU/GPU utilization.

---

## 4. Target Product Family Cohesion

| Product | Role | Primary Surface | Visual Anchor |
|---|---|---|---|
| **AetherDroid** | Native Windows Desktop Manager & Emulator Player | Pure Rust (`eframe/egui 0.31` + Win32 DWM) | Folded prism `A` in Aether Blue (`#2E9BFF`) on graphite squircle |
| **AetherOS** | Independent Source-Built Android 16 Guest OS | AOSP 16 + Digitalis ARM64 + ANGLE/Vulkan | Layered horizon diamond emblem in ice-blue & silver |
| **Aether Home** | Modern Android 16 Tablet Launcher | Native Kotlin + Jetpack Compose | Spatial 4-tile grid mark + 4 atmospheric wallpapers |
| **AetherLink** | Mobile Remote Gaming & Desktop Companion | Native Kotlin + Jetpack Compose (M3) | Interlocking twin bridge link mark |
| **Aether Agent** | Opt-In Sandboxed Automation & MCP Runtime | Progressive disclosure workspace inside Tools | Controlled emerald-ringed hexagonal core mark |
