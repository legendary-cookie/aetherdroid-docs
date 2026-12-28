# AetherDroid Source Manifest & Bill of Materials (SBOM)

**Revision Date:** 2026-12-28  
**Version:** `v0.9.0` (Source-Built Independent Runtime & AetherOS Transition)

---

## 1. Independent AetherDroid Source Repositories

| Repository | Purpose | Primary Language(s) | License |
|---|---|---|---|
| `legendary-cookie/aetherdroid` | Native Windows GUI (`AetherDroid.exe`), daemon (`aetherdroidd.exe`), CLI (`aetherdroid-cli.exe`), setup installer (`AetherDroid-Setup.exe`), 14 Rust crates, `AetherHome.apk` | Rust, Kotlin/Compose | Apache-2.0 / MIT |
| `legendary-cookie/aether-runtime` | Pinned Windows emulator manifest (**60** projects in `manifest/emulator.xml`), minimal reviewable Qt-free headless & SHM v2 patch series, reproducible VS 2026 build script, SBOM & notices | C / C++ / CMake / PowerShell / Python | GPL-2.0-only (QEMU core) & Apache-2.0 (glue/gfxstream; see `LEGAL_AND_LICENSING.md §3`) |
| `legendary-cookie/aether-os` | Independent `AetherOS 16` (`aether_x86_64`) AOSP product overlay (Digitalis ARM64, ANGLE-on-Vulkan, `virtio_balloon`, AetherHome integration), fail-closed notice exporter & build scripts | Make / Soong / Shell / Python | Apache-2.0 |
| `legendary-cookie/aether-os-manifest` | Pinned AOSP 16 QPR2 + Digitalis ARM64 + Goldfish kernel repo manifest (**1,011** `<project>` entries in `default.xml`) | XML | GPL-2.0 / Apache-2.0 |
| `legendary-cookie/aetherlink-android` | Native Android remote companion (`AetherLink.apk`) | Kotlin / Jetpack Compose | Apache-2.0 |
| `legendary-cookie/aetherdroid-docs` | Architecture, audits, benchmarks, compatibility matrices, and visual evidence | Markdown | Apache-2.0 |

---

## 2. Pinned Upstream Open-Source Foundations

### 2.1 `aether-runtime` (Windows x86_64 Qt-Free Headless Engine)

All **60** `<project>` entries are pinned to exact full-length commit SHAs in `aether-runtime/manifest/emulator.xml` (verified by XML parser & independent audit). Key upstream trees:

| Component | Source Repository | Pinned Commit SHA | License | Notes |
|---|---|---|---|---|
| Android QEMU / WHPX / VirtIO core | `kuloPo/Kemu-emulator_external_qemu` (`kemu/main`) | `dda143ece3a7b78f3fd973ac05d4cb363aeebcac` | `GPL-2.0-only` (QEMU) / `Apache-2.0` (`android-qemu2-glue`) | Patched by AetherDroid (`aether-runtime/patches/`) to build Qt-free `aether-vm-x86_64.exe` (`CONFIG_HEADLESS`), fix multi-instance Win32 wake-event collision, add lock-held `GpuFrameBridge::copyRecordFrame()`, and add quad-buffered tear-proof Win32 Named Shared Memory framebuffer v2 (`AETHER_SHM_FB_NAME`, owner-only DACL, exclusive creation, `atexit` teardown). |
| `hardware/google/gfxstream` | `kuloPo/Kemu-emulator_hardware_google_gfxstream` (`emu-main-dev`) | `51c80e248611eba00f88a8fdcb0591d902ef423f` | `Apache-2.0` | Includes `VK_EXT_memory_budget` fix, >2 GiB Vulkan heap fix (`VulkanMaxSafeHeapSize`), shared-memory command/reply transport. |
| `hardware/google/aemu` | `kuloPo/Kemu-emulator_hardware_google_aemu` (`emu-main-dev`) | `2b51d9a545a4b80f171e4b7173391adaf005b24a` | `Apache-2.0` | Common host libraries. |
| `external/mesa3d` | `kuloPo/Kemu-emulator_external_mesa3d` (`emu-main-dev`) | `0f761a1236d6595fb8d391e06089e33a1c318460` | `MIT` | Mesa graphics headers/libs. |
| `external/angle` | AOSP `platform/external/angle` | `901e32aa9923b05c3a2af846f8a28fc79c93d0be` | `BSD-3-Clause` | OpenGL ES on Vulkan/D3D11 translation. |
| `external/grpc` / `protobuf` / `boringssl` / `abseil-cpp` / `libslirp` | AOSP pinned commits in `manifest/emulator.xml` | Exact SHAs pinned | Apache-2.0 / BSD-3-Clause / OpenSSL | Loopback `EmulatorController` gRPC & user-mode networking. *(Binary-level GPLv2/Apache-2.0 review required prior to public binary redistribution; see `LEGAL_AND_LICENSING.md §3`.)* |
| **Qt 6.5.3 / QtWebEngine (`prebuilts/android-emulator-build/qt`)** | **EXCLUDED FROM MANIFEST, BUILD & DISTRIBUTION** | N/A | **Removed** | Intentionally omitted from `manifest/emulator.xml` and stripped by `-DAETHER_HEADLESS_ONLY=ON`, eliminating Kemu's unresolved Qt build `11487595` GPLv2 corresponding-source risk and ~150+ MB of unused GUI bloat. |

### 2.2 `aether-os` (AOSP 16 QPR2 + Digitalis ARM64 System Image)

All **1,011** `<project>` entries are pinned to exact full-length commit SHAs in `aether-os-manifest/default.xml` (base branch: `android16-qpr2-release`). Key non-upstream projects:

| Path | Source Repository | Pinned Commit SHA | License | Role |
|---|---|---|---|---|
| `frameworks/libs/binary_translation` | `DigitalisX64/platform_frameworks_libs_binary_translation` (`kuloPo` mirror) | `ba7ff83197327f38496abe18bc3c812e8ac2b3aa` | `Apache-2.0` | Open-source ARM64→x86_64 Berberis binary translator (`libberberis_arm64.so` + 21 proxy libs). |
| `device/generic/goldfish` | `kuloPo/Kemu-AOSP_device_generic_goldfish` + `aether-os/products/aether_x86_64.mk` | `9a9a7e5783c379268598ce3f0a519b2e5d7258ec` | `Apache-2.0` | Virtual device config, `virtio_balloon` boot-completed module loading, ANGLE-on-Vulkan default, overlaid with `aether_x86_64` product. |
| `prebuilts/qemu-kernel` (Linux 6.12.38 prebuilt) | `kuloPo/Kemu-AOSP_prebuilts_qemu-kernel` *(upstream source: `Kemu-kernel` `kemu-6.12.38`, `Kemu-kernel_common-modules_virtual-device`)* | `cac18308c7611f690707184835c2c34a87505a74` | `GPL-2.0-only` | Guest Android 16 kernel (`kernel-ranchu`) with `virtio_balloon` & `virtio-gpu`. *(Prebuilt binary repo — source-built kernel verification required prior to public binary redistribution; see `LEGAL_AND_LICENSING.md §3`.)* |
| `external/angle`, `external/mesa3d`, `art`, `frameworks/{av,base,native}`, `frameworks/libs/native_bridge_support`, `packages/apps/Launcher3` | Pinned SHAs in `aether-os-manifest/default.xml` | Exact SHAs pinned | Apache-2.0 / MIT / BSD | Guest graphics, ART/NativeBridge, and Android 16 framework fixes. |
