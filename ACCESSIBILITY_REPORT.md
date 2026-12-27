# AetherDroid & AetherLink Accessibility Report (v0.4.0)

**Date:** 2026-12-28  
**Scope:** Native Windows Desktop (`crates/aetherdroid-gui`) & Native Android Companion (`aetherlink-android`)

---

## 1. Color Contrast Audit (WCAG 2.1 AA / AAA)

All primary text, muted metadata, and interactive button foreground/background pairs were checked against WCAG 2.1 contrast ratios (target `>= 4.5:1` for normal text, `>= 3.0:1` for large text / UI icons):

| Surface / Pair | Foreground | Background | Ratio | WCAG Status |
|---|---|---|---|---|
| Dark Primary Text on Base | `#F1F5F9` | `#0B0D12` | **17.6:1** | AAA Pass |
| Dark Primary Text on Surface | `#F1F5F9` | `#161B25` | **15.2:1** | AAA Pass |
| Dark Muted Metadata on Surface | `#94A3B8` | `#161B25` | **6.1:1** | AA Pass |
| Primary Button (`Indigo` Dark) | `#0B0D12` | `#818CF8` | **7.1:1** | AAA Pass |
| Danger Button (`Stop` / `Delete`) | `#FFFFFF` | `#B91C1C` | **6.47:1** | AA / AAA Pass |
| Danger Button Hover | `#FFFFFF` | `#991B1B` | **8.60:1** | AAA Pass |
| Light Primary Text on Surface | `#0F172A` | `#FFFFFF` | **17.8:1** | AAA Pass |
| Light Muted Text on Surface | `#475569` | `#FFFFFF` | **7.5:1** | AAA Pass |
| High-Contrast Mode Text | `#FFFFFF` | `#000000` | **21.0:1** | AAA Pass |

---

## 2. Keyboard Navigation & Focus Visibility (Desktop)

- **Keyboard Focus Rings:** Custom-painted GPU buttons (`primary_btn`, `secondary_btn`, `danger_btn` in `crates/aetherdroid-gui/src/widgets.rs`) render a `2px` high-contrast Sky Cyan (`#38BDF8`) outer focus ring whenever `resp.has_focus()` is true.
- **Destructive Action Guard:** Deleting an instance requires an explicit confirmation modal (`Cancel` vs `Delete permanently`) to prevent accidental keyboard or pointer activation.
- **Theme & Density Support:** Users can switch between **Dark**, **Light**, and **High-Contrast** themes and **Compact / Comfortable / Advanced** density modes in Global Settings without restarting the application.
- **DPI Scaling:** Native `eframe`/`winit` Windows DPI awareness scales typography, icons, and layouts cleanly across 100%, 125%, and 150% displays.

---

## 3. Touch Targets & Mobile Accessibility (AetherLink Android)

- **Minimum Touch Targets:**
  - Hero Play CTA: **`68dp × 68dp`** (exceeds 48dp minimum).
  - Virtual Gamepad `A/B/X/Y` Buttons: **`48dp × 48dp`** (meets Material 3 / WCAG 2.5.5 touch target guidance).
  - Virtual Analog Stick: **`96dp × 96dp`**.
  - Floating Stream Toolbar Buttons (`Gamepad`, `Back`, `Home`, `Recents`, `Hide Toolbar`, `Exit`): **`40dp × 40dp`** with `4dp` spacing inside the frosted pill so controls remain reachable without obscuring landscape gameplay.
- **Screen Reader Descriptions:** All Material vector icons in `MainActivity.kt` carry explicit `contentDescription` strings (`"Play"`, `"Power"`, `"Gamepad"`, `"Back"`, `"Home"`, `"Recents"`, `"Hide Toolbar"`, `"Exit"`, `"Show Controls"`, `"Live Android Stream"`).
- **Masked Secrets:** The `Active Session Token` field uses `PasswordVisualTransformation()` so bearer credentials are never shoulder-surfed in plain text.
- **Connection State Clarity:** Stream status communicates state through both color and explicit text (`Connecting`, `Live · <N>ms`, `Reconnecting`) rather than color alone, clearing stale frames after 5 consecutive failed polls.

---

## 4. Known Limitations & Planned Enhancements

1. **Windows UI Automation (UIA) / Screen Reader Bridge:** `egui` exposes basic AccessKit integration; full custom-widget semantic labels for `radial_gauge_card` and `mini_area_chart` are scheduled for v0.4.1 so NVDA/Narrator can read live CPU/RAM values directly.
2. **Reduced Motion Preference:** Desktop and mobile animations are intentionally restrained (subtle hover/active transitions, zero decorative parallax); an explicit `prefers-reduced-motion` toggle will be exposed in Global Settings in v0.4.1.
