# AetherDroid Licensing, Legal Boundaries & Corresponding-Source Compliance

**Last Updated:** 2026-12-28  
**Scope:** Full-stack compliance audit covering Rust host components, source-built `aether-runtime` (QEMU/WHPX/gfxstream), source-built `AetherOS` (AOSP 16 + Digitalis ARM64 + Linux 6.12), and optional Google SDK compatibility.

---

## 1. Strict Process & License Boundary Architecture

AetherDroid enforces a strict **OS-process and IPC boundary** between permissive host software and copyleft virtualization/kernel components:

| Boundary Layer | Executable / Artifact | License | Communication Boundary |
|---|---|---|---|
| **Host Application & Orchestrator** | `AetherDroid.exe`, `aetherdroidd.exe`, `aetherdroid-cli.exe`, `AetherDroid-Setup.exe` (14 Rust crates), `AetherHome.apk`, `AetherLink.apk` | `Apache-2.0` / `MIT` | Pure Rust / Kotlin; **never links** GPL/LGPL libraries. Communicates with `aether-vm-x86_64.exe` strictly across process boundaries via documented IPC (Win32 Named Shared Memory `Local\AetherDroidFB_<port>_<nonce>`, loopback HTTP/2 gRPC, loopback ADB/vsock). |
| **Independent VM Runtime (`aether-runtime`)** | `aether-vm-x86_64.exe` (`qemu-system-x86_64-headless`), `aether-qemu-img.exe` (`qemu-img`), `libgfxstream_backend.dll` | **`GPL-2.0-only`** (QEMU core) + `Apache-2.0` (`android-qemu2-glue`, `libgfxstream_backend.dll`, gRPC) + `BSD-3-Clause` (`ANGLE`) + `MIT` (`Mesa`) + `LGPL-2.1-or-later` (`pc-bios`) | Separate OS child process. Complete pinned manifest (60 repos in `manifest/emulator.xml`), minimal patch series (`patches/`), full GPLv2 (`LICENSE.GPL2` from QEMU `COPYING`) & LGPLv2.1 (`LICENSE.LGPL21` from `COPYING.LIB`), and reproducible VS 2026 build script (`scripts/build-aether-runtime.ps1`) are published in `legendary-cookie/aether-runtime`. **See §3 for pre-redistribution binary compatibility gate.** |
| **Custom Android Guest (`AetherOS 16`)** | `system.img`, `ramdisk.img`, `userdata.img`, `kernel-ranchu` | `Apache-2.0` (AOSP 16 + Digitalis ARM64 Berberis) + **`GPL-2.0-only`** (Linux 6.12.38 guest kernel & modules) | Separate VM disk & kernel artifacts. Complete pinned manifest (1,011 repos in `aether-os-manifest/default.xml`), overlay (`aether-os`), and exported `legal/android/` partition notices accompany every image build. **See §3 for `kernel-ranchu` corresponding-source gate.** |

---

## 2. Explicit Resolution of Kemu `LEGAL.md` Unresolved Qt Provenance

During our Section 16 audit of `kuloPo/Kemu`'s `LEGAL.md`, we identified a concrete compliance risk in Kemu's distribution:

- Kemu bundles Google's prebuilt Windows **Qt 6.5.3 + QtWebEngine (Chromium)** binaries (`build 11487595`, Feb 25, 2024) under Qt's GPL-2.0-only alternative, while explicitly documenting in `LEGAL.md` ("Remaining verification") that **the complete CI manifest, exact build-script revision, and local patches for build 11487595 remain unverified**, meaning complete corresponding source for those Qt/Chromium binaries is not proven.

**AetherDroid's Structural Resolution:**
- AetherDroid **does NOT compile, link, bundle, or redistribute `kemu-qt`, `Kemu.exe`, Qt 6.5.3, or QtWebEngine/Chromium**.
- Our `aether-runtime` patch (`-DAETHER_HEADLESS_ONLY=ON`) strips every Qt target and prebuilt dependency from the Windows CMake graph, building only the pure-headless `aether-vm-x86_64.exe` + `aether-qemu-img.exe` + `libgfxstream_backend.dll` + ANGLE/Vulkan stack.
- Our build script (`scripts/build-aether-runtime.ps1`) enforces a fail-closed post-build gate asserting:
  1. **0 `*Qt*.dll` files** in the staged runtime directory.
  2. **0 `Qt5`/`Qt6` PE imports** verified via `dumpbin /dependents` with checked exit codes across every required runtime binary.
- Additionally, we do not copy any `kemu-qt` GPL-2.0-or-later UI code into AetherDroid's Apache-2.0 Rust crates.

---

## 3. Pre-Redistribution Licensing Verification Gate (Honest Disclosure)

In accordance with strict engineering and legal transparency (flagged during independent cross-family review `P0-06`), **AetherDroid v0.9.0 is published as a source-buildable engineering release**, and **public binary redistribution of `aether-vm-x86_64.exe` and `kernel-ranchu` remains gated** on two upstream compliance items that must be resolved before shipping public prebuilt consumer installers:

