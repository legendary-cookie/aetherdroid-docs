# Competitor Visual & Ergonomic Benchmark — MuMuPlayer, LDPlayer & OSLink vs. AetherDroid v1.0

**Owner:** Agent 3 (Product Design & Native UI/UX Engineering)
**Date:** 2026-12-28
**Policy:** Structural, ergonomic, and visual polish comparison only — **zero proprietary logos, artwork, icons, or source code copied**.
**Visual Board:** See side-by-side comparison board at `comparisons/competitor_visual_comparison_board.png` (real unified-RC native Rust & Compose captures alongside audited MuMuPlayer 12, LDPlayer 9 / LDMultiplayer, and OSLink / Moonlight UX criteria).

---

## 1. Desktop Manager & Player Comparison (MuMuPlayer 12 · LDPlayer 9 / LDMultiplayer · AetherDroid v1.0 Direction C)

| Dimension | MuMuPlayer 12 (Reference) | LDPlayer 9 / LDMultiplayer (Reference) | AetherDroid v1.0 (Direction C Native Rust) |
|---|---|---|---|
| **Visual Restraint & Chrome** | Calm dark/light surfaces, flat list rows, circular play CTA, subtle separators, zero heavy card boxes | Dense tabular multi-instance manager with prominent batch controls and inline status tags | **Hybrid Best-of-Both:** 66px calm MuMuPlayer rows + subtle 1px hairlines + native Win11 DWM rounded corners (`win32_dwm.rs`) + zero chip-soup |
| **Multi-Instance & Synchronizer** | Clean grid/list toggle + batch toolbar | Fast multi-instance table, arrange windows, master/follower input synchronizer | Compact List & 16:9 Preview Grid + Group filter pills + contextual batch bar + Arrange Grid/Cascade preview + Master/Follower Synchronizer (`Tools -> Multi-instance`) |
| **Emulator Player Dominance** | Single thin titlebar + slim right rail, display dominates >90% | Right vertical toolbar with optional auto-hide & customizable tools | **>91% Android canvas**, 34px frameless titlebar (zero raw gRPC/SHM jargon), customizable/reorderable/scrollable 40px side toolbar, no duplicated Android nav bar by default |
| **Settings Organization** | Compact left-rail categorized dialog with grouped rows | Multi-tab compact modal with device model presets and clear restart notice | Windows 11 9-category Fluent modal, grouped rows (zero boxes-inside-boxes), sticky InfoBar amber restart banner, 200% DPI safe clamping, honest read-only labels for runtime-managed fields |
| **Image Provenance & Honesty** | Commercial single-vendor Android images | Android 9 / 11 / 12 fixed multi-instance builds | Dedicated `Images` tab explicitly distinguishing independent source-built **AetherOS 16 (No GMS)** from **External SDK Compat**, with explicit 64-bit ABI disclosure (`DEF-ABI-001`) |
| **Runtime Footprint & Safety** | Native Qt/C++ (~180–260 MB manager) | Native Win32/C++ (~120–200 MB manager) | **Pure Rust `eframe/egui` (`7.60 MB` EXE, `92.32 MB` idle WS, `0.00%` idle CPU, `130.5 ms` warm startup)** + fail-closed Aether Lab Coordinator safety client & SHA-256 stale-binary guard |
| **Accessibility** | Partial Win32/Qt accessibility | Basic Win32 controls | Full Dark/Light/System/High-Contrast (AAA) themes, WCAG 1.4.11 ≥3.8:1 control borders, 2px WCAG 2.4.7 focus rings, keyboard activation, and `egui::WidgetInfo` semantics on all 14 custom primitives |

---

## 2. Android Guest Experience Comparison (Stock AOSP · MuMuPlayer/LDPlayer Home · Pixel Tablet / One UI · Aether Home v1.0)

| Dimension | Legacy Emulator Home (Typical) | Pixel Tablet / Samsung One UI | Aether Home v1.0 (Kotlin + Jetpack Compose) |
|---|---|---|---|
| **Desktop Aesthetics** | Ad banners, app-store promotional tiles, dated AOSP icons | Clean sculpted wallpapers, adaptive squircle/circle icons, frosted dock, spacious grid | **Zero ads/kiosk clutter:** 4 original 16:9 wallpapers (`Horizon`, `Glacier`, `Obsidian`, `Dusk`), dynamic light/dark contrast scrims, frosted search pill & floating dock |
| **Icon Craft & Organization** | Mixed legacy square/oval icons + unused Phone/SMS/SIM clutter | Consistent adaptive masking + tidy utility folders | Unified `Squircle`/`Circle`/`Rounded` masking, category-matched modern adaptive fallbacks, `System Tools` folder, genuine `PackageManager` icons preserved, Android 13+ adaptive + monochrome launcher icon |
| **Fallback & Modularity** | Proprietary locked launcher | System Launcher3 | Preserves explicit **"Switch to Stock AOSP"** Launcher3 fallback + integrates Agent 2's `IconPackParser`, `WorkspaceRepository`, `AppShortcutProvider`, and `WidgetHostController` |

---

## 3. Remote Gaming & Companion Comparison (OSLink · Moonlight · AetherLink v1.0)

| Dimension | OSLink (Reference) | Moonlight (Reference) | AetherLink v1.0 (Native Kotlin + Jetpack Compose) |
|---|---|---|---|
| **Home & Multi-Instance UX** | Compact multi-instance live grid (`1x/2x/3x`), quick resume, batch start/stop | Clean host cards, instant low-latency launch, zero clutter | Borderless flat host strip + Quick Resume card + `1x/2x/3x` Devices grid + Batch controls + zero internal `H.264 HW` jargon |
| **Remote Gaming Controls** | Translucent overlay, per-game profiles, auto-hiding toolbar | Zero-clutter full-bleed video, external controller passthrough, low-latency decode | Auto-hiding top session pill with edge pull handle, `displayCutoutPadding()` + `navigationBarsPadding()`, `L1/L2/R1/R2/sticks/ABXY` overlay, viewport-clamped Controller Layout Editor (`Size`, `Opacity`, `ARPG`/`FPS`/`Reset`), `KB + Mouse` mode, View-Only guard on BOTH touch and external controllers |
| **Streaming & Input Pipeline** | Proprietary low-latency mobile stream | Hardware MediaCodec + low-latency queue | Integrated Agent 2 `H264StreamPlayer` (low-latency MediaCodec + tiered `CodecRecoveryPolicy`), dedicated non-cancellable single-threaded FIFO `inputQueue` with `releaseInputs` on dispose, and AIMD quality reporting |
| **Font Scaling & Accessibility** | Fixed dense badges | Simple clean text | Verified at **150% system font scale** (`v10_aetherlink_home_font150.png`) with adaptive compact circular status dot (zero thumbnail crowding) + Compose `semantics` labels |

---

## 4. Visual Evidence Index (All Accessible via GitHub)
- **Before vs. After Evolution Boards (`design/comparisons/`):**
  - `before_after_desktop_devices_dark.png`, `before_after_desktop_devices_light.png`, `before_after_desktop_settings.png`, `before_after_desktop_emulator.png`
  - `before_after_aether_home.png`, `before_after_aetherlink_home.png`, `before_after_aetherlink_devices.png`
- **28+ Real Captures (`design/screenshots/`):** 22 Desktop OpenGL GPU captures (19 core + Remote Scopes, Synchronizer, Visual Macro Editor) + 4 `Aether Home` Skia Compose captures + 5 `AetherLink` Skia Compose captures.
- **Recorded Walkthrough (`design/demos/`):** `aetherdroid_v10_desktop_walkthrough.mp4` (`1280×720` H.264).
