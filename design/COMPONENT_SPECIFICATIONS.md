# AetherDroid & AetherLink — Component Specifications

> **QA Verification Surface:** Launch `AetherDroid.exe --component-showcase` (and `--theme light` / `--theme hc`) to inspect every native desktop component and all **8 interaction states** live (`normal`, `hover`, `pressed`, `focused`, `selected`, `disabled`, `loading`, `error`).

---

## 1. Universal 8-State Contract

Every interactive component in `crates/aetherdroid-gui/src/components.rs` and `aetherlink-android` implements the full 8-state visual contract:

| State | Visual Specification (Dark / Light) | Accessibility Rule |
|---|---|---|
| **Normal** | Token base fill (`accent` for primary, `surface` for secondary, transparent for subtle/icon) | Minimum `4.5:1` text contrast (`3:1` non-text icon) |
| **Hover** | Subtle luminance lift (`accent_hover` or `surface_hover`, `100ms` transition) | Pointer cursor cue + tooltip on icon-only controls |
| **Pressed** | Tactile luminance step down (`accent_pressed` / `surface_active`) | Immediate visual confirmation on pointer down |
| **Focused** | Explicit `2px` outer focus ring (`text_primary` on accent buttons, `accent` on neutral controls) with `2px` offset | Always visible during keyboard `Tab` / `Shift+Tab` navigation |
| **Selected** | `3px` Fluent vertical accent bar (nav rail & settings categories), elevated pill + semibold label (segmented), or `accent_soft` tint (batch row) | Never relies on color alone (paired with bar, checkmark, or weight shift) |
| **Disabled** | `surface_hover` / `input_well` fill, `text_disabled` foreground, `Sense::hover()` (non-clickable) | Cursor does not indicate clickability |
| **Loading** | Compact vector progress ring (`14–16px`) or `4px` accent progress bar; CTA disabled to prevent double submit | Clear action text (`Downloading…`, `Starting…`) |
| **Error** | `danger_soft` tint surface + `danger` triangle vector icon + concise actionable copy (never vague apologies) | Inline below input or contextual banner inside modal |

---

## 2. Desktop Native Component Catalog (`crates/aetherdroid-gui/src/components.rs`)

### 2.1 Buttons & Action Triggers
- **Primary Button (`primary_button`):** Height `30px` (`32px` comfortable), min-width `84px`, measured `Segoe UI Semibold 13px` label (never wraps), radius `6px`, `accent` fill + `accent_fg` text. Used strictly once per toolbar/dialog footer for the primary action (`+ New`, `Create device`, `Save`).
- **Secondary Button (`secondary_button`):** Height `30px`, `surface` fill + `1px border_subtle` stroke (`border_strong` on hover), `text_primary` label. Used for secondary actions (`Clone`, `Arrange`, `Cancel`, `Restore defaults`).
- **Subtle / Ghost Button (`subtle_button`):** Height `28px`, transparent at rest, `surface_hover` on hover. Used for low-emphasis disclosures (`Advanced hardware options`, `Show all`).
- **Danger Button (`danger_button`):** Height `30px`, `danger` fill (`#DC3545` dark / `#B91C1C` light), `#FFFFFF` semibold label. Used exclusively for confirmed destructive actions (`Delete`).
- **Circular Action Button (`circle_action_button`):** `32×32px` circle (`radius 16px`), used for the MuMu-inspired primary per-device `Play` / `Open` action.
- **Icon Button (`icon_button`):** `30×30px` borderless hit target, `6px` radius hover fill, `15px` vector glyph, mandatory hover tooltip.
- **Windows 11 Caption Controls (`win_control_btn`):** `42×32px` hit targets, crisp `10px` optical glyph (`Minimize`, `Maximize/Restore`, `Close`), `#C42B1C` red hover fill with `#FFFFFF` glyph on Close.

