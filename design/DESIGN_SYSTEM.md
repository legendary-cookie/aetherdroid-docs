# Aether Product Family — Brand Identity & Unified Design System (v1.0)

> **Product Family:** **AetherDroid** · **AetherOS** · **Aether Home** · **AetherLink** · **Aether Agent**  
> **Editable Design Tokens (W3C DTCG / Figma Tokens Studio Compatible):** [`design/tokens/aether-design-tokens.json`](./tokens/aether-design-tokens.json)  
> **Editable Vector Brand Marks:** [`design/brand/`](./brand/) (`aetherdroid-logo.svg`, `aetheros-logo.svg`, `aether-home-logo.svg`, `aetherlink-logo.svg`, `aether-agent-logo.svg`)  
> **Raster Brand Suite & Multi-Res `.ico`:** `aetherdroid/assets/brand/aetherdroid_icon_{16..1024}.png`, `aetherdroid.ico`  
> **Original AetherOS Wallpapers:** [`design/wallpapers/`](./wallpapers/) (`Horizon`, `Glacier`, `Obsidian`, `Dusk`)

---

## 1. Brand Identity & Visual Architecture

The Aether product family shares a restrained, precision-engineered geometric language inspired by modern Windows 11 Fluent surfaces, Linear's calm typographic hierarchy, and Pixel/One UI spatial clarity:

- **Master Mark (`AetherDroid`):** An original architectural folded-prism **`A`** formed by twin beveled facets in calibrated **Aether Blue** (`#2E9BFF` → `#1565C0`) centered on a deep graphite rounded squircle (`#141923`). Engineered for razor-sharp legibility from `16×16` Windows taskbar/tray icons up to `1024×1024` installer hero artwork.
- **Product Family Sub-Marks (Unified Geometry):**
  - **AetherDroid** (`aetherdroid-logo.svg`): Folded Aether Blue prism `A` — desktop manager & player.
  - **AetherOS** (`aetheros-logo.svg`): Stacked precision horizon planes — independent Android 16 guest OS.
  - **Aether Home** (`aether-home-logo.svg`): Balanced 3-squircle + 1-orb spatial grid — tablet launcher.
  - **AetherLink** (`aetherlink-logo.svg`): Interlocking dual-endpoint bridge link — mobile remote companion.
  - **Aether Agent** (`aether-agent-logo.svg`): Emerald-bounded hexagonal core — opt-in sandboxed automation.
- **Anti-Cliché Guardrails:**
  - **Zero** AI-purple/cyan neon glows, **zero** futuristic HUD grids, **zero** oversized pill spam, **zero** heavy 4-sided borders around every list row, and **zero** emojis used as primary UI icons.

---

## 2. Color System & Semantic Tokens

All color pairings are calibrated to a **single cool-neutral slate family** (never mixing warm and cool grays) with **one primary accent** (Aether Blue by default, plus 4 calibrated custom accent presets).

### 2.1 Surface & Text Tokens

| Token | Dark (Default) | Light | High-Contrast | Role |
|---|---|---|---|---|
| `chrome` | `#0E1116` | `#ECEFF4` | `#050608` | Title bar & navigation rail |
| `canvas` | `#12151B` | `#F4F6F9` | `#000000` | Main workspace background |
| `surface` | `#191D25` | `#FFFFFF` | `#0F1218` | Grouped settings containers, preview cards, modals |
| `surface_elevated` | `#202530` | `#FFFFFF` | `#161B24` | Popovers, dropdown menus, active segmented pills |
| `surface_hover` | `#252B37` | `#EEF2F7` | `#202735` | Row and button hover fill |
| `surface_active` | `#2C3342` | `#E3E9F2` | `#2A3345` | Pressed / selected fill |
| `input_well` | `#141820` | `#F8FAFC` | `#000000` | Recessed text inputs & segmented tracks |
| `chip` | `#222733` | `#E9EEF5` | `#1D2330` | Borderless secondary badge fill |
| `hairline` | `#232834` | `#E4E9F0` | `#8896AE` | 1px subtle row & section dividers |
| `border_subtle` | `#2E3545` | `#D0D8E4` | `#C4D0E3` | Control outlines & modal edges |
| `border_strong` | `#455068` | `#9AA6BA` | `#FFFFFF` | Hover/active control strokes |
| `text_primary` | `#F2F5F9` | `#141923` | `#FFFFFF` | Primary titles & labels (**15.1:1** dark, **17.2:1** light) |
| `text_secondary` | `#B8C2D1` | `#434E61` | `#E5ECF6` | Secondary descriptions (**8.7:1** dark, **8.3:1** light) |
| `text_muted` | `#8792A4` | `#5D697E` | `#CCD7E8` | Metadata, specs, placeholders (**5.1:1** dark, **5.4:1** light) |
| `text_disabled` | `#586274` | `#9AA4B5` | `#9AA8BF` | Disabled labels & icons |

### 2.2 Accent & Semantic Status Tokens

