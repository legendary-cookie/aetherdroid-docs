# CHANGELOG.md

## [0.8.0] — Native Fluent Component System, Google Play Gaming Edition, MMAP Display & Low-Latency Streaming
### Added & Verified
- **Native Rust Fluent Component System & QA Showcase (`crates/aetherdroid-gui`):** Built custom Windows 11 Fluent components using native `SegUIVar.ttf`, `seguisb.ttf`, `CascadiaMono.ttf`, and 11 custom 1.5 px vector icons (`--component-showcase`). Replaced boxed layouts and default egui controls with single-hairline frameless chrome, flat MuMuPlayer-inspired device rows, 3-edition Create Device wizard with download size & inline Download, 9-category Windows 11 Settings, and live-preview Arrange Windows modal. Measured **171.4 ms startup**, **93.7 MB idle GUI RAM**, **11.2 MB daemon idle RAM**, and **18.68 MB total native binaries**.
- **Google Play Gaming Edition & Android Image Manager:** Added Gaming (`google_apis_playstore_tablet` / `google_apis_playstore`), Lite (`default`), and Developer (`google_apis`) editions with UI Download + Uninstall (enforcing `HostAdmin`-only RBAC + HTTP 409 in-use protection). Verified live Android 15 `Gaming-15-Play` with genuine `com.android.vending`, `com.google.android.gms`, `com.google.android.gsf`, `libndk_translation.so`, and live Google Play Store UI rendering.
- **AetherOS Home Upgrade (`aether-home/`):** Added 3 original 1920×1080 wallpapers (`Obsidian`, `Alpine`, `Studio`) + `Daylight Mist` light mode, legacy clutter hiding with persistent toggle, prominent Play Store dock placement, and `docs/AETHEROS_CUSTOM_AOSP_EVALUATION.md`.
- **MMAP Display, `ddagrab` + `h264_amf`, and Win32 FFI Input:** Implemented `ImageTransport::MMAP` with sound `AtomicU8` reads (`1280×720` = exact `3,686,400` bytes). Reduced `/api/v1/ping` from **`822 ms` → `0.54–0.85 ms`**, remote desktop input from **`~500 ms` → `0.79 ms`** via Win32 `user32.dll` FFI + cached monitors, and `ddagrab` + `h264_amf` first Annex-B IDR byte from **`2,449 ms` → `198.3 ms`**. Added bounded FIFO `SyncSender` input queue and focus-loss `release-inputs`.
- **AetherLink Android v0.8.0 (`aetherlink-android/`):** Borderless Material 3 surfaces, friendly quality labels, sculpted translucent gamepad overlay, minimal Remote Desktop pill; 6/6 JVM tests pass; installed on physical Samsung Galaxy S22 Ultra via USB ADB.
- **30-App Real ARM64 & Gaming Compatibility Suite (`COMPATIBILITY_V080.md`):** **28 / 30 PASS (93.3%)** on live Android 15 Play Store Gaming Edition, including **3 / 3 ARM64-only native apps (100%)** executing via `libndk_translation`.
- **Security & Cross-Family Review:** Upgraded `zip` to `9.10.1` (**0 Trivy CRITICAL/HIGH CVEs**, **0 gitleaks findings**, **46/46 Rust tests**, **0 clippy warnings**). Completed independent Codex (`gpt-6.3-astra`) review and remediated all 4 P1 findings.

## [0.7.0] — gRPC EmulatorController Low-Latency Input & Native Display Transport
## [0.6.0] — Native Window Chrome Refinement, Aether Home Redesign & Multi-Machine Lab
## [0.5.0] — Pure-Rust Native Desktop Application (`eframe`/`egui`) & Independent Emulator Windows

## [0.4.0] — Multi-Instance Scaling, Vulkan 1.3 Proof, Full Desktop Gate, Installer & GitHub Ecosystem
### Added & Verified
- **1 → 2 → 3 Simultaneous Android 14 Scaling & Memory Anatomy:** Booted 3 concurrent Android 14 VMs (`38.5s / 36.1s / 35.4s`) with separated Daemon RSS (`24.73 MB`), VM RSS (`9.70 GB` total), VM Commit Charge, and Guest `/proc/meminfo` (`1,723 / 2,475 MB`). Added `SchedulingGoal` (`MaxPerformance` / `Balanced` / `MaxDensity`).
- **Physical Vulkan 1.3.0 Verification (`GET /api/v1/instances/{id}/vulkan`):** Proved via `cmd gpu vkjson` that live Android 14 runs Vulkan 1.3.0 (`4206592`) directly on physical **`AMD Radeon RX 9070 XT`** (`vendor_id=0x1002`).
- **Multi-Instance Synchronization (`/api/v1/instances/sync/touch`, `/sync/key`):** Verified live `3/3` simultaneous touch and key broadcast across 3 running Android 14 VMs.
- **Full Windows Desktop Mode Gate (`/api/v1/link/desktop/info`):** Verified `403 Forbidden` by default and `200 OK` only when explicitly authorized by host owner.
- **20-APK Compatibility Collection:** Expanded `test-apks/` to 20 verified open-source APKs (including `AetherLink-debug.apk`, `PixelWheels`, `KeePassDX`, `LibreTube`, `FossifyGallery`, `MaterialFiles`, `Markor`, `FossifyNotes`, `K9Mail`, `NewPipe`, `HeliBoard`, `Unciv`, `Termux`, `AnkiDroid`, `VLC`, `DuckDuckGo`, `ShatteredPixelDungeon`, `2048`, `SimpleCalculator`, `F-Droid`) with `FLAG_SECURE` handling.
- **Windows User-Level Installer (`packaging/install_aetherdroid.ps1`):** Zero-UAC install, Start Menu shortcut, optional runtime bootstrapper, repair, and clean uninstall.
- **GitHub Ecosystem Repositories:** Published `aetherdroid`, `aetherlink-android`, and `aetherdroid-docs`.

## [0.3.0] — System Audit, 10-APK Suite, Compiled AetherLink APK & Bootstrapper
## [0.2.0] — Live Android 14 Runtime, 22-Screen UI & AetherLink Foundation
## [0.1.0] — Initial WHPX-Native Modular Rust Workspace
