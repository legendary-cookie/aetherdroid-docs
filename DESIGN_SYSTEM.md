# AetherDroid & AetherLink Design System (v0.4.0)

> **Unified Brand Identity:** `AetherDroid` — *"Play. Automate. Connect."*  
> **Architecture:** 100% Native Pure-Rust GPU-Accelerated Desktop (`eframe`/`egui` + custom vector renderer) & Native Kotlin + Jetpack Compose Android (`AetherLink`). Zero Electron, zero Chromium, zero WebView2, zero HTML/CSS wrappers.

---

## 1. Framework Evaluation (Desktop Native Rust UI)

Before committing to the final desktop UI architecture, four pure-Rust native GUI frameworks were evaluated against commercial visual quality, runtime memory, startup latency, GPU compositing, and maintainability:

| Criterion | `eframe` / `egui` (Selected) | `Slint` | `Iced` | `GPUI` |
|---|---|---|---|---|
| **Binary Footprint** | **7.02 MB** single static `.exe` | ~12–16 MB | ~14–18 MB | ~25+ MB |
| **Cold Startup** | **186 ms** (measured) | ~300 ms | ~350 ms | ~450 ms |
| **Idle RAM (Working Set)** | **107.66 MB** (target `< 150 MB`) | ~95–130 MB | ~120–160 MB | ~180+ MB |
| **Custom GPU Vector Painting** | Direct `egui::Painter` (radial gauges, area charts, vector icons, keymap overlays) | Declarative `.slint` DSL | Canvas widget | Custom Metal/DX12 |
| **Windows Native Stability** | Mature (`wgpu`/OpenGL + DPI scaling + native `Segoe UI` fonts) | Mature (commercial license nuances) | Rapidly changing API | macOS-first, Windows experimental |
| **WebView2 / Chromium** | **None (0%)** | None | None | None |

**Decision:** Retain `eframe`/`egui` and replace every default developer-tool widget with a custom commercial-grade component library (`theme.rs`, `icons.rs`, `widgets.rs`, `modals.rs`) using native Windows `Segoe UI` + `Consolas` fonts, 18 GPU-painted geometric vector icons, and ExHyperV/IQON/Epic-inspired layout grammar.

---

## 2. Design Directions Explored

Three distinct directions were evaluated and synthesized into the selected **Hybrid Direction**:

1. **Direction A — Modern Gaming Launcher (Epic Games / Steam / MuMuPlayer 12):** Horizontal poster game cards, clean sidebar navigation, high-contrast action CTAs, uncluttered viewport-first play mode.
2. **Direction B — Minimalist Native Workstation (ExHyperV / Windows 11 Native):** Master-detail virtualization list on the left, live `16:10` preview thumbnail, structured horizontal resource cards, clean native settings modals.
3. **Direction C — Telemetry Control Centre (IQON / Linear):** Radial tick-arc CPU/Memory gauges, translucent area-fill GPU utilization sparklines, crisp segmented storage bars, monospace numbers only for live telemetry.

**Selected Synthesis:** Combine **Direction B**'s ExHyperV master-detail workspace and settings modals with **Direction C**'s IQON radial gauges/area charts and **Direction A**'s Epic Games horizontal poster cards and NoxPlayer visual drag-and-drop keymapping overlay. On Android (`AetherLink`), follow **Stardesk / OSLink** with a `16:10` hero preview card, horizontal `ALL DEVICES` carousel, frosted floating stream toolbar, and translucent pro gaming controls.

---

## 3. Brand Identity & Semantic Color Tokens

### Logo & Wordmark
- **Mark:** Geometric Indigo (`#818CF8`) stylized `"A"` monogram with a glowing Sky Cyan (`#38BDF8`) horizontal crossbar on Dark Slate (`#161B25`).
- **Desktop Icon:** Embedded 256×256 RGBA icon (`desktop/src-tauri/icons/icon.png`) loaded natively into the Win32 window title bar and taskbar.
- **Wordmark:** `AetherDroid` (Desktop) · `AetherLink` (Android Companion) · Tagline: *"Play. Automate. Connect."*

### Color Tokens (`crates/aetherdroid-gui/src/theme.rs` & `MainActivity.kt`)

