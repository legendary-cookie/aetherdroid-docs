# IMPLEMENTATION_AUDIT.md — Honest Engineering Audit of AetherDroid v0.2.0

> **Purpose:** Priority 1 audit verifying actual code and runtime behavior against documented claims before building v0.3.0.

## 1. Virtualization & VM Ownership
- **Native Rust WHPX VMM (`crates/aetherdroid-whpx`):** Genuine direct FFI implementation against `WinHvPlatform.dll` (`WHvCreatePartition`, `WHvMapGpaRange`, `WHvRunVirtualProcessor`, COM1 `0x3F8` UART, `bzImage` header parser). **Scope boundary:** Currently executes real x86_64 guest payloads and serial I/O, NOT a full PCIe/VirtIO-GPU Android 14 VMM.
- **Full Android 14 Runtime (`crates/aetherdroid-backend` → `AospWhpxBackend`):** Independently orchestrates Google's open-source AOSP Android Emulator (`emulator.exe` / `qemu-system-x86_64.exe` v37.3.10.0) using **WHPX + `gfxstream`** with isolated per-instance AVD configs, read-only shared Android 14 system image, loopback ADB, and Win32 governor control.
- **Audit Action:** Keep both boundaries explicitly documented — never represent `aetherdroid-whpx` micro-VMM benchmarks as full Android OS boot benchmarks.

## 2. Graphics Acceleration Verification
- **Verified in v0.2.0:** `dumpsys SurfaceFlinger` confirmed `Android Emulator OpenGL ES Translator (AMD Radeon RX 9070 XT), OpenGL ES 3.1` and `ro.hardware.vulkan=ranchu`, and `Shattered Pixel Dungeon` (OpenGL ES) rendered cleanly.
- **Gaps Identified for v0.3.0:**
  - Need explicit GPU renderer + shader/frame-time verification on multiple 2D/3D/OpenGL/Vulkan apps (`dumpsys gfxinfo` frame-time percentiles: p50/p90/p95/p99 + janky frames).
  - Need live host GPU/CPU/RAM profiling separated by process (Daemon vs. Android VM vs. UI).

## 3. AetherLink Remote Ecosystem
- **Verified in v0.2.0:** Rust `aetherdroid-link` crate unit-tested & live-tested over REST API (6-digit pairing, RBAC, replay protection, revocation, adaptive quality, default-off Full Desktop Mode).
- **Gaps Identified for v0.3.0:**
  - `aetherlink-android/` Kotlin + Jetpack Compose project was authored but **not yet compiled into an APK or launched on Android 14**.
  - Missing remote endpoints for: keyboard injection (`POST /api/v1/instances/{id}/key`), clipboard sync (`POST /api/v1/instances/{id}/clipboard`), file push (`POST /api/v1/instances/{id}/files`), and instance restart (`POST /api/v1/instances/{id}/restart`).
  - Physical-phone testing over external/multi-subnet Wi-Fi cannot be executed autonomously without a user-connected physical phone (must be explicitly documented as an external hardware validation boundary, while LAN/loopback Android-guest-to-host testing IS executed live).

## 4. Desktop UI (22 Screens)
- **Verified in v0.2.0:** All 22 navigation targets exist with dark/light/custom-accent themes and compact density.
- **Gaps Identified for v0.3.0:**
  - Screens 17 (Plugins), 18 (Network), 19 (Advanced Settings), 20 (Security), and 22 (Updates) rendered static text rather than interactive API-backed controls.
  - **Fix in v0.3.0:** Wire real endpoints (`/api/v1/settings`, `/api/v1/plugins`, `/api/v1/audit`, `/api/v1/profiler`, `/api/v1/bootstrap/status`) so all 22 screens are genuinely interactive.

## 5. Distribution & Bootstrapper
- **Gap Identified in v0.2.0:** Portable zip (`3.12 MB`) did not include an integrated runtime bootstrapper to detect/download/verify Android SDK & system images with explicit size disclosure.
- **Fix in v0.3.0:** Add `aetherdroid bootstrap` CLI command + `packaging/bootstrap_runtime.ps1` with explicit download size/destination disclosure, SHA-256 verification, repair, and uninstall support.

## 6. Security Review Findings
- **Finding 1 (Medium):** `aetherdroid-daemon` used `CorsLayer::permissive()`. **Fix:** Restrict CORS to localhost origins (`127.0.0.1` / `localhost`) by default.
- **Finding 2 (Medium):** `aetherdroid-link` lacked per-client sliding-window rate limiting enforcement. **Fix:** Implement real sliding-window rate limiter in `AetherLinkService::authorize` and test it.
- **Finding 3 (Low):** `aetherdroid-core` / `aetherdroid-daemon` needed persistent runtime settings & audit log read endpoint. **Fix:** Implement `/api/v1/settings` and `/api/v1/audit`.
