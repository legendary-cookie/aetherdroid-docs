# AetherDroid Desktop — Design Directions & Screen Specifications

> **Selected Direction:** **Direction C — Refined MuMuPlayer + LDPlayer Hybrid with Windows 11 Native Fluent Craftsmanship**  
> **Editable Concept Comparison Board:** [`concepts/index.html`](./concepts/index.html) (zero-CDN interactive visual comparison of Directions A, B, and C across all 7 core product surfaces).

---

## 1. Three Explored Design Directions

### Direction A — MuMuPlayer-Inspired Compact & Minimal Consumer Emulator
- **Character:** Calmest, lowest-density presentation. Narrow 60px icon rail, single-column 72px rows with large 16:9 live thumbnails, minimal toolbar (`+ New`, Search, Grid/List), circular Play/Open buttons, secondary tools tucked inside `···` and a 2-column `More Tools` flyout.
- **Strengths:** Immediate consumer clarity; zero intimidation for first-time users; matches MuMuPlayer 12/NX mental model.
- **Trade-offs:** Slower for power users managing 4–12 AFK instances (batch selection, group switching, and window arrangement require extra clicks).

### Direction B — LDPlayer / LDMultiplayer-Inspired Power & Multi-Instance Efficiency
- **Character:** High-density tabular instance manager (`52px` rows), persistent checkboxes, always-visible batch control strip (`Start`, `Stop`, `Arrange`, `Sync`), explicit inline CPU/RAM/FPS columns, and docked right-side emulator utility rail with direct Synchronizer and Macro triggers.
- **Strengths:** Fastest multi-instance management; fits 10+ devices on a 1080p screen; minimal clicks for batch operations and keymapping.
- **Trade-offs:** Approaches utility/spreadsheet density when a casual user only runs 1–2 instances; denser visual noise on launch.

### Direction C — Selected Hybrid (MuMuPlayer Calmness + LDPlayer Power + Windows 11 Native Craft)
- **Why Direction C Wins:**
  1. **Zero Clutter at Rest, Full Power on Demand (Progressive Disclosure):** At rest with 1–4 devices, it feels as calm and inviting as MuMuPlayer (`66px` compact rows, no chip-soup, no bordered boxes around every row, clean inline typography, subtle full-bleed hover tint). The instant a user checks >=1 device, a crisp contextual **Batch Action Bar** slides into the toolbar (`Start`, `Restart`, `Stop`, `Arrange`, `Move to group`).
  2. **Windows 11 Native Window Craftsmanship:** Real `DWMWA_WINDOW_CORNER_PREFERENCE = DWMWCP_ROUND` rounded OS corners, native OS shadow, `DWMWA_USE_IMMERSIVE_DARK_MODE`, crisp `Segoe UI Variable` + `Semibold` typography, and `3px` Fluent rail indicators.
  3. **Zero Migration Risk, Preserves Sub-200ms / Sub-100MB Performance:** Achievable directly in pure-Rust `eframe/egui 0.31 + Win32 DWM` without rewriting 8,000+ lines or doubling RAM/startup.

| Criterion (1–10) | Direction A (MuMu Minimal) | Direction B (LD Power) | Direction C (Selected Hybrid) |
|---|---:|---:|---:|
| First-impression visual craft | 9.0 | 7.5 | **9.5** |
| Single-instance consumer simplicity | 9.5 | 7.5 | **9.2** |
| Multi-instance (4–12 VM) efficiency | 7.2 | 9.5 | **9.3** |
| Native Windows 11 cohesion | 8.2 | 7.0 | **9.5** |
| Implementation feasibility & perf | 9.2 | 9.0 | **9.4** |

---

## 2. Desktop Device Manager Specification

### 2.1 Window Shell & Chrome
- **Default Size:** `960 × 620 px` (min `740 × 480 px`), resizable with persisted geometry across launches, DPI-aware (`100%`–`200%`).
- **Title Bar (`40px`, single chrome):** Brand squircle mark (`20×20`), `AetherDroid` semibold title, optional subtle daemon status pill ONLY when offline/reconnecting, draggable spacer, right-side Notification bell, Global Settings gear, and crisp Windows 11 `Minimize`, `Maximize/Restore`, `Close` controls.
- **Left Navigation Rail (`64px`, `chrome` fill + `1px` right hairline):** 4 concise destinations:
  1. `Devices` (default main screen — NEVER a telemetry dashboard)
  2. `Images` (first-class Android Image Manager: AetherOS 16 vs SDK Compatibility)
  3. `Remote` (AetherLink host pairing, Full Desktop authorization, paired devices)
  4. `Tools` (Multi-Instance Sync, Keymapping & Gamepad, Macros & Workflows, Opt-In Aether Agent, Storage/Snapshots, Performance, Logs)

