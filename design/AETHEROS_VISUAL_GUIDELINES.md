# AetherOS & Aether Home — Android 16 Guest Visual Guidelines

> **Target Experience:** Modern Android 16 Tablet (inspired by Google Pixel Tablet, Samsung One UI 7, Launcher3, and Lawnchair — zero kiosk tiles, zero oversized category placeholders, zero outdated AOSP phone defaults).  
> **Implementation Scope:** `aether-home/` (Native Kotlin + Jetpack Compose launcher with `Launcher3` fallback preserved) + SystemUI/Settings coordination guidelines for Agent 1 (`aether-os/`).

---

## 1. Visual Identity & Original Wallpaper Suite

AetherOS 16 ships with **four original, high-resolution (16:9) atmospheric wallpapers** designed specifically for landscape tablet legibility (calm negative space in the upper-left and center for clock and app icons):

| Wallpaper | ID | Mode | Aesthetic Character | Asset Path |
|---|---|---|---|---|
| **Aether Horizon** *(Default)* | `horizon` | Dark | Sculptural smoked-glass silk ribbons on obsidian slate with cool Aether Blue rim light | `drawable-nodpi/wallpaper_aether_horizon.jpg` |
| **Aether Glacier** | `glacier` | Light | Luminous mist-white with translucent frosted ice-blue glass architectural folds | `drawable-nodpi/wallpaper_aether_glacier.jpg` |
| **Aether Obsidian** | `obsidian` | Dark | Quiet luxury matte dark titanium geometric curves with a single silver light edge | `drawable-nodpi/wallpaper_aether_obsidian.jpg` |
| **Aether Dusk** | `dusk` | Dark | Serene twilight slate-indigo horizon with subtle warm mist glow along the lower edge | `drawable-nodpi/wallpaper_aether_dusk.jpg` |

All four wallpapers adapt text legibility automatically (dark scrim/text on `Glacier`, crisp luminous white with subtle 2dp drop shadow on dark wallpapers).

---

## 2. Adaptive Iconography & System App Audit

### 2.1 Unified Adaptive Icon Masking
- Earlier Aether Home builds displayed raw unmasked circles next to rounded squares (`v8_aether_home_play_obsidian.png`).
- **Rule:** Every app icon on the workspace grid, inside folders, in the dock, and in the App Drawer is rendered inside a unified user-selectable adaptive shape (`Squircle 26%` default, `Circle`, or `Rounded Square 20%`) with subtle elevation shadow and consistent optical padding so Play Store, Chrome, Files, Settings, and third-party games align visually.
- Custom icon packs (`appfilter.xml` / Nova / ADW format, coordinated with Agent 2's `IconPackParser`) remain supported cleanly.

### 2.2 Outdated System App Icon & Clutter Audit
- **Never delete essential Android system packages.**
- Group telephony, messaging, contacts, SIM toolkit, and legacy AOSP utilities (`Dialer`, `Messaging`, `Contacts`, `SIM Toolkit`, `WebView Shell`, `Downloads`) cleanly into an optional **`System Tools`** translucent folder (with a one-tap `"Show hidden system tools"` toggle in Home Settings).
- Keep primary tablet/gaming apps (`Settings`, `Browser`, `Files`, `Gallery`, user-installed games, and `Play Store` when present on SDK Compatibility images) prominent on Page 1 and the floating dock.
- **Zero proprietary Google apps modified.**

---

## 3. Tablet Home Screen Layout (Landscape & Portrait Responsive)

### 3.1 Landscape Layout (`1280×720`, `1920×1080`, `2560×1440`)
1. **Top Glance & Utility Strip:**
   - **Left:** Refined lightweight clock (`38sp`, tight `-1sp` tracking) + crisp date line (`Mon, 28 Dec`) + optional compact Quick Status / Weather-free Device Glance pill (`AetherOS 16 · Games ready` — honest local info only, no fabricated weather!).
   - **Right:** Frosted borderless `Search apps` pill (`surfaceGlass`, zero harsh 1dp outline) + compact `Home settings` tune button.
2. **Main Multi-Page Workspace (`HorizontalPager`):**
   - Responsive `6 × 3` (default), `5 × 3`, or `7 × 4` grid with balanced margins (`36dp` horizontal, `16dp` vertical).
   - Optional compact **Quick Games / Recent Apps widget** card on Page 1 (toggleable in Home Settings) so the workspace feels like a purposeful modern tablet rather than empty space.
   - Translucent `2 × 2` animated **Folders** (`System Tools` + user folders) that expand into a centered frosted modal sheet with clean app grid and rename capability.
   - Subtle centered page indicator dots when multiple pages exist.
3. **Floating Translucent Tablet Dock (Bottom Center):**
   - Frosted pill (`22dp` corner radius, soft translucent fill without stark harsh border) hosting up to **5 pinned favorites** (`Play Store` if installed, `Browser`, `Files`, `Gallery`, `Settings`) + quiet `1dp` vertical divider + **All Apps** drawer button.
   - Properly padded above the Android gesture navigation pill (`navigationBarsPadding()`).

### 3.2 Portrait Layout (`720×1280`, `1080×1920`)
- Automatically adapts grid columns to `4 × 5` (`5 × 5` dense), tightens horizontal padding to `20dp`, centers clock cleanly, and constrains dock to 4 favorites + App Drawer so nothing crowds or clips.

### 3.3 Interactions & Fallbacks
- **Swipe Up Anywhere:** Opens full searchable **App Drawer** with `All` / `Games` / `Recent` segmented filter pills, instant fuzzy search, and keyboard-ready focus.
- **Long-Press App Icon:** Clean floating context menu (`App info`, `Pin / Unpin dock`, `Move left`, `Move right`, `Add to / Remove from System folder`, `Uninstall` for user apps).
- **Long-Press Wallpaper:** Opens **Customize Home** sheet (Wallpaper switcher with live thumbnails, Icon Shape, Grid Density, Icon Size, Quick Widget toggle, Show System Tools toggle, and `"Switch to AOSP Launcher3"` shortcut).
- **Launcher3 Fallback Preserved:** `aether-home` never disables or removes stock `Launcher3`; users can switch default Home apps freely in Android Settings.

---

## 4. Deeper AetherOS Coordination Notes for Agent 1 (`aether-os/`)

While `aether-home/` delivers the complete launcher experience independently, deeper guest OS polish should be coordinated with Agent 1 on `aether-os/products/aether_x86_64.mk`:
1. **Default System Wallpaper Overlay:** Bundle `wallpaper_aether_horizon.jpg` as `default_wallpaper` in the `aether-os` framework overlay so Lock Screen, Recent Apps backdrop, and `Launcher3` fallback share the exact AetherOS identity.
2. **Gesture Navigation Default:** Set `config_navBarInteractionMode = 2` (edge-to-edge gesture pill) as default in `aether_x86_64` overlay so guest apps get maximum canvas and never conflict with desktop toolbars.
3. **SystemUI Accent & Dark Theme Default:** Enable dark mode by default (`ui_night_mode = 2`) with Material You seed color `#2E9BFF` (`Aether Blue`) so Quick Settings, Volume HUD, and Android Settings match AetherDroid Desktop seamlessly.
4. **System App Icon Overlay (Optional RRO):** Apply clean adaptive icons via Runtime Resource Overlay (RRO) for stock AOSP `Files`, `Clock`, `Calculator`, and `Settings` without modifying upstream system app logic.
