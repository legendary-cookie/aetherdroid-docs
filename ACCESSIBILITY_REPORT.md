# AetherDroid, Aether Home & AetherLink Accessibility Report (v0.5.0)

**Date:** 2026-12-28  
**Scope:** Native Windows Desktop (`crates/aetherdroid-gui`), Android 14 Guest Launcher (`aether-home`), and Android Companion (`aetherlink-android`).

---

## 1. Recalculated WCAG 2.1 Contrast Verification (Actual Implementation RGB Tokens)

All color pairs below are verified directly against the implemented hex tokens in `theme.rs`, `widgets.rs`, `aether-home/MainActivity.kt`, and `aetherlink-android/MainActivity.kt`:

| Surface / Control | Foreground | Background | Ratio | WCAG 2.1 Status |
|---|---|---|---:|---|
| Dark Primary Text on Surface | `#F1F3F5` | `#22252B` | **13.81:1** | AAA Pass |
| Dark Muted Metadata on Surface | `#9AA3B0` | `#22252B` | **6.03:1** | AA Pass |
| Dark Primary CTA (`+ New device`, `Save`) | `#0B1117` | `#36A9F4` | **7.35:1** | AAA Pass |
| Light Primary CTA | `#FFFFFF` | `#0369A1` | **5.93:1** | AA Pass |
| Light Primary CTA Hover | `#FFFFFF` | `#025989` | **7.56:1** | AAA Pass |
| Light `Running` Status Text | `#047857` | `#FFFFFF` | **5.48:1** | AA Pass |
| Danger CTA (`Delete`) | `#FFFFFF` | `#B91C1C` | **6.47:1** | AA Pass |
| Danger CTA Hover | `#FFFFFF` | `#991B1B` | **8.31:1** | AAA Pass |
| High-Contrast Text | `#FFFFFF` | `#000000` | **21.00:1** | AAA Pass |
| Aether Home `Files` Icon Tile | `#FFFFFF` | `#B45309` | **5.02:1** | AA Pass |

---

## 2. Keyboard Navigation, Focus Visibility & Theme Preferences

- **Focus Rings:** Custom-painted desktop buttons (`accent_btn`, `secondary_btn`, `danger_btn`, `icon_square_btn`, `icon_ghost_btn`, `segment_btn` in `widgets.rs`) paint an explicit `1.5–2.0px` high-contrast focus ring whenever `resp.has_focus()` is active.
- **Destructive Action Modality:** Deleting any Android device requires confirmation inside a blocking `egui::Modal` (`Cancel` vs `Delete`).
- **User Preferences (Global Settings → Appearance):** Supports **Dark**, **Light**, **Follow System** (Windows registry `AppsUseLightTheme`), and **High-Contrast** themes, 5 accent choices, **Compact / Comfortable** density, **Font Scaling (`0.9x–1.3x`)**, and **Reduced Motion** (`style.animation_time = 0.0`).

---

## 3. Mobile Touch Targets & Screen Reader Labeling

- **AetherLink Android (`MainActivity.kt`):**
  - Virtual gamepad `A/B/X/Y` buttons: **`48dp × 48dp`** (resizable `0.75x–1.3x`).
  - Virtual analog stick: **`104dp × 104dp`** (repositionable via drag in Edit Layout mode).
  - Top bar & session menu actions: **`40dp × 40dp`** minimum, with `contentDescription` on all interactive Material vector icons.
  - Session token input uses `PasswordVisualTransformation()`.
  - Stream status communicates state with both color and explicit text (`Connecting`, `720p · 60 FPS · 10ms`, `Reconnecting`).
- **Aether Home (`aether-home/MainActivity.kt`):**
  - Home launcher tiles: **`62dp × 62dp`**; dock icons: **`46dp × 46dp`**; App Drawer tiles: **`56dp × 56dp`** icons with explicit labels.
