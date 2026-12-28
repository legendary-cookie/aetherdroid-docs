# AetherDroid Engine Ownership Audit (v0.8.0 Baseline → v0.9.0 Independent Runtime)

**Audit Date:** 2026-12-28  
**Current Revision:** `aetherdroid` v0.9.0 (`feat/independent-engine`) + `aether-runtime` + `aether-os` + `aether-os-manifest`  
**Defensible Classification:** **An independently maintained, source-built QEMU/AOSP-derived Android emulator distribution with an original pure-Rust host management stack, native Windows Fluent desktop shell, and custom quad-buffered Win32 Shared Memory (SHM v2) display transport.**

> **Honesty Principle:** We do **not** claim an original from-scratch hypervisor/VMM (our experimental `aetherdroid-whpx` crate remains a 16-bit COM1 research prototype), nor do we claim legal counsel clearance for public binary redistribution of upstream GPL-2.0-only + Apache-2.0 linked VM binaries (see [`LEGAL_AND_LICENSING.md §3`](LEGAL_AND_LICENSING.md)).

---

## 1. Before vs. After Architecture Comparison

| Dimension | v0.8.0 Baseline (`main`) | v0.9.0 Next-Generation (`feat/independent-engine`) |
|---|---|---|
| **Default VM Runtime Executable** | Google prebuilt `runtime/android-sdk/emulator/emulator.exe` (`37.3.10.0`, 1,077.7 MB) | **Source-built, Qt-free `aether-vm-x86_64.exe`** (`aether-runtime`, 357.5 MB staged; 0 `*Qt*.dll`, 0 `Qt5`/`Qt6` PE imports, compiled locally from 60 pinned source repos via VS 2026 + clang-cl 22) |
| **Stock Google Qt Window / Taskbar Icon** | Popped up Google's stock Qt window & toolbar when `headless=false` | **Eliminated.** `aether-vm-x86_64.exe` is compiled with `-DAETHER_HEADLESS_ONLY=ON` (`CONFIG_HEADLESS`); `AetherDroid.exe` owns 100% of desktop presentation natively. |
| **Local Display Transport** | `emulator.exe` → MMAP → daemon copy → HTTP loopback → GUI copy (plus 75 ms PNG fallback) | **Direct quad-buffered Win32 Named Shared Memory (`SHM v2`)** from `aether-vm-x86_64.exe` `gpu_frame` callback directly to `AetherDroid.exe` (atomic per-slot reader pinning + seqlock, owner-only DACL, unpredictable 128-bit launch nonce, sub-millisecond handoff). |
| **Default Android Guest OS** | Google prebuilt SDK images (`google_apis*`, closed `libndk_translation.so`) | **Source-built `AetherOS 16`** (`aether_x86_64`, AOSP 16 QPR2 from 1,011 pinned repos + open-source **Digitalis ARM64** Berberis translator + ANGLE-on-Vulkan + `virtio_balloon` + `AetherHome`, zero GMS). |
| **Google Play Store Compatibility** | Coupled to default backend | Explicitly separated into opt-in **`SDK Compatibility` (`aosp_whpx`)** backend for user-installed Google SDK images under the user's own SDK license. |
| **Disk Snapshots & Overlays** | Broken fallback to `AETHER_COW_V1` stub `overlay.qcow2` | **Source-built `aether-qemu-img.exe`** fail-closed offline QCOW2 `convert` + `check` + UUID manifest + transactional restore with canonical path containment & rollback swap. |
| **Process Isolation & Lifecycle** | Unbounded port clamp (`5682`), no Job Object, fixed 450 ms stop sleep | Windows **Job Object (`KILL_ON_JOB_CLOSE`)**, bounded graceful shutdown, atomic `5554..=5682` port allocator (rejects exhaustion), per-instance `LifecycleGuard`, child-exit liveness reconciliation. |

---

## 2. v0.9.0 Component-by-Component Ownership Matrix