### 2.2 Selection & Input Controls
- **Toggle Switch (`toggle_switch`):** `40×20px` pill track (`radius 10px`), smooth animated `12.5px` thumb (`0ms` when `reduced_motion` enabled). Off state uses `input_well` + `1px border_subtle`; On state uses `accent` + `accent_fg` thumb.
- **Checkbox (`fluent_checkbox`):** `18×18px` rounded square (`radius 4px`), vector checkmark on checked, measured single-box allocation preventing RTL/LTR layout collisions.
- **Radio Row (`fluent_radio_row`):** Full-width `36px` selectable row, `15px` radio circle with centered `6px` dot when active, semibold title + muted inline description.
- **Segmented Control (`segmented_control`):** Unified `30px` recessed `input_well` track (`radius 7px`) with `3px` inner padding and elevated `surface_elevated` active pill (`radius 5px`). Replaces disconnected button groups.
- **Dropdown (`fluent_dropdown`):** `30px` button with `1px border_subtle` + right vector chevron; opens border-refined elevated popup (`shadow blur 14px`) with `28px` hoverable rows and left accent checkmark for current selection.
- **Numeric Stepper (`numeric_stepper`):** Unified `30px` recessed well `[ - | value | + ]` with `28px` hit targets and disabled styling at `min`/`max` bounds.
- **Slider (`fluent_slider_f32` / `fluent_slider_u32`):** `4px` rounded track with `accent` filled left segment and `16px` double-ring circular thumb (`surface_elevated` outer ring + `accent` inner core).
- **Text & Search Fields (`fluent_text_field` / `fluent_search_field`):** `30px` `input_well` with `1px border_subtle` and signature Windows 11 `2px` bottom `accent` focus bar. Search field embeds left magnifying-glass icon and inline clear (`×`) icon when non-empty.

### 2.3 Structural & Navigation Components
- **Navigation Rail Item (`rail_nav_item`):** `52×46px` vertical tile inside `64px` rail, `3×18px` left `accent` pill when active, `16px` vector icon + `10.5px` label.
- **Grouped Settings Surface (`settings_group` + `settings_group_row`):** Single `surface` card (`radius 8px`, `1px hairline` edge) containing rows separated strictly by `1px hairline` inset by `14px` — **zero nested bordered cards**.
- **Underline Tab Strip (`tab_strip`):** Horizontal `32px` tabs with `2px` bottom `accent` bar on the active tab and full-width bottom hairline.
- **Device Row (`render_device_row`):** Compact `66px` (or `76px` comfortable) full-width row with subtle hover fill and bottom hairline (NO 4-sided box!). Contains: subtle checkbox (shown on hover or active multi-select), `76×44px` clean 16:9 preview thumbnail with corner status dot (NO black debug banner), 2-line typographic hierarchy (Semibold name + quiet status/active app on line 1; clean inline spec string + single quiet edition badge on line 2), right circular `Play`/`Open` CTA + hover `Settings` + `···` menu.
- **Batch Contextual Bar:** Inline accent-tinted bar (`38px`) appearing smoothly above the list ONLY when `selected_ids.len() > 0`, showing `N selected`, `Start`, `Restart`, `Stop`, `Arrange`, and `Clear`.
- **Empty, Loading & Error States:** Centered calm circular icon + heading + short guidance + primary CTA (`empty_state`); inline vector spinner (`loading_spinner`); tinted contextual banner (`error_banner`) with semantic icon.

---

## 3. Mobile Native Component Catalog (`aetherlink-android` & `aether-home`)

- **Tonal Surface Cards (Zero Outlined Box Spam):** Use M3 `surface` (`#191D25` dark / `#FFFFFF` light) with `12dp` radius and optional `0.5dp` whisper hairline instead of stark `1dp` bright outlines.
- **Touch Targets:** Minimum `48dp × 48dp` for all interactive phone controls; `50dp` ABXY buttons; `112dp` analog stick pads (scalable `0.75x–1.35x`).
- **Safe-Area Insets:** Every mobile screen uses `statusBarsPadding()`, `navigationBarsPadding()`, and `displayCutoutPadding()` (including landscape gaming overlays).
- **Virtual Controller Primitives:** Sculpted translucent analog stick (`MovableAnalogStick`) with directional rim glow, 8-way sculpted `VirtualDPad`, ergonomic diamond `AbxyCluster`, top-corner `ShoulderPill` (`L1/L2/R1/R2`), centered `MetaPill` (`View`/`Menu`), and interactive drag/scale/opacity `ControllerLayoutEditor`.
- **Adaptive Tablet Launcher Tiles (`aether-home`):** Unified masked squircle (`24%` corner radius) or circle framing across all installed apps, translucent `2×2` folder preview with smooth dialog sheet, frosted floating dock with subtle top edge highlight.