| Token | Dark (Default) | Light | High-Contrast | Role |
|---|---|---|---|---|
| `base` | `#0B0D12` | `#F3F5F9` | `#000000` | Application canvas background |
| `sidebar` | `#0F131A` | `#EAEEF5` | `#080808` | Left navigation rail & device master list |
| `surface` | `#161B25` | `#FFFFFF` | `#121212` | Primary cards, gauges, hero preview frame |
| `surface_elev` | `#1E2433` | `#F8FAFC` | `#1C1C1C` | Elevated pills, secondary buttons, inputs |
| `border` | `#242B3D` | `#D8E0EC` | `#64748B` | 1px subtle structural strokes |
| `primary` | `#818CF8` | `#4F46E5` | `#A5B4FC` | Primary CTA, active nav indicator, Indigo focus |
| `accent` | `#38BDF8` | `#0284C7` | `#7DD3FC` | Secondary telemetry highlights, keyboard focus rings |
| `online` | `#34D399` | `#059669` | `#4ADE80` | Running / Live connection indicators |
| `danger` | `#DC3E3E` | `#DC2626` | `#F87171` | Stop / Shutdown / Destructive confirmation |
| `text` | `#F1F5F9` | `#0F172A` | `#FFFFFF` | Primary copy & headings |
| `muted` | `#94A3B8` | `#475569` | `#CBD5E1` | Secondary labels & metadata |

Custom accent color presets (Indigo, Sky, Emerald, Amber, Rose) and density modes (`Compact`, `Comfortable`, `Advanced`) are configurable live in Global Settings.

---

## 4. Typography & Iconography

- **UI Typeface:** Native Windows `Segoe UI` (loaded from `C:\Windows\Fonts\segoeui.ttf` on desktop) and Android system sans-serif (`Roboto` / `One UI Sans` on Samsung).
- **Monospace Typeface:** `Consolas` (`C:\Windows\Fonts\consola.ttf`) / `FontFamily.Monospace` strictly restricted to live telemetry readouts (`ms`, `GB`, `%`), ADB ports, and audit logs.
- **Scale:** Page Title `22px` Bold · Section Heading `16px` SemiBold · Body `13.5px` Regular · Metadata `11.5–12px` Medium.
- **Iconography:**
  - **Desktop (`icons.rs`):** 18 custom GPU-painted geometric vector icons (`Devices`, `Library`, `Viewport`, `MultiWall`, `Macros`, `Remote`, `Settings`, `Play`, `Stop`, `Plus`, `Trash`, `Cpu`, `Memory`, `Gpu`, `Storage`, `Sliders`, `Search`, `Sync`). Zero emojis, zero broken Unicode glyphs.
  - **Android (`MainActivity.kt`):** 100% Material Rounded Vector Icons (`androidx.compose.material:material-icons-extended`). Zero emojis in navigation or buttons.

---

## 5. Core Component Specifications

1. **Primary & Secondary Buttons (`widgets.rs`):** `36px` height, `9px` corner radius, crisp vector icon + label, hover/pressed state, and `2px` outer Sky Cyan (`#38BDF8`) keyboard focus ring (`resp.has_focus()`).
2. **IQON Radial Tick-Arc Gauge (`radial_gauge_card`):** 29-tick GPU-painted arc gauge with hardware subtitle, large tabular readout, and zero artificial floor values (idle/stopped instances honestly display `Standby` / `0%`).
3. **ExHyperV Area Chart & Storage Bar (`mini_area_chart`, `storage_bar`):** Translucent area fill with `1.8px` stroke for live CPU/GPU history and segmented capacity indicator for CoW overlay storage.
4. **Destructive Confirmation Modal:** Permanent device deletion requires explicit confirmation inside a centered modal (`Cancel` vs `Delete permanently`).
5. **AetherLink Stream Pill & Gamepad Overlay:** Frosted `24dp`-radius top pill with explicit `Connecting / Live / Reconnecting` dot, `40dp` toolbar buttons (`Gamepad`, `Back`, `Home`, `Recents`, `Hide Toolbar`, `Exit`), interactive `L` analog stick, and `48dp` `A/B/X/Y` diamond cluster with exact `ContentScale.Fit` letterbox touch mapping.