| Subsystem | Source Location | Ownership Category | What AetherDroid Independently Owns | Upstream / External Foundation (Pinned & Attributed) |
|---|---|---|---|---|
| **VM Core & Hypervisor Integration (`aether-vm-x86_64.exe`)** | `aether-runtime` (`patches/`, `manifest/emulator.xml`, `scripts/build-aether-runtime.ps1`) | **Independently Maintained Source-Built Fork** | Qt-free Windows headless CMake/source patches, multi-instance Win32 wake-event fix, lock-held `GpuFrameBridge::copyRecordFrame()`, SHM v2 publisher with owner DACL + `atexit` teardown, fail-closed Qt/SHA-256 build gates. | Upstream AOSP `external/qemu` + `kuloPo/Kemu` WHPX/VirtIO/gfxstream commits (60 pinned repos, GPL-2.0-only + Apache-2.0). |
| **GPU Virtualization (`libgfxstream_backend.dll`, ANGLE, Vulkan)** | `aether-runtime` (`hardware/google/gfxstream`, `external/angle`) | **Source-Built Upstream** | Built locally from pinned revisions (`51c80e24`, `901e32aa`) with >2 GiB Vulkan heap support & verified RX 9070 XT / RTX 3060 hardware acceleration. | Google `gfxstream` (Apache-2.0) + ANGLE (BSD-3-Clause) + Mesa3D (MIT). |
| **Custom Android Guest (`AetherOS 16`)** | `aether-os` + `aether-os-manifest` (`default.xml`) | **Independently Configured Source-Built AOSP** | `aether_x86_64` product definition, ANGLE-on-Vulkan default, fail-closed notice exporter & staged build pipeline, integrated `AetherHome` *(note: staged `build.prop` currently inherits upstream `ro.berberis.flags=disable-ir-check` from `enable_arm64_to_x86_64.mk`)*. | AOSP 16 QPR2 (Apache-2.0) + Digitalis ARM64 Berberis (`ba7ff83197`, Apache-2.0) + `prebuilts/qemu-kernel` Linux 6.12.38 (`cac18308`, GPL-2.0-only — see `LEGAL_AND_LICENSING.md §3`). |
| **Direct Display Transport (`shm_fb.rs` + `gpu_frame.cpp`)** | `aetherdroid/crates/aetherdroid-core/src/shm_fb.rs`, `aether-runtime/scripts/apply-aether-patches.py` | **100% Independently Implemented** | Quad-buffered SHM v2 wire protocol, atomic per-slot reader refcounts + seqlock, 4K slot sizing, owner-only SDDL DACL, CSPRNG launch nonces, producer PID liveness & generation checks. | Standard Win32 `kernel32`/`advapi32` APIs. |
| **Host Runtime Orchestrator & Storage (`aether_runtime.rs`, `aetherdroid-daemon`)** | `crates/aetherdroid-backend/src/aether_runtime.rs`, `crates/aetherdroid-daemon/src/main.rs` | **100% Independently Implemented (Pure Rust)** | Direct `aether-vm-x86_64.exe` process lifecycle, Windows Job Objects, atomic port pool, `LifecycleGuard`, INI injection validation, enforcing SELinux default, fail-closed QCOW2 snapshot create/restore/rollback. | Invokes source-built `aether-qemu-img.exe` and `adb.exe` across process boundaries. |
| **gRPC Input Client (`EmulatorGrpcClient`)** | `crates/aetherdroid-backend/src/grpc.rs` | **Independently Implemented Client → Source-Built Server** | Pure-Rust `tonic`/`prost` HTTP/2 multi-touch, key, mouse, wheel, clipboard client. | Server compiled inside our source-built `aether-vm-x86_64.exe` (`EmulatorController`). |
| **Desktop UI, CLI, Setup, Security, Governor** | `crates/aetherdroid-{gui,cli,setup,security,governor,input,automation,renderer,link}/` | **100% Independently Implemented (Pure Rust)** | Native Fluent Win11 UI (`egui`/`eframe`, zero Electron/WebView2/Qt), custom vector icons, token auth, RBAC, audit logs, priority/affinity governor, keymapper, macros. | Standard Windows APIs + audited Cargo crates (`Cargo.lock`). |
| **Remote Streaming (`stream.rs`)** | `crates/aetherdroid-daemon/src/stream.rs` | **Hybrid (Own Protocol/RBAC/Win32 Input + External FFmpeg Encoder)** | AetherLink pairing, RBAC, Annex-B parsing, direct Win32 `user32.dll` input injection. | Shells out to host `ffmpeg.exe` for `h264_amf`/`h264_nvenc`/`h264_qsv` H.264 hardware encoding and `ddagrab` desktop capture. |
| **AetherHome & AetherLink Mobile Apps** | `aether-home/`, `aetherlink-android/` | **100% Independently Implemented (Kotlin / Compose)** | Original tablet launcher + original Android remote gaming/desktop companion APK. | AndroidX / Jetpack Compose / MediaCodec. |
| **Native Rust WHPX Prototype (`aetherdroid-whpx`)** | `crates/aetherdroid-whpx/src/lib.rs` | **Experimental Research Crate Only** | Direct `WinHvPlatform.dll` host capability probe + 16-bit real-mode COM1 self-test. | **Explicitly NOT an Android VMM**; cannot boot Linux/Android. Kept strictly for host WHPX probing and future VMM R&D. |
| **Opt-in SDK Compatibility (`AospWhpxBackend`)** | `crates/aetherdroid-backend/src/lib.rs` | **Explicit Opt-In Compatibility Backend** | Manages user-installed Google Android SDK images locally when user selects Play Store compatibility. | Google Android SDK `emulator.exe` + Google Play images (never required by default `AetherRuntime`). |

---

## 3. Remaining External Dependencies & Honest Gaps

1. **`adb.exe` (`platform-tools`)**: Used for guest shell diagnostics (`getprop`, `vkjson`, `meminfo`, `pm install`, graceful `emu kill`); bundled/discovered locally from `runtime/platform-tools`.
2. **`ffmpeg.exe`**: External host binary used solely for remote H.264 video encoding (`h264_amf`/`h264_nvenc`/`h264_qsv`) and Windows desktop capture (`ddagrab`) for AetherLink — not required for local `AetherDroid.exe` SHM v2 gameplay.
3. **Pre-Redistribution Licensing Gates**: Binary-level GPL-2.0-only + Apache-2.0 linking review inside `aether-vm-x86_64.exe` and source-built `kernel-ranchu` verification (documented in [`LEGAL_AND_LICENSING.md §3`](LEGAL_AND_LICENSING.md)).
