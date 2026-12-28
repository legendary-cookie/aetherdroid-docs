# Competitor UX Audit — Commercial Android Emulators, Remote Streaming & Modern OS References

> **Scope:** Workflow-level teardown of MuMuPlayer 12/NX, LDPlayer 9/14, LDMultiplayer, OSLink, MuMuPlayer Mobile, BlueStacks 5, GameLoop, NoxPlayer, Moonlight, Steam Link, Playnite, Windows 11 Fluent, Samsung One UI 7, Google Pixel Tablet, Launcher3, and Lawnchair.  
> **IP Boundary:** Study workflows, ergonomics, density, and information architecture strictly. Zero proprietary logos, artwork, source code, or protected assets are copied.

---

## 1. Primary Desktop Emulator References

### 1.1 MuMuPlayer 12 / NX (Local Host Inspected + Workflow Audit)
- **What Makes It Feel Polished:**
  - **Calm, uncluttered Device Manager:** Single-purpose list centered on creating, launching, and organizing instances. No CPU/GPU gauges or dashboard charts competing for attention.
  - **Clean 16:9 Mini-Preview + Circular Action Button:** Users scan device thumbnails effortlessly and launch/focus with a single circular Play/Open icon on the far right, with secondary actions tucked behind a quiet `···` menu.
  - **Single-Chrome Emulator Window:** Thin dark title bar carrying instance name, compact pin/minimize/maximize/close controls, and a slim collapsible right-side icon rail with a two-column `More Tools` flyout.
  - **Categorized Settings Dialog:** Left vertical category list (`Performance`, `Display`, `Sound`, `Network`, `Model`, `Disk`, `Other`, `Shortcuts`) paired with grouped right-hand rows and clear Save/Restart notice.
- **What AetherDroid Must Avoid / Surpass:**
  - Promotional banners, membership popups (`membership_marketing_guide_entrance_overseas` observed in local `nx_main.json`), bundled game store tabs, 6.89 GB duplicated Qt5/CEF install footprint, and always-on unrequested background remote service.

### 1.2 LDPlayer 9 / 14 & LDMultiplayer (Local Host Inspected + Workflow Audit)
- **What Makes It Excel for Power & Multi-Instance Users:**
  - **Dense, Efficient Multi-Instance Table (`LDMultiplayer`):** Compact rows (~52–60px) allow 8–12 instances visible simultaneously without scrolling; checkboxes + batch start/stop/restart/clone make multi-account workflows effortless.
  - **Window Arrangement Modal:** Clear Grid vs Diagonal/Cascade selector, columns per row, monitor picker, and auto-resize toggle with immediate visual predictability.
  - **Synchronizer & Visual Keymapping:** One-click Synchronizer toggle to mirror inputs across selected instances; drag-and-drop translucent key pins (`Tap`, `WASD`, `Aim/Mouse-Look`, `Macro`) over the live game frame with opacity slider (`res/key_show_*.png` pattern confirms clear visual affordance for aim/direction/mouse controls).
- **What AetherDroid Must Avoid / Surpass:**
  - Older visual styling (hard grey bevels, cramped icon spacing, dated dialog chrome), ad-supported launcher widgets, and legacy Android 9 default base.

### 1.3 Secondary Desktop References (BlueStacks 5, GameLoop, NoxPlayer, Playnite, Windows 11 Fluent)
| Reference | Pattern to Adopt | Pattern to Reject |
|---|---|---|
| **BlueStacks 5** | Eco Mode (1-click background FPS cap + mute indicator), clean Macro Manager list with loop/interval settings | Sponsored app icons on Android desktop, heavy Now.gg / BlueStacks X ad shell |
| **GameLoop** | Smart per-game keymap profile selector (auto-binds presets without overwhelming beginners) | Tight store lock-in, cluttered launcher storefront |
| **NoxPlayer** | Clean visual keymap palette on right side of editor when editing bindings | Heavy adware footprint, dated dark-grey boxy dialogs |
| **Playnite** | Fast library filtering, clean list vs grid density toggle, zero visual noise, snappy native responsiveness | Game-launcher-only metadata hierarchy (AetherDroid manages OS instances first) |
| **Windows 11 Fluent (WinUI 3)** | `DWMWA_WINDOW_CORNER_PREFERENCE` rounded OS windows, 3px left accent rail indicator, borderless grouped settings cards with 1px inner dividers, animated pill toggles, subtle hover elevations | Oversized touch-first padding on desktop list rows (keep desktop compact!) |

---

## 2. Primary Mobile Remote Gaming References

### 2.1 OSLink & MuMuPlayer Mobile
- **Strongest Patterns:**
  - **Host-First Home Screen:** Single compact computer header (`Gaming PC · Online · 12 ms` + `Remote Desktop` CTA) followed immediately by running instances ready to tap-and-play.
  - **2-Column & 3-Column Live Monitoring Grid:** Crucial for AFK/gacha multi-instance users checking 4–9 farming instances at a glance on a phone screen, with configurable thumbnail refresh (`5s` / `10s` / `30s` / `Off`) and one-tap batch start/restart/stop.
  - **Frictionless Instance Switching:** Switch between running instances or back to the monitoring grid without tearing down the entire app navigation stack.
  - **Landscape-First Remote Gaming:** Automatic landscape lock, floating translucent edge menu that auto-hides during active play, quick toggle between Direct Touch, Virtual Controller, and Mouse/Touchpad.
