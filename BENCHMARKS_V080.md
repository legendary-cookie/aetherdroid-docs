# AetherDroid v0.8.0 — Performance, Latency, Footprint & Physical Hardware Benchmarks

**Date:** 2026-12-28  
**Primary Workstation:** AMD Ryzen 7 9700X (8C/16T) · AMD Radeon RX 9070 XT 16 GB · 32 GB DDR5 · Windows 11  
**Secondary Physical Lab Hosts:**
- **Gigabyte G5 KD** (`sakzh@100.99.141.92`): Intel Core i5-11400H · 16 GB RAM · NVIDIA RTX 3060 Laptop GPU · Windows 11
- **Samsung Galaxy S22 Ultra** (`SM-S908E`, `R5CT43RHBYV`): Android 14 · AetherLink v0.8.0 APK installed via USB ADB
- **ASUS TP3407S** (`LAPTOP-9O8VU7J2`): Intel Core Ultra 7 258V · 32 GB RAM · Intel Arc 140V · Windows 11 *(portable SSH session closed during v0.8.0; previously clean-room verified in v0.6.0)*

All numbers below are directly measured from live release binaries and physical hardware on 2026-12-27/28. Unmeasured or externally blocked items are marked explicitly.

---

## 1. Native Desktop & Daemon Footprint (Release Build)

| Metric | Target | v0.7.0 | **v0.8.0 Measured** | Status |
|---|---:|---:|---:|:---:|
| `AetherDroid.exe` binary size | Lightweight | ~8.1 MB | **8.08 MB** | Pass |
| `aetherdroidd.exe` binary size | Lightweight | ~5.8 MB | **5.84 MB** | Pass |
| `aetherdroid-cli.exe` binary size | Lightweight | ~3.8 MB | **3.84 MB** | Pass |
| `AetherDroid-Setup.exe` binary size | Lightweight | ~0.9 MB | **0.92 MB** | Pass |
| **Total native binaries** | Minimal | ~18.7 MB | **18.68 MB** | Pass |
| Desktop UI startup (dark) | `< 2,000 ms` | ~200 ms | **171.4 ms** | Pass (**11.7×** better) |
| Desktop UI startup (light) | `< 2,000 ms` | ~200 ms | **224.0 ms** | Pass (**8.9×** better) |
| Desktop UI idle RAM | `< 100–150 MB` | ~105 MB | **93.7 MB** | Pass |
| Daemon idle RAM (`aetherdroidd.exe`) | `< 30 MB` | ~12 MB | **11.2 MB** | Pass (**2.7×** better) |
| Portable distribution ZIP (incl. `AetherHome.apk`) | Compact | — | **23.86 MB** | Pass |

---

## 2. Remote Latency & Hardware Streaming Breakthroughs

Root-cause diagnosis of the v0.7.0 `822 ms` remote latency revealed four compounding bottlenecks:
1. Cold `detect_hw_encoder()` synchronously blocked `/api/v1/ping` (~820 ms).
2. `h264_amf` defaulted to `-async_depth 16` (533 ms encoder queue at 30 FPS).
3. Desktop capture used software `gdigrab` instead of GPU-backed DXGI Desktop Duplication (`ddagrab`).
4. Desktop remote mouse/keyboard input spawned a fresh `powershell.exe` process per click (~500 ms).

| Subsystem | v0.7.0 Baseline | **v0.8.0 Measured** | Improvement |
|---|---:|---:|---:|
| Daemon `/api/v1/ping` median RTT | `822.0 ms` | **0.54 – 0.85 ms** (`0.50 ms` min) | **967× – 1,522× faster** |
| Remote desktop input dispatch (Win32 `user32.dll` FFI + cached monitors) | `~500 ms` (PowerShell per click) | **0.79 ms** median (`0.60 ms` min) | **633× faster** |
| Remote desktop H.264 first Annex-B IDR byte (`ddagrab` + `h264_amf -usage ultralowlatency -latency 1 -async_depth 1 -bf 0`) | `2,449 ms` | **198.3 ms** | **12.3× faster** |
| Display transport (`emulator.exe` gRPC `ImageTransport::MMAP`) | Inline gRPC RGBA copy | **Shared-memory MMAP RGBA** (`1280×720` = exact `3,686,400` bytes; atomic `Relaxed` reads) | Zero protobuf frame copy |

---

## 3. Android 15 Google Play Gaming Edition Live Runtime

Tested on disposable `Gaming-15-Play` instance (`google-play-15-tablet`, `system-images;android-35;google_apis_playstore_tablet;x86_64`):

