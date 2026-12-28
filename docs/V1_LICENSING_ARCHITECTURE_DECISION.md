# AetherDroid v1.0 — Public Distribution Licensing Architecture Decision Record (ADR)

**Status:** **ACCEPTED (ENGINEERING DECISION) — PUBLIC BINARY REDISTRIBUTION HOLD RETAINED PENDING VMM TRANSITION & LEGAL SIGN-OFF**  
**Date:** 2026-12-28  
**Scope:** Resolving every material licensing & provenance blocker preventing public binary redistribution of `aether-runtime` (`aether-vm-x86_64.exe`, `aether-qemu-img.exe`, `bin64/*`) and `AetherOS 16` (`kernel-ranchu`), grounded in exact CMake build-graph closure (`TARGET_DEPS.LST`), REA PE import inspection, and Agent 4 `BUILD_PROVENANCE_AUDIT.md`.

---

## 1. Complete Inventory of Public Binary Redistribution Blockers

| Blocker | Components Affected | License Conflict / Obligation | Current v1.0 Candidate Disposition |
| :--- | :--- | :--- | :--- |
| **B1 (Critical)** | `aether-vm-x86_64.exe`, `aether-qemu-img.exe` | **GPL-2.0-only** QEMU 2.12 core (`android-qemu-deps`, `libqemu2-util`, `android-qemu2-glue/main.cpp`) statically links **413 Apache-2.0 targets** (`android-emu*`, `aemu-*`, `grpc++`, `abseil`, `netsim`, `msvc-posix-compat`, `emulator-libext4_utils`, `emulator-libsparse`, `emulator-libkeymaster3`). Under FSF/ASF license compatibility analysis, Apache-2.0 is incompatible with GPL-2.0-only in a single combined executable. | **BLOCKED FOR PUBLIC BINARY REDISTRIBUTION** (source-build only; architectural resolution selected in §3 below). |
| **B2 (High)** | `runtime/aether-runtime/bin64/*` (`e2fsck.exe`, `resize2fs.exe`, `tune2fs.exe`, `cygwin1.dll`, etc. — 12 files) | **GPL-2.0-only** (`e2fsprogs`) + **LGPL-3.0-or-later** (Cygwin) binaries inherited from upstream `archive` without independently verified complete corresponding-source tarball hosting. | **BLOCKED / SCHEDULED FOR REMOVAL** (replace runtime ext4 resize/check helpers with clean Rust/MIT host tooling or strictly separated source-bundled upstream artifacts). |
| **B3 (High)** | `libgfxstream_backend.dll` | Links **GPL-2.0-or-later** `ffmpeg-3.4.5` alongside Apache-2.0 / BSD-3-Clause / MIT targets and dynamically linked LGPL-2.1 `glib2` / `libusb`. | **READY FOR INCREMENTAL CLEANUP** (build `gfxstream_backend` with `FFMPEG` disabled; keep dynamic LGPL-2.1 relinking + corresponding-source notices if `glib2`/`libusb` remain linked, or strip them in the v1.0 VMM). |
| **B4 (High)** | `kernel-ranchu` (`6.12.38-android16-aetheros+`) + 140 unique `.ko` modules | **GPL-2.0-only** Linux kernel GPLv2 §3 corresponding-source + build-script obligation. | **CORRESPONDING-SOURCE BUNDLE GENERATED & VERIFIED (`11/11` `sha256sum -c` PASS)** — see §4; public binary distribution still awaits hosted release mirroring + clean-checkout end-to-end rebuild verification. |
| **M1 (Non-Blocking Hygiene)** | `NOTICE.csv:43` (`regex-win32`), `crashpad_handler.exe`, `libandroid-emu-metrics.dll`, C++ `/guard:cf`, developer path strings | `regex-win32` mislabeled `BSD-4-Clause` (verified Henry Spencer permissive license in `NOTICE.txt:4159`); residual telemetry/crashpad binaries & disabled C++ CFG; local developer path strings in release binaries. | Rust release path sanitization verified via `RUSTFLAGS="--remap-path-prefix=$USERPROFILE=/aetherdroid-build"` + removal of `CARGO_MANIFEST_DIR` in `qa_fixture.rs` (`local_user_path_leak=False` across all 4 host binaries); C++ `/guard:cf`, `NOTICE.csv` fix, and stripping `crashpad_handler.exe`/`libandroid-emu-metrics.dll` scheduled in the next `aether-runtime` C++ rebuild. |