### 2.2 Action Toolbar & Group Filter Strip
- **Single-Row Action Bar (`44px`):**
  - Left: Primary `+ New device` CTA (`Aether Blue`), secondary `Clone`, secondary `Arrange`.
  - Right: Always-accessible compact inline `Search devices…` (`185px`, `Ctrl+F` shortcut), Sort cycle/dropdown (`Name` / `Running first` / `Memory`), and segmented `List | Grid` view toggle.
- **Quiet Group Filter Pills (shown when >=1 group exists or via `Manage groups`):** `All` · `Gaming` · `AFK` · `+ Group`.
- **Contextual Batch Bar (shown ONLY when `selected_ids.len() > 0`):** Tinted `accent_soft` bar with `N selected` · `Start` · `Restart` · `Stop` · `Arrange` · `Clear`.

### 2.3 Compact Device Row Anatomy (`66px` Compact / `76px` Comfortable)
- **No 4-sided card border!** Separated by a whisper `1px hairline` inset by `12px` and full-row `6px`-rounded hover fill (`surface_hover`).
- **Columns (Left → Right):**
  1. **Checkbox (`18×18`):** Subtle at rest, highlighted on row hover or when batch selection is active.
  2. **16:9 Thumbnail (`84×48px`, radius `6px`):** Live captured preview when running (with crisp `8px` emerald dot at bottom-right corner); calm tinted device icon silhouette when stopped — **no black `#0` + `Powered Off` debug strip**.
  3. **2-Line Clean Typographic Metadata:**
     - **Line 1:** `Device Name` (`Semibold 14px`, `text_primary`) + subtle status dot & text (`Running` in emerald or `Stopped` in muted) + active app name when running (`· Mindustry`).
     - **Line 2:** Clean inline middot spec string (`AetherOS 16 · 4 Cores · 4 GB · 1280×720`) in `12px text_muted` + **at most one** quiet borderless edition badge (`AetherOS` or `SDK · Play`). **Zero 4-pill chip-soup.**
  4. **Right Actions:** Hover-revealed quick `Settings` icon button + circular `32px` primary `Play` (stopped) or `Open` (running) button + `···` overflow menu (`Open window`, `Start/Shut down`, `Restart`, `Device settings`, `Rename`, `Clone`, `Snapshot`, `Backup`, `Move to group`, `Open folder`, `Delete`).
- **Footer (`32px`, `chrome` fill + top hairline):** Left: `4 devices · 1 running` (clean plain text). Right: `Manage groups`.

### 2.4 Optional Preview Grid View
- Responsive `2–4` columns (`248px` min card width), clean `16:9` live/idle preview (`228×128`), corner status badge, 2-line footer (Name + `Android · RAM`), and clean Play/Open + `···` trigger.

---

## 3. Emulator Player Window Specification

- **Separate Native OS Window per Instance** (`egui::ViewportId` + Win32 DWM rounded corners, remembered window geometry, multi-monitor & snap support, exact aspect-ratio preservation).
- **Single Clean Title Bar (`34px`):** Brand mark, instance name, optional compact FPS pill (`60 FPS` — toggleable; raw transport `SHM`/`gRPC` shown ONLY in hover tooltip so consumers never see developer jargon), scaling mode pill (`Fit` / `1:1` / `Int` / `Fill`), Always-on-Top pin, Toolbar position/auto-hide toggle (`Right` / `Left` / `Auto-hide` / `Hidden`), and Win11 window controls.
- **Dominant Android Display Canvas (`>=94%` of window area):** Hardware-backed SHM v2 (`<1 ms`) / gRPC / H.264 stream with zero uneven letterboxing, direct touch/swipe/keyboard/gamepad input, and automatic focus-loss `/release-inputs` safety flush.
- **Collapsible, Repositionable, Customizable Side Toolbar (`40px`):**
  - **Group 1 (Gaming):** Keymapping Editor (`Ctrl+K`), Gamepad Overlay, Macro Recorder, Instance Synchronizer.
  - **Group 2 (Media & Display):** Screenshot (`F9`), Screen Recording, Volume Mute/Unmute, Rotate, Fullscreen (`F11`).
  - **Group 3 (Files & System):** Install APK, Shared Folder, AetherLink Remote, Device Settings, Customize Toolbar / `More Tools` (`···`).
  - **Android Virtual Nav (`Back` / `Home` / `Recents`):** **Off by default** when Android guest gesture navigation is active (strictly preventing duplicate navigation bars), toggleable cleanly via `More Tools -> Show sidebar Android nav` for users who prefer click navigation.
  - **Toolbar Customization Popover:** Toggle visibility and reorder toolbar tools, switch `Right` / `Left` / `Auto-hide`.