- **What to Fix vs Earlier AetherLink:**
  - Hide internal encoder/codec strings (`h264_amf`, `MediaCodec`) from consumer Home cards.
  - Eliminate repetitive bordered black rectangles; use clean tonal M3 card elevation with clear visual hierarchy.
  - Respect Android gesture bar & display cutout safe areas strictly so virtual buttons never collide with system navigation.

### 2.2 Moonlight & Steam Link
- **Strongest Patterns:**
  - **Moonlight:** Ultra-clean host grid, crisp latency/FPS HUD that stays tiny and non-intrusive, automatic external Bluetooth/USB controller detection that hides the virtual overlay automatically, and rock-solid aspect ratio handling (`Fit`, `Fill`, `Zoom`).
  - **Steam Link:** Ergonomic sculpted translucent virtual controller (distinct stick thumb rings, 8-way D-pad, slightly angled ABXY cluster, L1/L2/R1/R2 top corners, dedicated drag-and-resize Layout Editor with per-game presets and transparency slider).

---

## 3. Modern Android Guest & Tablet Launcher References

### 3.1 Google Pixel Tablet, Samsung One UI 7, Launcher3 & Lawnchair
| Pattern | Reference | Application to AetherOS & Aether Home |
|---|---|---|
| **Calm Atmospheric Wallpapers** | Pixel Tablet / One UI 7 | 4 original sculpted high-res wallpapers (`Horizon`, `Glacier`, `Obsidian`, `Dusk`) with calm negative space on the left for clock & icon contrast |
| **Unified Adaptive Icon Masking** | One UI 7 / Lawnchair | Enforce consistent squircle (or user-selected circle/rounded-square) icon framing with subtle drop shadow so Play Store, Chrome, Files, Settings, and user games look visually unified |
| **Frosted Floating Tablet Dock** | Pixel Tablet / iPadOS | Translucent floating pill dock at bottom center (`Favorites` + hairline divider + `All Apps` trigger) without harsh 1dp white outlines |
| **Glance Top Row + Compact Search** | Pixel Tablet / MuMu 12 | Clean variable-weight clock & date on top-left, frosted borderless quick-search pill & home settings icon on top-right |
| **Smart App Organization** | One UI / Launcher3 | Group telephony/SIM/legacy AOSP tools into an optional `System Tools` folder (never deleting system components); keep user games & key apps front and center |
| **Clean Multi-Page & Drawer** | Lawnchair / Launcher3 | Horizontal paged workspace with subtle dot indicator, swipe-up searchable App Drawer with `All` / `Games` / `Recent` filters, drag/reorder, long-press context menu, and full `Launcher3` fallback |

---

## 4. Synthesis Matrix — Workflow Benchmarks

| Workflow | Best-in-Class Reference | AetherDroid Target Implementation |
|---|---|---|
| **Device Creation** | MuMuPlayer 12 | Clean single-column modal: Name, Engine (`Aether Runtime` vs `SDK Compat`), Edition (`Gaming`/`Lite`/`Developer`), honest image availability + 1-click download, Orientation, Count stepper, Operating mode, collapsible Advanced hardware |
| **Instance Management** | MuMuPlayer + LDMultiplayer | Compact 66px list rows (or 16:9 preview grid), inline search + group filter pills + sort, contextual batch action bar on selection, single circular Play/Open button |
| **Emulator Window** | MuMuPlayer NX + LDPlayer 9 | Native Win11 rounded OS window, 34px single titlebar (optional FPS, Fit/1:1/Fill, Pin, Toolbar toggle), customizable/auto-hiding 40px side rail, 2-col More Tools flyout, zero duplicated Android nav |
| **Settings** | MuMuPlayer + Windows 11 Settings | 9-category left rail + smooth scrollable borderless grouped rows, zero clipping, live `"Restart required"` indicator, Restore Defaults |
| **Keymapping & Macros** | LDPlayer + BlueStacks | Progressive disclosure: Basic Tap/WASD/Aim presets + Advanced visual overlay editor with drag/opacity/deadzone + clean step-based visual macro builder |
| **Image Management** | Android Studio (clarity) + MuMu (simplicity) | Dedicated Images view separating independent `AetherOS 16` from `SDK Compatibility`, explicitly showing API level, ARM64/ARM32, Play Store, Root, Sizes, and Security Patch |
| **Android Guest** | Pixel Tablet + One UI 7 | Aether Home with unified adaptive icons, 4 original wallpapers, frosted dock, folders, widgets, multi-page workspace, landscape/portrait responsiveness |
| **Mobile Remote Gaming** | OSLink + Moonlight + Steam Link | Clean tonal M3 Home, 1/2/3-col live monitoring grid, safe-area-aware landscape gaming with auto-hiding bar, sculpted virtual controller + Layout Editor, separate Desktop mode |
