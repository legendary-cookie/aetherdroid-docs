# PROGRESS.md — AetherDroid v0.2.0 Engineering Log

## Current Validated State
- **12-Crate Rust Workspace:** `aetherdroid-core`, `aetherdroid-whpx`, `aetherdroid-storage`, `aetherdroid-governor`, `aetherdroid-security`, `aetherdroid-input`, `aetherdroid-automation`, `aetherdroid-backend` (with `AospWhpxBackend`), `aetherdroid-link`, `aetherdroid-daemon`, `aetherdroid-cli`, `aetherdroid-renderer`.
- **Real Live Android 14 (API 34) x86_64 Runtime:** Acquired official Google Platform-Tools `37.0.3`, Command-Line Tools `13114758`, AOSP Emulator `37.3.10.0` (`gfxstream` + WHPX), and Android 14 x86_64 system image (`runtime/android-sdk/`). Booted live (`43.94 s` first cold boot), verified hardware GPU acceleration on AMD Radeon RX 9070 XT, installed & launched 4 open-source APKs with 0 crashes, visually verified rendered screenshots.
- **22-Screen Desktop Interface:** Full high-density dark/light/custom-accent/compact desktop console in `ui/dist/index.html` wired to live daemon APIs.
- **AetherLink Ecosystem:** Rust host service (`crates/aetherdroid-link`) with RBAC, replay protection, pairing, revocation, adaptive streaming, and default-off Full Desktop Mode + native Kotlin/Jetpack Compose Android companion app (`aetherlink-android/`).
- **Honest Complete-System Footprint:** `3,035.56 MB` (AetherDroid + full Android 14 SDK/image) vs `6,892.74 MB` (MuMuPlayer 6.8.24.0) — **55.96% smaller**.