- **Two-Column `More Tools` Flyout:** Clean borderless elevated popover matching MuMuPlayer's ergonomic muscle memory (`Keyboard & Gamepad`, `Macros`, `Synchronizer`, `AetherLink`, `Device Settings`, `Restart` | `Screenshot`, `Record Video`, `Install APK`, `Volume`, `Shake`, `Shared Folder`, `Customize Toolbar`).
- **Visual Keymapping Editor Overlay:** Progressive disclosure bar (`Basic` / `Advanced`) over the live Android viewport: `+ Tap`, `+ WASD D-Pad`, `+ Mouse-Look Aim`, `+ Swipe`, `+ Macro Key`, opacity slider, drag-and-drop pin placement with live coordinate snapping, Save & Cancel.

---

## 4. Settings, Create Device & Dialog Specifications

- **Viewport-Safe Modal Height:** Every modal computes `max_scroll_h = (ctx.screen_rect().height() - 190.0).clamp(240.0, 480.0)` so **zero controls are ever clipped** at `1280×720` or `200%` DPI.
- **9-Category Device Settings:** Left `156px` rail (`Performance`, `Display`, `Sound`, `Network`, `Device model`, `Disk`, `Developer`, `Shortcuts`, `Other`) with `3px` Fluent indicator; right scrollable grouped rows (zero nested boxes); live amber notice `"Restart required to apply hardware changes"` shown ONLY when restart-scoped fields changed; `Restore defaults`, `Cancel`, `Save`.
- **Create Device Modal:** Name, Engine Runtime (`Aether Runtime` vs `SDK Compatibility`), Edition (`Gaming`, `Lite`, `Developer`), Android version selector, honest live System Image status + 1-click download, Orientation, Device count stepper, Operating mode radio rows, collapsible Advanced Hardware section, and truthful host capacity estimate.
- **Arrange Windows Modal:** Grid vs Cascade selector, live visual monitor preview diagram, columns/spacing sliders, monitor dropdown, auto-resize toggle.
- **Delete Confirmation, Rename, Group Manager, Error & Backup Dialogs:** Consistent header/footer geometry, keyboard `Esc` dismissal, explicit destructive styling on Delete.

---

## 5. Dedicated Android Image Manager Specification

First-class `Images` rail destination (also reachable from Create Device & Tools):
- **Segmented Filter:** `All` | `AetherOS (Independent)` | `SDK Compatibility`.
- **Honest Visual Separation:** Clearly distinguishes independent source-built **AetherOS 16** (Digitalis ARM64, no Google Play) from **SDK Compatibility** images (official user-downloaded Google Play / AOSP SDK images).
- **Per-Image Metadata Displayed Clearly:** Android version & API level, edition, installation status (`Installed` / `Downloadable` / `Manual SDK` / `Experimental Linux Only`), engine compatibility, architectures (`x86_64`, `ARM64`, `ARM32` explicit availability), Google Play (`Included` vs `Not installed`), Root availability, download & installed size, and security patch date.
- **Actions:** Download/Install (with slim progress bar), Update, Import Offline Archive, Remove (with confirmation).

---

## 6. Advanced Gaming, Macros & Opt-In Aether Agent (Agent 2 Coordination)

- **Progressive Disclosure:**
  - *Keymapping & Gamepad:* Preset cards at top (`FPS`, `MOBA`, `ARPG`), expandable live sensitivity, deadzone, XInput controller status, and AndroidBox/QtScrcpy JSON import.
  - *Macros & Automation Workflows:* Clean step list (`Tap`, `Swipe`, `Wait`, `Key`, `Loop`) with Record/Play/Stop and safe-workflow scope indicator.
  - *Opt-In Aether Agent:* Explicitly shows **Disabled by default** toggle, loopback-only scope, permission allowlist summary, live emergency-stop button, and recent audit log — zero unrequested background automation.
