# AetherLink Android — Mobile Product & Remote Gaming Design Specifications

> **Target Quality:** Visually competitive with **OSLink**, **MuMuPlayer Mobile**, **Moonlight**, and **Steam Link**.  
> **Technology:** 100% Native Kotlin + Jetpack Compose (Material 3) in `legendary-cookie/aetherlink-android`.  
> **Honesty Rule:** Never display fabricated gameplay frames as live remote streams; hide internal encoder jargon (`h264_amf`, `MediaCodec`) from consumer Home screens while keeping full diagnostics available inside Settings.

---

## 1. Visual Overhaul vs Earlier Builds (`v0.6.0` – `v0.8.0`)

1. **Zero Boxy Outlined Container Spam:** Replace repetitive `1dp` bordered black boxes with smooth Material 3 tonal hierarchy (`#101319` canvas → `#181C24` elevated cards → `#222834` interactive pills in Dark; `#F4F6F9` → `#FFFFFF` → `#E9EEF5` in Light).
2. **Zero Technical Jargon on Home:** Replace `H.264 HW · h264_amf` with consumer-clear connection metadata (`HD · 60 FPS · 12 ms`). Keep encoder, decoder recovery, and bitrate details in `Settings -> Streaming Diagnostics`.
3. **Non-Overlapping Live Badges:** Place `LIVE` dot pill cleanly in the bottom-left scrim of the 16:9 preview thumbnail (never covering the Android guest's top-left clock).
4. **Full Safe-Area & Cutout Protection:** Apply `statusBarsPadding()`, `navigationBarsPadding()`, and `displayCutoutPadding()` everywhere, especially in landscape remote gaming so `SELECT`/`START`, sticks, and shoulder triggers never collide with Android navigation bars or punch-hole cameras.

---

## 2. Information Architecture & Screen Specifications

### 2.1 Onboarding & Host Pairing (First-Run / Unpaired State)
- Clean, calm 3-step cardless flow when `token.isBlank()`:
  1. **Welcome Hero:** AetherLink vector bridge emblem, concise headline (`Play your PC Android instances anywhere`), 1-sentence plain description.
  2. **Connect to Host:** Host address field (LAN / Tailscale / USB), 6-digit pairing code input (large segmented-feel monospace entry), and single primary `Connect host` CTA.
  3. **Quick Help Tip:** `"Open AetherDroid Desktop → Remote → Generate pairing code"`.

### 2.2 Home Tab (`Home`)
- **Top Header:** AetherLink brand icon + `AetherLink`, right-side quick `Notifications` bell (with unread dot), `Theme` toggle, and `+ Pair host` icon.
- **Connected Computer Card (Compact Hero):** PC icon tile, `Gaming PC`, green status dot + `Online · 12 ms · 2 running`, and sleek tonal `Desktop` pill button to launch full Windows Remote Desktop.
- **Quick Resume (When >=1 Instance Running):** Elevated 16:9 live thumbnail preview card with soft gradient scrim, clean bottom-left `LIVE` pill, device name, `Android 16 · 1280×720`, and crisp circular `Play` button.
- **Your Android Instances:** Clean tonal list without heavy borders (shows 1-instance expanded view cleanly when user only has 1 device, or compact rows when multiple exist) with instant `Start` / `Play` / `Stop` actions.
- **Computers & Shared Devices Section:** Clean compact rows showing paired hosts and opt-in `Device Sharing` status (scoped role badge: `Owner` / `Controller` / `View-only`).

### 2.3 Multi-Instance Monitoring Tab (`Devices`)
- **Top Controls:** `Devices` heading + `Gaming PC · 2/4 running`, quick column layout toggle (`1×` / `2×` / `3×` grid), thumbnail refresh interval pill (`5s` / `10s` / `30s` / `Off`), and `Batch` sheet icon.
- **Filter Strip:** Clean tonal pills (`All`, `Running`, `Stopped`) — zero harsh borders.
- **Responsive Grid:**
  - **1-Column (`1×`):** Large crisp live preview card ideal for single-instance focus.
  - **2-Column (`2×`, Default):** OSLink-style live AFK monitoring cards with 16:9 preview, clean status dot, name, and 1-tap connect.
  - **3-Column (`3×`):** High-density farm monitor for 6–12 instances on large displays like Galaxy S22 Ultra.
- **Batch Management Bottom Sheet:** Start all stopped, Restart running (with stagger interval), Stop all running.

### 2.4 Immersive Landscape Remote Gaming (`ImmersiveAndroidStreamScreen`)
- **Orientation & Aspect Ratio:** Automatic sensor-landscape lock for landscape instances (portrait for phone instances), full `displayCutoutPadding()` + `navigationBarsPadding()` safe margins, and live **`Fit` / `Fill` / `Zoom`** mode switcher.
- **Auto-Hiding Floating Session Toolbar:**
  - Slim frosted translucent pill at top center (`720p · 60 FPS · 12 ms` | `Input Mode` | `Edit Layout` | `Fit/Fill/Zoom` | `Exit`).
  - Automatically fades into a whisper-small top-center pull tab after **3 seconds** of active gameplay so it never obscures game titles or HUDs!
- **All 6 Input Modes:**
  1. `Direct Touch` (1:1 low-latency touch pass-through)
  2. `Virtual Controller` (sculpted overlay below)
  3. `Touchpad` (relative mouse cursor + tap-to-click)
  4. `Keyboard & Mouse` (floating soft-keyboard + pointer mode)
  5. `External Controller` (auto-detected Bluetooth/USB Xbox/PS/Switch gamepads; hides virtual controls automatically)
  6. `View-Only` (accidental-tap-proof AFK spectator mode)
- **Professionally Refined Virtual Controller:**
  - **Left Analog Stick:** Sculpted `112dp` translucent circular base with directional accent rim and smooth floating thumb puck.
  - **Right Analog Stick:** Camera/aim stick on lower-right (toggleable per preset — shown in FPS/ARPG, hidden in simple MOBA layouts).
  - **8-Way Sculpted D-Pad:** Precision directional cross pad positioned ergonomically above/beside the left stick.
  - **ABXY Diamond Cluster:** Ergonomic `50dp` translucent buttons with subtle color-coded inner rim (`A` emerald, `B` rose, `X` blue, `Y` amber) for instant peripheral recognition.
  - **Shoulder & Trigger Pills:** Sculpted `L1`/`L2` (top-left) and `R1`/`R2` (top-right) inset safely inside display cutouts.
  - **Center Meta Controls (`View` / `Menu`):** Positioned cleanly above the bottom gesture safe zone (minimum `28dp` clearance above system gesture pill — zero collision!).
- **Dedicated Controller Layout Editor:**
  - Toggle `Edit Layout` from session toolbar: highlights every control with drag handles; supports dragging any control to reposition, global **Scale slider (`0.75x–1.35x`)**, **Transparency slider (`15%–90%`)**, **Per-Game Presets (`Default`, `Action RPG`, `FPS Dual-Stick`, `MOBA`)**, `Reset`, and persistent `Save` per instance/game.

### 2.5 Separate Windows Remote Desktop Interface (`ImmersiveDesktopStreamScreen`)
- Purpose-built desktop controls completely distinct from mobile gaming:
  - Auto-hiding top bar with **Monitor Switcher**, **Fit / Fill / Zoom**, **Touchpad vs Direct Tap**, **Soft Keyboard**, **Special Keys (`Win`, `Alt+Tab`, `Esc`, `Ctrl+Alt+Del`)**, **Clipboard Sync**, and **Disconnect**.
  - Compact translucent bottom-right mouse action dock (`Left Click`, `Right Click`, `Scroll ↑/↓`) when in Touchpad mode.

### 2.6 Sessions, Notifications, Device Sharing & Settings
- **Sessions Tab:** Active stream quick-resume, recent sessions list, quick launch to Remote Desktop or any running Android instance.
- **Notifications Sheet:** Clean timestamped connection/instance alerts (`Gaming-Main started`, `Host reconnected`, `Low battery on host`).
- **Device Sharing Sheet:** Manage paired controller/viewer permissions and show read-only sharing invite status (coordinated with daemon RBAC).
- **Settings Tab:** Appearance (`Dark` / `Light` / `Follow System`), Default Stream Quality (`540p30` / `720p30` / `720p60` / `1080p60`), Controller Deadzone & Haptic Feedback, Host Connection & Pairing, and expandable `Streaming Diagnostics` (where technical codec/RTT/recovery stats live cleanly out of consumers' way).