### Components Already Permissive & Clean (Zero GPL Linkage)
- **Host Rust binaries** (`AetherDroid.exe`, `aetherdroidd.exe`, `aetherdroid.exe`, `aether-lab.exe`, `AetherDroid-Setup.exe`): 100% Apache-2.0 / MIT / BSD / ISC / Unicode-3.0 / MPL-2.0 crates (`Cargo.lock` audited, `osv-scanner` 0 vulnerabilities), separated across strict OS process & loopback/IPC boundaries.
- **Android apps** (`AetherLink` APK, `AetherHome` APK): Kotlin + Jetpack Compose + AndroidX (Apache-2.0); require a dedicated Gradle license/SBOM manifest prior to public APK release.
- **Digitalis ARM64 Translator (`AetherOS 16` guest):** Apache-2.0 Berberis-based translation inside the AOSP guest userland (zero proprietary `libndk_translation.so` or GMS redistributed).

---

## 2. Evaluation of Architectural Options to Resolve Blocker B1 (Smallest Sound Change)

We evaluated four concrete engineering options against exact build-graph evidence rather than assumptions:

| Option | Architectural Boundary | Resolves B1 (GPL-2.0-only ↔ Apache-2.0)? | Engineering Effort | Compatibility & Performance Risk | Verdict |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **Option A: Move gRPC out-of-process inside QEMU 2.12** | Strip `grpc++` / `netsim` from `aether-vm-x86_64.exe`; keep QEMU 2.12 + `android-emu-*` | **NO** | Low–Medium | Leaves **>70 core Apache-2.0 static libraries** (`android-emu`, `android-emu-base`, `android-emu-avd`, `aemu-ui-headless`, `aemu-gl-bridge`, `msvc-posix-compat`, `emulator-libext4_utils`) statically linked inside GPL-2.0-only QEMU 2.12. Does NOT clear the legal blocker. | **REJECTED** |
| **Option B: Clean Upstream QEMU 9.x/10.x (pure GPL-2.0-only + permissive) + `virglrenderer` (MIT) + `ANGLE` (BSD-3-Clause)** | Replace legacy AOSP QEMU 2.12 fork with unmodified/lightly patched upstream QEMU 9.x/10.x (zero Apache-2.0 static libs), QMP + WHPX + `virtio-gpu-gl`/`rutabaga` | **YES** (with full GPLv2 §3 source offer for QEMU) | Medium–High (6–10 weeks) | Mature WHPX + `virtio-balloon-pci` + `free-page-reporting` + modern QCOW2; requires adapting AetherOS 16 HAL from Goldfish pipes to VirtIO (`virtio-gpu` / `vsock` / `virtio-input` — same path as Cuttlefish/Android-x86). | **VIABLE BACKUP** |
| **Option C (RECOMMENDED): Permissive `crosvm` (BSD-3-Clause, Windows WHPX) + `gfxstream` (Apache-2.0/BSD-3-Clause, FFMPEG disabled) + `ANGLE` (BSD-3-Clause)** | Replace GPL-2.0-only QEMU 2.12 VMM with Google's Rust `crosvm` Windows WHPX VMM + `rutabaga_gfx` (`gfxstream` without `FFMPEG`) + `virtio-balloon` + `virtio-fs` | **YES (100% Permissive Host Stack — Zero GPL in VMM!)** | Medium–High (8–12 weeks) | Proven production Windows WHPX Android gaming stack (same architecture as Google Play Games for PC); written in Rust (matches AetherDroid's Rust-first architecture!); eliminates QEMU 2.12, `bin64/cygwin1.dll`, `e2fsprogs`, `crashpad_handler.exe`, and `libandroid-emu-metrics.dll` in one cohesive step; natively supports `virtio-balloon` free-page reporting for real Private Commit reduction. | **SELECTED TARGET ARCHITECTURE (v1.0+)** |
| **Option D: Custom from-scratch `aetherdroid-vmm` Rust WHPX hypervisor** | Expand experimental `crates/aetherdroid-whpx` to full x86_64 PCI/ACPI/VirtIO/SMP/Android boot VMM | **YES** | Very High (6–12+ months) | Unacceptable schedule & stability risk; duplicates years of `crosvm` WHPX + VirtIO engineering unnecessarily. | **REJECTED FOR v1.0** |

### Why Option C (`crosvm` WHPX + FFMPEG-free `gfxstream`) Is the Smallest Sound Resolution
1. **No shortcut inside QEMU 2.12 works:** Because `aether-vm-x86_64.exe` statically links 413 Apache-2.0 targets (including 70+ non-gRPC core `android-emu-*` libraries) directly into GPL-2.0-only QEMU 2.12, incremental process splitting of gRPC alone cannot satisfy GPL-2.0-only compliance.
2. **Preserves the entire existing AetherDroid investment:** Our Rust daemon, Lab Coordinator, security/RBAC layer, backup/restore storage engine, SHM v2 transport contract, Fluent native desktop GUI, AetherLink audio/video/pinned-TLS ecosystem, AetherHome, AetherOS 16 + Digitalis guest userland, and source-built Linux 6.12.38 guest kernel all transfer cleanly across `RuntimeBackend` without restarting the project!
3. **Simultaneously solves 4 problems at once:** Clears B1 (GPL-2.0-only ↔ Apache-2.0), clears B2 (`cygwin1.dll`/`e2fsprogs` removal), clears M1 (`crashpad`/`metrics` removal + Rust CFG enabled by default), AND unlocks genuine Windows `virtio-balloon` (`DiscardVirtualMemory` / `free-page-reporting`) to attack the `3.22 GB` Private Commit ceiling!

