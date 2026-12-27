# CHANGELOG.md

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
