# AetherOS Custom AOSP 15/16 Image — Engineering Feasibility & Evaluation

**Status:** Experimental Research Track (Separate from Production v0.8.0 Runtime)  
**Date:** 2026-12-28

## 1. Strategic Decision (v0.8.0)

In v0.8.0, **AetherOS** is delivered cleanly on top of official Google/AOSP x86_64 system images via:
1. **Aether Home v0.8.0** (native Kotlin + Jetpack Compose tablet launcher with 1080p original editorial wallpapers, adaptive icons for legacy AOSP utilities, hidden telephony/search clutter with one-tap restore, prominent Google Play Store on Gaming Edition, and Stock Launcher fallback).
2. **Three Official Editions** via user-side SDK bootstrapper (`Gaming Edition` with Google Play Store + `libndk_translation`, `Lite Edition` minimal AOSP, and `Developer Edition` with Google APIs + ADB root).

Maintaining a full custom AOSP build is intentionally kept as an **isolated experimental track** until it demonstrably outperforms the official SDK + Aether Home hybrid on RAM, boot time, or graphics without sacrificing Google Play Store compatibility.

---

## 2. Subsystem Evaluation for a Future Custom AOSP 15/16 (`aether_x86_64`) Build

| Subsystem | Current v0.8.0 Hybrid Approach | Custom AOSP 15/16 Target (`aether_x86_64`) | Engineering Trade-Off |
|---|---|---|---|
| **SystemUI & Quick Settings** | Stock Android 15 Tablet SystemUI + Aether Home | Custom `SystemUI` RRO overlay (Aether color tokens, desktop taskbar, windowing toggle) | Low build risk via RRO; high visual polish, but requires AOSP signing keys. |
| **Settings App** | Stock Android 15 Settings | Stripped tablet `Settings` (remove SIM/Cellular/Emergency tabs, expose Aether Shared Folder & Resolution panels) | Medium effort; removes last mobile-phone remnants. |
| **Guest Services & Shared Folders** | ADB push/pull + gRPC `setClipboard` | Native **`virtio-fs`** (`virtiofsd`) host-to-guest shared folder mount at `/storage/emulated/0/AetherShared` + guest clipboard/audio daemon | Major UX win over ADB file copy; requires kernel `CONFIG_VIRTIO_FS=y` + SELinux policy. |
| **Graphics Integration** | AOSP `gfxstream` (Host Vulkan/GLES) + `ImageTransport::MMAP` | Direct `virtio-gpu` Venus (Vulkan) / `gfxstream` + Windows DXGI shared-texture handle into native `wgpu` viewport | Eliminates final CPU copy for 120 FPS 1440p local gaming. |
| **Memory Optimization** | CoW overlays + `am kill-all` / governor trim | `zram` tuned with LZ4 + `virtio-balloon` free-page reporting + stripped unused AOSP HALs (Telephony, NFC, Bluetooth, Radio) | Potential **30–40% guest RAM reduction** (target `<1.2 GB` RSS per Lite AFK instance). |
| **Open-Source ARM64 Translation** | Official Google `libndk_translation` (on Gaming & Developer Editions) | **AOSP Berberis** (`frameworks/libs/binary_translation`, Apache-2.0, merged in AOSP 15/16) | Clean-room open-source ARM64→x86_64 JIT; currently lower game compatibility than `libndk_translation`, requires continuous upstream tracking. |
| **Google Play & Play Integrity** | Official Google-signed `google_apis_playstore_tablet` image | **Blocker:** Custom AOSP builds cannot legally bundle Google Play Store / GMS without a Google MADA license | **Critical constraint:** Gaming Edition MUST stay on official user-downloaded Google Play SDK images. |

---

## 3. Reproducible Build Prerequisites (Linux / WSL2 / Cloud Builder)

- **Host Requirements:** Linux x86_64 (Ubuntu 24.04 LTS or Debian 12), 16+ cores, 64 GB RAM, 450 GB NVMe SSD.
- **Target Branch:** `android-15.0.0_r*` or `android-16.0.0_r*` (`lunch sdk_tablet_x86_64-trunk_staging-userdebug`).
- **Recommended First Milestone:** Build a custom **Lite Edition (`aether_lite_15_x86_64`)** stripping Telephony/IMS/NFC HALs + enabling `virtio-fs` + Berberis ARM64 translation, and benchmark its host RSS against official `aosp-15-x86_64` before considering any Gaming Edition changes.