| Token | Dark | Light | High-Contrast | Contrast Verification |
|---|---|---|---|---|
| **Aether Blue (Default)** | `#2E9BFF` (fg `#081018`) | `#0066CC` (fg `#FFFFFF`) | `#66C7FF` (fg `#000000`) | Dark **7.18:1** (AAA) · Light **5.83:1** (AA) |
| **Indigo** | `#7B8BFF` (fg `#081018`) | `#4338CA` (fg `#FFFFFF`) | `#93A2FF` (fg `#000000`) | Dark **6.55:1** · Light **8.61:1** |
| **Emerald** | `#34D399` (fg `#06130E`) | `#047857` (fg `#FFFFFF`) | `#4ADE80` (fg `#000000`) | Dark **10.8:1** · Light **5.48:1** |
| **Amber** | `#F5B942` (fg `#140F05`) | `#B45309` (fg `#FFFFFF`) | `#FDE047` (fg `#000000`) | Dark **10.9:1** · Light **5.02:1** |
| **Rose** | `#FB7185` (fg `#18080B`) | `#BE123C` (fg `#FFFFFF`) | `#FDA4AF` (fg `#000000`) | Dark **7.25:1** · Light **6.37:1** |
| `online` | `#34D399` | `#047857` | `#4ADE80` | Status dots & running labels |
| `warning` | `#F5B942` | `#B45309` | `#FDE047` | Restart notices & reconnecting banners |
| `danger` | `#DC3545` (fg `#FFFFFF`) | `#B91C1C` (fg `#FFFFFF`) | `#F87171` (fg `#000000`) | Destructive CTAs (`Delete`, `Revoke`) |

**Theme Modes Supported Live:** `Dark`, `Light`, `Follow System` (Windows `AppsUseLightTheme` registry / Android system dark mode), and `High Contrast`.

---

## 3. Typography Scale

- **Windows Desktop:** Native **`Segoe UI Variable`** (regular) + **`Segoe UI Semibold`** (titles, buttons, section headers — zero faux-bold distortion) + **`Cascadia Mono`** / `Consolas` (strictly for ADB endpoints, FPS telemetry, shortcuts, and audit logs).
- **Android Guest & AetherLink Mobile:** Native **`Roboto`** / **`One UI Sans`** variable weights + `FontFamily.Monospace` for diagnostics/pairing codes.
- **Scale & Hierarchy:**

| Role | Size | Weight | Usage |
|---|---|---|---|
| `Title Large` | `18px` / `20sp` | Semibold (600) | Page headers (`Images`, `AetherLink Remote`) |
| `Title Medium` | `15.5px` / `16sp` | Semibold (600) | Modal headers, group titles |
| `Title Small` | `13.5px` / `14sp` | Semibold (600) | Device names, section headings, primary buttons |
| `Body` | `13px` / `13.5sp` | Regular (400) | Settings row labels, descriptions, menu items |
| `Caption` | `11.5px` / `12sp` | Regular (400) | Inline spec strings (`AetherOS 16 · 4 Cores · 4 GB`), subtitles |
| `Micro` | `10.5px` / `11sp` | Medium (500) | Rail labels, status pills, keyboard shortcut caps |

Live **Font Scaling** (`0.9x` – `1.3x`) is respected uniformly across all desktop controls and Android respects system `fontScale`.

---

## 4. Spacing Grid, Density & Shape Lock

- **Base Grid:** Strict `4px` micro-unit / `8px` layout rhythm (`4 / 8 / 12 / 16 / 20 / 24px`).
- **Density Modes:**
  - **Compact (Default for Multi-Instance Efficiency):** `66px` device row height, `6px` item spacing, `8px` row padding.
  - **Comfortable:** `76px` device row height, `10px` item spacing, `12px` row padding.
- **Locked Corner Radius Scale (Consistency Rule):**
  - `4px` (`xs`): Checkboxes, small keyboard shortcut caps, micro badges.
  - `6px` (`sm`): Buttons, text fields, dropdowns, menu rows, active segmented pills.
  - `8px` (`md`): Grouped settings containers, 16:9 preview thumbnails, grid cards, flyouts.
  - `10px` (`lg`): Modals, dialogs, floating tablet dock containers.
  - `999px` (`pill`): Animated toggle switches, circular Play/Open action buttons, status dots.

---

## 5. Iconography & Motion Principles

- **Vector Icon Library:** Unified `1.5px` optical stroke weight (`24×24` optical grid snapped cleanly at `14–18px` desktop and `20–24dp` Android). Zero emojis, zero mixed icon styles, crisp Windows 11 caption glyphs (`Minimize`, `Maximize/Restore`, `Close`).
- **Motion Principles:**
  - **Purposeful & Fast:** `100 ms` hover/press state transitions, `160 ms` toggle/panel transitions, `220 ms` overlay auto-hide fade.
  - **Zero Continuous Idle Rendering:** Animations run strictly during active transitions and stop repainting immediately when settled.
  - **Reduced Motion:** `reduced_motion = true` collapses all animation durations to `0 ms` immediately.
