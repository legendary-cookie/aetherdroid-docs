# AetherDroid v0.6.0 — Performance, Resource & Release Verification Benchmarks

**Date:** 2026-12-28  
**Primary Platform:** AMD Ryzen 7 9700X · AMD Radeon RX 9070 XT 16 GB · 32 GB DDR5 · Windows 11  
**Architecture:** 100% Pure-Rust Native Desktop (`eframe`/`egui 0.31`, zero WebView2/Electron/Chromium) + Rust Daemon (`aetherdroidd`) + WHPX/AOSP Android 14 Runtime + Native Kotlin/Compose `Aether Home` & `AetherLink`

---

## 1. Engineering Target Scorecard (All Measured Live on v0.6.0 Release Binaries)

| Metric | Engineering Target | Measured v0.6.0 Result | Status |
|---|---|---|---|
| **Desktop UI Idle RAM (`AetherDroid.exe`)** | Under 100–150 MB | **`90.4 MB`** (Dark) / **`96.6 MB`** (Light) | **PASSED** (Below 100 MB!) |
| **Desktop UI with Live H.264 Emulator Window** | Under 150 MB | **`116.8 MB`** | **PASSED** |
| **Desktop UI Startup Time** | Under 2,000 ms | **`784 ms` cold · `232–344 ms` warm** | **PASSED** (~6× faster) |
| **Daemon Idle RAM (`aetherdroidd.exe`)** | Under 30 MB | **`12.4 MB`** | **PASSED** (<42% of budget) |
| **Android 14 Cold Boot (`Gaming-Main`)** | Under 25 s | **`19.07 s`** (to `sys.boot_completed=1`) | **PASSED** |
| **Desktop Binary Footprint (`AetherDroid.exe`)** | Compact native | **`7.27 MB`** | **PASSED** |
| **Daemon Binary Footprint (`aetherdroidd.exe`)** | Compact native | **`4.87 MB`** | **PASSED** |
| **Installer Footprint (`AetherDroid-Setup.exe`)** | Native Windows | **`1.05 MB`** (Install/Verify/Repair/Uninstall) | **PASSED** |
| **Android Gaming Remote Stream (S22 Ultra)** | Stable 60 FPS | **`720p · 61 FPS · 11 ms RTT` (`Fit`, 0% crop)** | **PASSED** |
| **Windows Remote Desktop Stream (S22 Ultra)** | 720p30+ HW | **`h264_amf · 31 FPS`** (`RX 9070 XT`) | **PASSED** |
| **Advertising / Mandatory Accounts / Telemetry** | None | **Zero** (loopback-only API + bearer token) | **PASSED** |

---

## 2. Automated Quality & Test Suite Verification

- **`cargo fmt --all -- --check`**: **PASS**
- **`cargo clippy --workspace --all-targets -- -D warnings`**: **PASS (0 warnings across 14 Rust crates)**
- **`cargo test --workspace`**: **43 / 43 PASS**
  - `aetherdroid-link`: **11 tests** (6 Annex-B H.264 NAL parser tests + 5 RBAC/Full-Desktop-Mode/replay/revocation/adaptive tests)
  - `aetherdroid-input`: **5 tests** (keymap tap/swipe translation, radial analog deadzone unit-circle clamping, normalized bounds clamping, JSON round-trip)
  - `aetherdroid-gui`: **4 tests** (`ScaleMode` zero-crop Fit/Fill/Integer viewport math, portrait dimension swap, AFK headless flag, Device Settings restore defaults)
  - `aetherdroid-setup`: **4 tests** (install/SHA-256 verify/corrupt detection/repair/uninstall lifecycle, zip extraction, empty payload rejection, pre-install `SHA256SUMS.txt` verification, self-repair block, and uninstall path-traversal containment)
  - `aetherdroid-daemon`: **2 tests** (centralized HTTP RBAC `allowed_instances` isolation + Admin-only destructive gate + strict desktop input action allowlist)
  - `aetherdroid-core`: **3 tests** · `aetherdroid-governor`: **3 tests** · `aetherdroid-security`: **3 tests** · `aetherdroid-automation`: **2 tests** · `aetherdroid-storage`: **2 tests** (including recursive `avd/` userdata backup & restore) · `aetherdroid-whpx`: **2 tests** · `aetherdroid-backend`: **1 test** · `aetherdroid-renderer`: **1 test**
- **`aetherlink-android` Gradle JVM Unit Tests (`StreamMathTest`)**: **6 / 6 PASS** (zero-crop S22 Ultra 19.3:9 Fit math, Fill coverage, letterbox tap rejection, analog stick circular clamping & deadzone, zoomed/panned desktop inverse coordinate mapping, and HTTPS/loopback/Tailscale transport policy)
- **Total Automated Tests Passing**: **49 / 49 (100%)**
- **Secret Scan (`gitleaks git .`)**: **0 leaks across git history**

---

## 3. Independent Cross-Family Risk-Gate Review (Codex `gpt-6.3-astra`)

- **Visual Design Scores:** AetherDroid Desktop **`8.6/10`** (+1.0 vs v0.5.0) · Aether Home **`8.8/10`** (+0.5) · AetherLink **`8.5/10`** (+0.8) · Overall **`8.63/10`** — 0 visual blockers.
- **All 1 P0 + 6 P1 Findings Remediated in v0.6.0 Final Build:**
  1. **P0-01 (HTTP RBAC & Instance Isolation):** Centralized `check_link_device_http_auth` in `auth_middleware` enforcing `allowed_instances` on every `/api/v1/instances/{id}...` route, Admin-only destructive/management routes, and scoped `list_instances` filtering.
  2. **P1-01 (Remote Transport Security):** Enforced `StreamMath.isTransportAllowed` in `AetherLinkApi` permitting cleartext HTTP only for loopback (`127.0.0.1` / `localhost`) or Tailscale WireGuard (`100.64.0.0/10`), requiring HTTPS for all other hosts.
  3. **P1-02 (Live Stream Revocation):** Added continuous `is_still_authorized` callback to `stream_android_h264` and `stream_desktop_h264` so active capture subprocesses terminate immediately on token revocation or desktop disablement.
  4. **P1-03 (Remote Desktop Input Contract):** Aligned Android client & daemon protocol (`action: "keys"`, `hotkey`, `wheel_delta`) and strictly rejected unknown actions with `400 Bad Request` (zero silent fallback to left-click).
  5. **P1-04 (Zoomed Desktop Coordinate Transform):** Implemented `StreamMath.mapZoomedScreenToNorm` inverting `graphicsLayer` scale/pan and rejecting letterbox taps cleanly.
  6. **P1-05 (Recursive Backup Integrity):** Upgraded `StorageManager::export_instance_backup` to archive nested `avd/` userdata and `snapshots/` recursively (plus `restore_instance_backup`), executed via `tokio::task::spawn_blocking`.
  7. **P1-06 (Installer Pre-Install Integrity & Containment):** Added pre-install `SHA256SUMS.txt` verification, required core binaries check, self-repair directory block, and canonicalized path-containment check during uninstall.
