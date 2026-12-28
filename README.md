# AetherDroid — Source-Built, Qt-Free Windows Android Gaming Emulator & Remote Ecosystem

**Version:** `v0.9.0`  
**Classification:** An independently maintained, source-built QEMU/AOSP-derived Android emulator distribution with an original pure-Rust host management stack, native Windows 11 Fluent desktop shell (`AetherDroid.exe`), and custom quad-buffered Win32 Shared Memory (`SHM v2`) display transport.

---

## Core Architecture (v0.9.0)

- **Source-Built, Qt-Free VM Runtime (`aether-runtime`):** Locally compiled headless Windows WHPX VM binary (`aether-vm-x86_64.exe` + `aether-qemu-img.exe` + `libgfxstream_backend.dll` + ANGLE/Vulkan, 357.5 MB staged, **0 `*Qt*.dll`**, **0 `Qt5`/`Qt6` PE imports**) built from 60 pinned source repositories with our WHPX Zen 4/5 AVX-512 XSAVE CPUID coherence fix (`760a32a`). No stock Google Qt window or toolbar ever spawns.
- **Source-Built Android 16 Guest (`AetherOS 16` + Open-Source Digitalis ARM64):** Locally built `aether_x86_64` AOSP 16 QPR2 system image (1,011 pinned repos, Linux 6.12.38, SELinux `Enforcing`, `virtio_balloon`, ANGLE-on-Vulkan GLES 3.2 + Vulkan 1.4, preinstalled `AetherHome`, zero GMS) with open-source **Digitalis ARM64** (`libberberis_arm64.so`) translation (`3,802 / 3,806` host tests passing; `28 / 32` real APKs passing including `6 / 6` games and `3 / 3` pure `arm64-v8a`-only apps).
- **Pure-Rust Native Desktop (`AetherDroid.exe` — 8.09 MB):** Native Windows 11 Fluent UI (`egui`/`eframe`, zero Electron, Chromium, WebView2, or Qt) with **127.7 ms** startup, **96.3 MB** idle RAM, and independent frameless emulator windows streaming live **60 FPS** directly from `aether-vm-x86_64.exe` over quad-buffered Win32 Named Shared Memory (**SHM v2**, `0.377 ms` median handoff, owner-only SDDL DACL, 128-bit CSPRNG launch nonce, atomic reader pinning + per-slot `pub_global_seq` + seqlock, producer PID binding).
- **Direct Persistent gRPC Input (`<1 ms` RTT):** Pure-Rust `tonic` HTTP/2 multi-touch, keyboard, mouse, wheel, and clipboard transport (`0.402 ms` key RTT on `AetherOS 16`; `0.985 ms` touch RTT and `11.51 ms` median input-to-observed-SHM-pixel-change in touch-scroll run `benchmarks/v090_shm_touch_latency.json`).
- **Process Isolation & Offline QCOW2 Snapshots:** Headless `aetherdroidd.exe` (6.07 MB, `25.4 MB` idle RAM) with pre-execution Windows Job Objects (`CREATE_SUSPENDED` → `AssignProcessToJobObject` → `ResumeThread` + verified termination), atomic console port pool (`5554..=5682`), cancellation-safe owned `LifecycleGuard`, verified offline AetherOS userdata cloning with registration rollback, crash-safe `aether-qemu-img.exe` QCOW2 snapshots + Win32 `ReplaceFileW` NTFS sparse restore with pre-launch interrupted-restore recovery, and explicit opt-in **`SDK Compatibility`** (`aosp_whpx`) for users who separately install official Google Play SDK images.
- **AetherLink Android Companion (`aetherlink-android`):** Native Kotlin / Jetpack Compose remote gaming & desktop companion (fail-closed by default, scoped RBAC, instant token revocation, hardware `h264_amf`/`h264_nvenc`/`h264_qsv` + `ddagrab`).
- **Zero Ring-0 Drivers · Zero Ads · Zero Mandatory Accounts · Zero Telemetry:** Uses Microsoft's **Windows Hypervisor Platform (`WinHvPlatform.dll`)** cleanly alongside Windows 11 VBS/HVCI, Secure Boot, and WSL2. *(Note: `crates/aetherdroid-whpx` is an experimental host WHPX capability prober + 16-bit real-mode research prototype, not an Android VMM.)*

---

## Ecosystem Repositories

| Repository | Purpose |
|---|---|
| `legendary-cookie/aetherdroid` | Pure-Rust desktop GUI (`AetherDroid.exe`), headless daemon (`aetherdroidd.exe`), CLI (`aetherdroid-cli.exe`), setup (`AetherDroid-Setup.exe`), 14 Rust crates, `AetherHome` |
| `legendary-cookie/aether-runtime` | Pinned 60-repo Windows VM manifest, Qt-free headless / WHPX XSAVE / SHM v2 patch series, reproducible VS 2026 build script |
| `legendary-cookie/aether-os` | `AetherOS 16` (`aether_x86_64`) AOSP product overlay, Digitalis ARM64 integration, fail-closed notice exporter & build script |
| `legendary-cookie/aether-os-manifest` | Pinned 1,011-repo AOSP 16 QPR2 + Digitalis ARM64 + Goldfish kernel repo manifest |
| `legendary-cookie/aetherlink-android` | Native Kotlin / Jetpack Compose Android remote companion (`AetherLink.apk`) |
| `legendary-cookie/aetherdroid-docs` | Architecture audits, benchmarks, compatibility matrices, and legal/licensing disclosures |

---

## Quick Start (Windows 10/11 x64)

```powershell
# 1. Verify WHPX, source-built aether-runtime, and staged AetherOS 16 image
.\aetherdroid-cli.exe doctor

# 2. Launch the native desktop application (auto-starts aetherdroidd.exe in background)
.\AetherDroid.exe

# 3. Optional: benchmark SHM v2 + gRPC input-to-display latency on a running instance
.\aetherdroid-cli.exe bench-latency <instance-id> --mode touch --trials 12
```

---

## Key Documentation & Licensing Disclosures

- [`ENGINE_OWNERSHIP_AUDIT.md`](ENGINE_OWNERSHIP_AUDIT.md) — Transparent component-by-component ownership & dependency matrix
- [`ENGINE_SELECTION.md`](ENGINE_SELECTION.md) — Multi-candidate VMM/runtime foundation evaluation
- [`SOURCE_MANIFEST.md`](SOURCE_MANIFEST.md) — Pinned SBOM across 60 runtime repos + 1,011 AOSP repos
- [`LEGAL_AND_LICENSING.md`](LEGAL_AND_LICENSING.md) — Open-source licenses & **pre-redistribution legal gates** (GPL-2.0-only/Apache-2.0 gRPC linking review & prebuilt `kernel-ranchu` corresponding source)
- [`BENCHMARKS_V090.md`](BENCHMARKS_V090.md) — Complete-system footprint, latency, GPU, QCOW2 restore, and 1×/2×/4× scaling benchmarks
- [`COMPATIBILITY_V090.md`](COMPATIBILITY_V090.md) — 32-APK compatibility & Digitalis ARM64 matrix (including honest failure reporting)
- [`ACCEPTANCE_V090.md`](ACCEPTANCE_V090.md) — 20-point v0.9.0 release acceptance checklist
