# Native Rust Desktop UI Framework Evaluation (AetherDroid v0.5.0)

**Test Platform:** AMD Ryzen 7 9700X · AMD Radeon RX 9070 XT 16 GB · 32 GB DDR5 · Windows 11 · `rustc 1.94.0`

## 1. Empirical Benchmark Results

A representative AetherDroid Device Manager prototype was compiled and measured in `--release` mode alongside the full `eframe`/`egui` desktop application:

| Framework | Version Tested | Dependency Graph | Binary Size | Cold Startup | Idle Working Set | Multi-OS Window | License | Notes |
|---|---|---:|---:|---:|---:|---|---|---|
| **`eframe` / `egui`** (**Selected**) | `0.31` | ~220 crates | **7.02 MB** (full app) | **160 ms** | **89.44 MB** | Native (`show_viewport_immediate`) | MIT / Apache-2.0 | Direct GPU texture upload for 60 FPS video, native `Segoe UI` font rendering, `AccessKit`, zero WebView2/Chromium |
| **Slint** (measured prototype) | `1.9.2` (`1.19.1` failed on `rustc 1.94.0`) | 515 crates | 4.22 MB (1-row stub) | 306 ms | 135.77 MB | Limited | GPLv3 / Royalty-Free attribution / Paid | Almost 2× slower cold start and +46 MB heavier idle RAM even for a 1-row stub; commercial license friction |
| **Iced** | `0.13` (evaluated) | ~340 crates | ~12–16 MB | ~280–350 ms | ~110–150 MB | `iced::daemon` | MIT | Elm message boilerplate increases friction for custom interactive keymap overlays & real-time video texture updates |
| **GPUI** | git-only (Zed monorepo) | Unstable / monorepo | 25+ MB | N/A | N/A | macOS-first | Apache-2.0 | No stable Windows crates.io release; Windows DX11/Blade backend not production-ready for standalone apps |

## 2. Architecture Decision

**Selected:** Retain **`eframe` / `egui 0.31`** and rebuild the desktop experience cleanly around the MuMuPlayer + LDPlayer 3-experience architecture:
1. **Compact Device Manager** (default main window — zero telemetry dashboards, zero speedometer gauges).
2. **Independent Native OS Emulator Windows** (one native Win32 OS window per running Android instance via `egui::ViewportId` + `show_viewport_immediate`, supporting real Win32 `Arrange Windows` Grid/Cascade tiling).
3. **Clean Modal Dialogs & Collapsible Advanced Tools** (Create Device, 9-Category Device Settings, Global Settings, Arrange Windows, Multi-Instance Manager, Keymapping, Macros, Diagnostics).