---

## 3. Phased Execution Plan (No Disruptive Mid-Candidate Rewrite)

1. **Immediate (`release/v1.0-integration` — Current Candidate):**
   - Keep `aether-runtime` (source-built Qt-free QEMU/WHPX) strictly **source-build only**; **retain public binary redistribution hold** on `aether-vm-x86_64.exe`, `aether-qemu-img.exe`, `bin64/*`, and `kernel-ranchu`.
   - Maintain strict OS process separation between Apache-2.0/MIT Rust host binaries and copyleft VM runtimes.
   - Build host Rust release binaries with `RUSTFLAGS="--remap-path-prefix=$USERPROFILE=/aetherdroid-build"` and zero `CARGO_MANIFEST_DIR` path embeds (`local_user_path_leak=False` verified across all 4 host binaries).
   - Publish verified GPLv2 §3 kernel corresponding-source provenance & checksums (§4).
2. **Next Engine Milestone (Licensing Clearance Sprint):**
   - Stand up `crates/aetherdroid-backend/src/crosvm_whpx.rs` behind the existing `RuntimeBackend` trait (`crosvm` BSD-3-Clause Windows WHPX + `gfxstream` built with `-DENABLE_FFMPEG=OFF` + `ANGLE` BSD-3-Clause + `aether-os` Cuttlefish/VirtIO kernel/HAL target).
   - Remove `bin64/cygwin1.dll` + `e2fsprogs` by using pure-Rust ext4/sparse helpers.
   - Complete formal third-party SBOM (Rust `cargo-about` + Gradle license report + C++ `NOTICE.csv` fix) and obtain qualified legal review before lifting the public binary redistribution hold.

---

## 4. Guest Kernel (`kernel-ranchu` `6.12.38`) GPLv2 §3 Corresponding-Source Verification

Executed `aether-os/scripts/export-kernel-corresponding-source.sh` (`aether-os @ 663e365`) against clean pinned Git checkouts in WSL Debian (`0` dirty lines in both `Kemu-kernel` and `Kemu-kernel_common-modules_virtual-device`):

- **Published GitHub Corresponding-Source Release:** `https://github.com/legendary-cookie/aether-os/releases/tag/kernel-v6.12.38-aetheros-r1` (`239 MB` source-only release, all 12 files uploaded, **`11/11` `sha256sum -c CORRESPONDING_SOURCE_SHA256SUMS.txt` PASS**)
- **Verified Checksums:**
  - `Kemu-kernel-3f901503b7d4.tar.gz`: `db225a1138e950145767b51591a5853c75722418b9bb09f222fecd4fbb42e667`
  - `Kemu-virtual-device-739a8e562144.tar.gz`: `69f9cda30cfd9bc98ac711db1d3b1089f2b2529812c69b0a515c05c3a1c9af3e`
  - `aetheros-6.12.38.config`: `1526fe31600fa2177dbb22dfd94bcd8513ec92a8b1b64099078abcb804365a42`
  - `local-6.12.38-module-inventory.txt`: `2288ef4811406fb93c44a60fc28b47097f2fabaddef0cc21ce5ce8de8fbea270`
  - `KERNEL_SHA256SUMS.txt`: `93dbc15d52f79c9324f95e8871e1467f0274c15a3d0cc5bf6279338e738cc1fb`
  - `build-aether-kernel.sh`: `1071c799c00da9c3d3699d1d94cab2a4cbfafeba80dc86034643fc641834f9b5`
  - `route-kernel-modules.sh`: `61d0c1e7c152a497e9b6bbab24f906be51386fbf16c3b1c1ee2aeeb1681c457d`
  - `repack-aetheros-kernel-images.sh`: `aacb4679114e268fdd060d0ecfe22ae71c329d1aea82568b4121e08265b4f903`
- **Remaining Step Before Public Kernel Binary Hosting:** Run a fresh clean-checkout compilation pass against `kernel-v6.12.38-aetheros-r1` to confirm byte-comparable `kernel-ranchu` + 140 `.ko` output and complete legal sign-off alongside the `crosvm` VMM transition. Public binary redistribution hold remains active.