1. **Binary-Level GPL-2.0-only / Apache-2.0 Compatibility inside `aether-vm-x86_64.exe`:**
   - Although AetherDroid's Rust host processes (`AetherDroid.exe`, `aetherdroidd.exe`, `aetherdroid-cli.exe`) are strictly isolated across OS process/IPC boundaries and contain **zero** GPL linkage, upstream AOSP/Kemu's `external/qemu` CMake graph links Apache-2.0 components (including `android-qemu2-glue` and `grpc` / `EmulatorController`) into the same executable (`aether-vm-x86_64.exe`) as GPL-2.0-only QEMU core code.
   - Because the Free Software Foundation and Apache Software Foundation consider Apache-2.0 incompatible with GPL-2.0-only absent an explicit linking exception or dual license, **upstream Android Emulator / Kemu binary redistribution inherits this unresolved binary-level license question**.
   - **Required resolution before public binary release:** Either obtain written legal counsel clearance verifying applicable upstream exceptions/dual licensing for each linked component in `NOTICE.csv`, OR disable/externalize Apache-2.0 gRPC from `aether-vm-x86_64.exe` (routing input/control over QEMU QMP/virtio-input or a GPLv2-compatible transport).
2. **Guest Linux Kernel (`kernel-ranchu`) Corresponding Source (GPLv2 §3):**
   - `aether-os-manifest/default.xml` currently pins `prebuilts/qemu-kernel` (`cac18308c7611f690707184835c2c34a87505a74`), which distributes prebuilt Linux 6.12.38 kernel and `virtio_balloon.ko` binaries from upstream Kemu/AOSP.
   - While upstream sources exist in `Kemu-kernel` (`kemu-6.12.38`) and `Kemu-kernel_common-modules_virtual-device`, AetherDroid has not yet independently built `kernel-ranchu` from source and verified byte-for-byte / exact `.config` correspondence.
   - **Required resolution before public binary release of `AetherOS 16` images:** Pin the exact kernel commit SHAs, build `kernel-ranchu` + `.ko` modules reproducibly from source with saved `.config` + build script, and publish them alongside the AetherOS release.

---

## 4. Honest Legal Assessment: Google Play Services (GMS) & Android SDK Compatibility

1. **No Unauthorized GMS Redistribution:** Google Mobile Services (`PrebuiltGmsCore`, `Phonesky` / Google Play Store, `GoogleServicesFramework`, `libndk_translation.so`) are proprietary Google binaries governed by the Android SDK License Agreement and MADA. Local user extraction does **not** grant permission to redistribute Google binaries inside AetherOS releases.
2. **AetherOS Stays GMS-Free:** Source-built `AetherOS 16` contains **zero** GMS binaries and uses open-source **Digitalis ARM64 (`Apache-2.0`)** rather than closed `libndk_translation.so`.
3. **No DRM / Anti-Cheat / Play Integrity Bypass:** AetherDroid does not spoof hardware attestation, bypass Play Integrity / SafetyNet, defeat DRM, or evade anti-cheat mechanisms.
4. **Explicit `SDK Compatibility` Backend:** For users or developers requiring Google Play Store under their own accepted Google Android SDK license, AetherDroid retains the separate, explicitly labeled `SDK Compatibility` (`aosp_whpx`) backend invoking user-installed SDK images locally.

---

## 5. Corresponding-Source & Attribution Checklist

Every local/source-built AetherDroid build stages:
- `LICENSE` (AetherDroid Rust/Kotlin host license)
- `runtime/aether-runtime/LICENSE.GPL2` (full 18 KB GPL-2.0-only `COPYING` text from QEMU)
- `runtime/aether-runtime/LICENSE.LGPL21` (full LGPL-2.1 `COPYING.LIB` text from QEMU)
- `runtime/aether-runtime/NOTICE.txt` & `NOTICE.csv` (CMake `finalize_all_licenses()` output covering every linked/staged host library)
- `runtime/aether-runtime/SHA256SUMS.txt` (complete SHA-256 inventory of every staged `.exe` and `.dll`)
- `runtime/aether-os/aetheros-16/legal/android/` (verified AOSP partition notices + `index.html`)
- `SOURCE_MANIFEST.md` linking exact pinned Git commits (60 runtime repos + 1,011 Android repos) and reproducible build scripts (`aether-runtime`, `aether-os`, `aether-os-manifest`).

## 6. Trademarks

Android, Google Play, AOSP, and Berberis are trademarks of Google LLC. QEMU is a trademark of Fabrice Bellard. Microsoft, Windows, and Visual Studio are trademarks of Microsoft Corporation. Arm and AArch64 are trademarks of Arm Limited. Vulkan and OpenGL ES are trademarks of The Khronos Group Inc. AetherDroid is an independent project not affiliated with, sponsored by, or endorsed by any trademark holder.