| Check | Measured Result |
|---|---|
| Android Release / API | Android 15 (API 35) |
| Guest ABI List (`ro.product.cpu.abilist`) | `x86_64,arm64-v8a` |
| ARM64 Native Bridge (`ro.dalvik.vm.native.bridge`) | `libndk_translation.so` |
| Google Play Packages Present | `com.android.vending` (`Phonesky.apk`), `com.google.android.gms` (`PrebuiltGmsCore.apk`), `com.google.android.gsf` (`GoogleServicesFramework.apk`) |
| Google Play Store Launch | Launched live & rendered full tablet UI (`v8_google_play_store_live.png`); user sign-in left for user credentials |
| Cold boot time (Play Store tablet image) | `47.49 s` |
| Warm boot time | `49.71 s` |
| 30-App Real Compatibility Suite | **28 / 30 PASS (93.3%)** — see [COMPATIBILITY_V080.md](COMPATIBILITY_V080.md) |
| ARM64-Only Native Execution (`libndk_translation`) | **3 / 3 PASS (100%)** (`Godot4-Vulkan-3D.apk` 414.3 MB PSS, `OsmAnd-Maps-GLES.apk` 465.4 MB PSS, `MuPDF-Native.apk` 19.8 MB PSS) |

---

## 4. Installed Competitor Disk Footprint Comparison (Same Workstation)

Measured directly on the primary Windows 11 workstation (2026-12-27):

| Product | Installed Program Footprint | Notes |
|---|---:|---|
| **MuMuPlayer (installed)** | **7,188.8 MB** (~7.02 GB) | Includes bundled VMM, Android images, Qt/CEF runtime |
| **LDPlayer 14 (installed)** | **5,001.2 MB** (~4.88 GB) | Includes VirtualBox-derived VMM, Android image, UI |
| **AetherDroid v0.8.0 (native core)** | **18.68 MB** binaries (`23.86 MB` portable ZIP incl. `AetherHome.apk`) | Pure Rust native UI + daemon + CLI + Setup; zero Chromium/Electron/WebView2; shared official AOSP SDK + Google Play system image stored separately (~2.1 GB per installed Android image) |

---

## 5. Multi-Machine Physical Lab Verification

| Machine | Connection / Role | v0.8.0 Verification Result |
|---|---|---|
| **Primary Workstation** (Ryzen 7 9700X + RX 9070 XT) | Local host | Full build, 46/46 Rust tests, live Android 15 Play Store Gaming Edition, 30-app suite, `ddagrab` + `h264_amf`, live native UI |
| **Gigabyte G5 KD** (i5-11400H + RTX 3060) | Tailscale SSH (`sakzh@100.99.141.92`) | Tailscale RTT **`3.5 ms`**; executed `aetherdroid-cli.exe doctor` live (`whpx.hypervisor_present=true`, `extended_vm_exits_bits=32767`); temp binary cleaned up |
| **Samsung Galaxy S22 Ultra** (`SM-S908E`, Android 14) | USB ADB (`R5CT43RHBYV`) | Built `dist/AetherLink-0.8.0.apk` (15.33 MB, 6/6 JVM tests passing) and installed cleanly (`adb install -r` → `Success`). Live on-screen UI screenshots blocked by device lockscreen (`showing=true`). |
| **ASUS TP3407S** (Core Ultra 7 258V + Arc 140V) | Tailscale portable SSH (`100.111.133.91:2222`) | Portable SSH session closed by user during v0.8.0 (`Connection timed out`); clean-room compatibility verified in v0.6.0. |

---

## 6. Security & Independent Cross-Family Review

| Gate | Tool / Reviewer | Result |
|---|---|---|
| Rust formatting | `cargo fmt --all -- --check` | **PASS** (0 diffs) |
| Rust lint | `cargo clippy --workspace --all-targets -- -D warnings` | **PASS** (0 warnings) |
| Rust unit & integration tests | `cargo test --workspace` | **PASS** (**46 / 46** across 13 crates) |
| Android unit tests (`AetherLink`) | `gradlew testDebugUnitTest` | **PASS** (**6 / 6**) |
| Secret scan | `gitleaks git` + `gitleaks dir` | **PASS** (0 secrets across 17 commits + working tree) |
| Dependency vulnerability scan | `trivy fs` (HIGH/CRITICAL) | **PASS** (**0 CRITICAL, 0 HIGH** after upgrading `zip` 2.6.1 → `9.10.1`) |
| Independent cross-family review | OpenAI Codex (`gpt-6.3-astra`) | **0 P0s**; 4 P1s found and **all 4 remediated & regression-tested** (image uninstall RBAC + in-use 409 check, sound `AtomicU8` MMAP reads, bounded FIFO `SyncSender` input queue, Fluent checkbox layout + badge/button contrast + Win32 `SetCursorPos` check) |
