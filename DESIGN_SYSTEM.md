# AetherDroid & AetherLink Design System (v0.5.0)

> **Brand Identity:** `AetherDroid` — *"Android, without limits."*  
> **Primary Design References:** MuMuPlayer (Device Manager, Create Device, 9-Category Device Settings, Emulator Window & Two-Column More Tools Flyout), LDPlayer (LDMultiplayer table & Arrange Windows dialog), OSLink (AetherLink Home, Multi-Instance 2-Column Grid, Immersive Landscape Gaming, Remote Desktop).  
> **Non-Negotiable Architecture:** 100% Pure-Rust Native Windows Desktop (`eframe`/`egui 0.31` multi-window, zero WebView2/Electron/HTML) + Native Kotlin/Jetpack Compose Android (`AetherLink` & `Aether Home`).

---

## 1. Design Philosophy

- **Simplicity before decoration.** The Android emulator display is the hero; the management shell stays compact and calm.
- **No generic AI dashboards.** Zero speedometer gauges, zero decorative graphs, zero fake resource usage, zero neon glows, zero glassmorphism clutter, zero emoji navigation icons.
- **Honest states.** Stopped instances simply say `Stopped`. Live telemetry belongs inside the optional Tools → Performance Monitor or Emulator FPS readout, never blocking the default Device Manager.

---

## 2. Exact Semantic Color Tokens

| Token | Dark (Default) | Light | High-Contrast | Usage |
|---|---|---|---|---|
| `bg` | `#17191E` | `#F4F6F8` | `#000000` | Window canvas & rail background |
| `surface` | `#22252B` | `#FFFFFF` | `#111318` | Device rows, modal surfaces, inputs, dropdowns |
| `surface_hover` | `#2A2E36` | `#EEF1F5` | `#1E222B` | Hover & selected secondary control fill |
| `border` | `#343840` | `#D5DCE4` | `#94A3B8` | Crisp 1px borders and dividers |
| `accent` | `#36A9F4` | `#0284C7` | `#60C5FF` | Primary CTAs (`+ New device`, `Create device`, `Save settings`, active nav) |
| `accent_fg` | `#0B1117` (Dark) / `#FFFFFF` (Light) | `#FFFFFF` | `#000000` | Guaranteed WCAG AA/AAA text on accent (`7.4:1` on `#36A9F4`) |
| `text` | `#F1F3F5` | `#111827` | `#FFFFFF` | Primary labels and headings (`14.9:1` on `#22252B`) |
| `text_muted` | `#9AA3B0` | `#4B5563` | `#D1D5DB` | Secondary specs (`4 cores · 4 GB · Android 14`, `Stopped`) (`6.2:1`) |
| `online` | `#34D399` | `#059669` | `#4ADE80` | `Running` text, green online dots, active open button |
| `warn` | `#FBBF24` | `#D97706` | `#FDE047` | Restart notices, reconnecting states |
| `danger` | `#DC2626` | `#DC2626` | `#F87171` | Destructive actions (`Delete`), error states |

Custom Accent Presets (`Aether Blue #36A9F4`, `Indigo #6366F1`, `Emerald #10B981`, `Amber #F59E0B`, `Rose #F43F5E`), **System Theme** detection (Windows `AppsUseLightTheme` registry), **Compact / Comfortable** density, **Font Scaling** (`0.9x` – `1.3x`), and **Reduced Motion** are supported live.

---

## 3. Typography, Spacing & Shape Lock

- **Typeface:** Native Windows `Segoe UI` (desktop) and Android system sans (`Roboto` / `One UI Sans`); `Consolas` / `FontFamily.Monospace` strictly for technical logs, ADB ports, and diagnostics.
- **Grid:** Strict `4px` / `8px` spacing grid (`8px` row gap, `12px` card padding, `16px` modal margins).
- **Corner Radius Scale (Locked):** `6px` small inputs/menus · `8px` buttons & device rows · `10px` modals & preview thumbnails (never oversized pill spam).
- **Iconography:** Unified thin-stroke vector icon set (`1.5px` geometric vector icons on Desktop; Material Rounded Vector Icons on Android). Zero emojis.

---

## 4. Product Structure (3 Experiences + Aether Home + AetherLink)

1. **AetherDroid Device Manager (Default Window):** Left 68px rail (`Devices`, `Remote`, `Tools`), compact toolbar (`+ New device`, `Clone`, `Arrange`, Search, List/Grid toggle), MuMu/LD-style compact device rows (`Checkbox | Thumbnail | Name + Specs + Status | Open/Play + ... Menu`), footer (`N devices · M running` | `Manage groups`).
2. **Independent Android Emulator Window:** Separate native Win32 OS window per running instance with `32px` header (`Gaming-Main`, `60 FPS`), dominant real-time Android display, thin `40px` collapsible/repositionable right toolbar + two-column `More tools` flyout + bottom Android nav bar (`< ● □`).
3. **Structured Dialogs & Advanced Tools:** Create Device modal, 9-Category Device Settings (`Performance`, `Display`, `Sound`, `Network`, `Model`, `Disk`, `Developer`, `Shortcuts`, `Other`), Global Settings, Multi-Instance Manager + Arrange Windows modal (Grid/Cascade), and `Tools` workspace (Performance Monitor, Keymapping, Macros, Storage/Snapshots, Images, Logs/Diagnostics, Plugins).
4. **Aether Home (Android 14 Guest Launcher):** Standalone native Kotlin + Jetpack Compose launcher with original midnight-blue silk-wave wallpaper, top-left clock, clean centered icons (`Apps`, `Games`, `Files`, `Tools`), translucent dock (`Settings`, `Browser`, `Gallery`, `Files`, `App Drawer`), full searchable App Drawer, and stock AOSP Launcher3 fallback.
5. **AetherLink Android (OSLink-Inspired Remote Suite):** 4 tabs (`Home`, `Devices`, `Sessions`, `Settings`), compact Host + Quick Resume + Your Devices Home screen, 2-column live thumbnail Multi-Instance Grid + Batch Management, automatic **Immersive Landscape Remote Gaming** powered by hardware **H.264 `MediaCodec`** video streaming + customizable translucent gamepad + input mode switcher, and **Immersive Landscape Remote Desktop** powered by hardware **AMF/NVENC/QSV H.264** encoding.
