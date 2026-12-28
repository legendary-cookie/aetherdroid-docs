# AetherDroid Engine Foundation Evaluation & Selection

**Date:** 2026-12-28  
**Scope:** Selection of the source-built virtualization, graphics, and Android guest foundation for **AetherDroid Next Generation (`aether-runtime` + `aether-os`)**.  
**Rule:** Every candidate below was evaluated from actual cloned source repositories, manifests, commit histories, build scripts, and license/legal files — never README marketing claims.

---

## 1. Inspected & Pinned Open-Source Source Trees

All research repositories were cloned into `aetherdroid-research/` and pinned to exact commit SHAs on 2026-12-28:

| Repository | Pinned Branch / Tag | Exact Commit SHA | Primary License | Key Engineering Observations |
|---|---|---|---|---|
| `kuloPo/Kemu` | `main` (`v1.0.1`) | `1d754642e2051e7ff11694ddc0aef373f6ecd51b` | `GPL-2.0-or-later` | Reproducible Windows VS 2026 (`18.x`) + Ninja + clang-cl emulator build (`scripts/build-emulator.ps1`) and WSL AOSP 16 + Digitalis build. **Critical `LEGAL.md` finding:** shipped Qt 6.5.3 Windows prebuilt (`build 11487595`) has unresolved corresponding-source provenance. |
| `kuloPo/Kemu-emulator_external_qemu` | `kemu/main` | `dda143ece3a7b78f3fd973ac05d4cb363aeebcac` | `GPL-2.0-only` (QEMU) / `Apache-2.0` (`android-qemu2-glue`) / `GPL-2.0-or-later` (`kemu-qt`, `kemu-affinity`) | Built on AOSP `emu-main-dev` + high-value Windows patches: Win11 WHPX packed APIC layout (`0ed0e8c6`), hypervisor local APIC (`21a3456b`), Windows `virtio-balloon` guest free-page reclamation (`dc911513`), direct `virtio-blk` without IOThread (`e6aafff6`), write-through userdata (`bfc95d77`), DirectSound fixes (`826ef6c8`, `70ea0a12`), host-display ADB screencap (`9686d126`). Still contains upstream `android_add_qemu_headless_executable` (`CONFIG_HEADLESS` + `aemu-ui-headless`, zero Qt!). |
| `kuloPo/Kemu-emulator_hardware_google_gfxstream` | `emu-main-dev` | `51c80e248611eba00f88a8fdcb0591d902ef423f` | `Apache-2.0` | Includes `VK_EXT_memory_budget` crash fix, >2 GiB Vulkan heap fix (`VulkanMaxSafeHeapSize`), shared-memory graphics command/reply transport (`d4c03ce`), Vulkan shader compiler workarounds (`6be9a64`), rotated RGBA virtual-display frame readback (`51c80e2`), and `FrameBuffer::setPostCallback` / `setupSubWindow`. |
| `kuloPo/Kemu-emulator_hardware_google_aemu` | `emu-main-dev` | `2b51d9a545a4b80f171e4b7173391adaf005b24a` | `Apache-2.0` | Common host-side emulator libraries matching `Kemu-emulator_external_qemu`. |
| `kuloPo/Kemu-emulator_manifests` | `main` | `c2ad4464aa2ba818c6ba7b937e465e2f15a8669c` | `GPL-2.0` | Compact 62-project Windows manifest (all pinned SHAs in `Kemu/manifests-history/v1.0.1/emulator.xml`). |
| `kuloPo/Kemu-AOSP_manifests` | `main` | `3651f1b738259c0836deb3f3b8f5aa144313ec84` | `GPL-2.0` | Pinned AOSP `android16-qpr2-release` + 11 custom repos (Digitalis, goldfish `virtio_balloon`, ANGLE, Mesa3D, kernel 6.12.38, ART/frameworks/Launcher3). |
| `DigitalisX64/digitalis` | `android16` | `91ce858703d28950dfe494eb18b6a2058dcd6569` | `Apache-2.0` | Open-source ARM64→x86_64 Berberis native bridge (`libberberis_arm64.so`), 3 execution tiers (Interpreter, Lite JIT 94.1% coverage, Heavy Optimizer 92.4% coverage), 21 NDK/Vulkan/EGL/Audio proxy libs, 3,731 passing host tests, 159/159 sample apps, 88–90% native 3DMark Wild Life Extreme. |
| `DigitalisX64/manifest` | `android16` | `c04ff674ee0926fe79e690b20493c7b2f0e380b4` | `Apache-2.0` | Minimal 4-project AOSP 16 overlay (`device_generic_goldfish`, `digitalis`, `platform_frameworks_libs_binary_translation`, `sample_hello_digitalis`). |
| `DigitalisX64/digitalis_prebuilts` | `main` | `631dc9b3fae1a55bff2aa9f67bc546a09c3365fc` | `Apache-2.0` | Unbundled `SOONG_ONLY=true` source build of all 74 Digitalis artifacts + host test suites using only ~54 pinned AOSP repos (fits on 16 GB RAM / ~50 GB disk). |
| `Pico-Developer/PICO-Emulator-manifest` | `main` | `aa7020f54927c8efbaa24f945dcb48fbea63156e` | `GPL-2.0` | Based on older `emu-35-6-release` + Git LFS prebuilts; lacks Win11 WHPX APIC fix & Windows `virtio-balloon` reclamation; XR-focused rather than Windows gaming. |
| `Pico-Developer/PICO-Emulator-aemu` | `main` | `194a7928bca1eeae51592b7411774c9bdcf9d602` | `Apache-2.0` | Older AEMU common snapshot (`emu-35-6`). |
| Upstream AOSP `platform/external/qemu` | `emu-main-dev` | `09c9c8d74a3f82a2b4eaa9f7cdd63dde61c7042b` | `GPL-2.0-only` / `Apache-2.0` | Upstream Google AEMU tip; builds on Windows, has `gfxstream` + `VK_EXT_memory_budget` fix, but lacks Kemu's Windows 11 WHPX APIC fix, Windows `virtio-balloon` free-page reclaim, and DirectSound/write-through storage patches. |
| Upstream `qemu/qemu` | `v11.2.0` | tag `v11.2.0` | `GPL-2.0-only` | Modern general-purpose QEMU; **lacks Android `gfxstream` Vulkan/GLES paravirtualization on Windows**, `goldfish-pipe`, `address_space_device`, and Android `virtio-input-multi-touch`. |
| `BlissRoms-x86` | various | archived/2025 | `Apache-2.0` / `GPL-2.0` | Bare-metal/generic x86 Android focus; not maintained for Android 16 + `gfxstream` + Digitalis ARM64. |

---

## 2. Candidate Evaluation Matrix

| Criterion | **Candidate A: Source-Built Kemu-Derived Headless Aether Runtime (Qt-Free)** | **Candidate B: Upstream AOSP `emu-main-dev` / PICO-Emulator** | **Candidate C: Generic QEMU 11.2 + WHPX** | **Candidate D: VirtualBox / Native Rust `aetherdroid-whpx`** |
|---|---|---|---|---|
| **Source Buildability on Windows (VS 2026 + Ninja)** | **Verified viable** — Kemu manifest specifically builds on VS 18 (`14.50`) + Win11 SDK `26100` (installed on this host). | Viable (`emu-main-dev`), older/broken clang-cl patches on PICO `emu-35-6`. | Viable via MSYS2/MinGW, complex gfx dependencies. | VirtualBox requires WDK + signed kernel drivers (`VBoxSup.sys`); `aetherdroid-whpx` cannot boot Linux/Android. |
| **WHPX Acceleration (AMD & Intel, VBS/HVCI safe)** | **Best** — includes Win11 packed APIC layout fix (`0ed0e8c6`) + hypervisor local APIC (`21a3456b`). Zero kernel drivers. | Works on WHPX but hits Win11 APIC regressions fixed in Candidate A. | Basic WHPX (`-accel whpx,kernel-irqchip=off`), slower APIC exits. | VirtualBox NEM/WHPX lags badly; VBox kernel driver conflicts with HVCI/Secure Boot. |
| **GPU Acceleration (AMD RX 9070 XT, NVIDIA RTX 3060, Intel Arc 140V)** | **Best** — `gfxstream` Vulkan + ANGLE GLES 3.2 + >2 GiB Vulkan heap fix + `VK_EXT_memory_budget` fix + shared-memory cmd/reply transport. | Good (`emu-main-dev`), older `gfxstream` on PICO (`emu-35-6`). | **Dealbreaker:** No `gfxstream` on Windows; `virglrenderer` lacks Windows Vulkan/GLES 3.2 gaming support. | VirtualBox VMSVGA lacks Android Vulkan / GLES 3.2 hardware acceleration. |
| **ARM64 Gaming (Digitalis Integration)** | **Best** — AOSP 16 QPR2 + Digitalis Berberis ARM64 JIT (`94.1%` lite / `92.4%` heavy, Vulkan & ANGLE proxies, `88–90%` native 3DMark). | Compatible with Digitalis AOSP 16, requires backporting Kemu goldfish `virtio_balloon`. | Requires custom kernel, Mesa/Virgl guest, and manual Digitalis porting. | Not applicable for `aetherdroid-whpx`. |
| **Memory Efficiency & AFK Reclamation** | **Best** — real Windows `virtio-balloon` free-page reclamation (`dc911513` + goldfish module `9a9a7e5`) + headless zero-window execution. | No Windows `virtio-balloon` free-page reclamation. | `virtio-balloon` exists, but lacks Android graphics/power optimizations. | VirtualBox carries heavy host service overhead. |
| **UI Independence & Clean Licensing** | **Best (with our Qt-free patch)** — removing `kemu-qt` and ALL Qt 6.5.3/WebEngine prebuilts completely eliminates `Kemu/LEGAL.md`'s unverified Qt build `11487595` provenance gap, shrinks binaries by ~150+ MB, and makes `AetherDroid.exe` (pure Rust) the sole native UI. | Ships unverified Google Qt prebuilts unless stripped identically. | Clean GPLv2-only, no Qt needed. | VirtualBox ships Qt + complex GPLv3/CDDL mix. |
| **Direct Display & Persistent Input Integration** | **Best** — full source ownership of `android-qemu2-glue`, `opengles.cpp` (`setPostCallback` / `setupSubWindow`), and `EmulatorController` gRPC allows adding AetherDroid's direct Win32 shared-memory ring buffer & persistent low-latency input channel directly in C++. | Same hook surface, minus Kemu's Windows gaming fixes. | Requires building custom QMP/VNC/SPICE + custom Android input agent. | Not viable for gaming. |
| **Licensing & Process Boundary Hygiene** | **Clean** — `aether-vm-x86_64.exe` (GPL-2.0-only QEMU core) runs as an isolated worker process communicating with Apache-2.0/MIT Rust `aetherdroidd.exe` & `AetherDroid.exe` strictly over documented IPC (gRPC, Win32 Named Shared Memory, Named Pipe). | Same boundary. | Same boundary. | VirtualBox GPLv3/driver boundary more restrictive. |

---

## 3. Selected Architecture Decision

**Selected Engine Foundation: Candidate A — Source-Built, Qt-Free, Kemu-Derived `aether-runtime` + Reproducible Source-Built `AetherOS` (AOSP 16 QPR2 + Digitalis ARM64).**

### Why This Is NOT a Wrapper (Neither Google `emulator.exe` Nor `Kemu.exe`)

1. **Zero `emulator.exe` and Zero `Kemu.exe`:** We do **not** run Google's prebuilt `emulator.exe` and we do **not** launch or bundle `Kemu.exe` / `kemu-qt` / Qt 6.5.3 / QtWebEngine.
2. **Independent Source-Built `aether-vm-x86_64.exe`:** Built from pinned open-source revisions inside our dedicated `aether-runtime` workstream with a minimal, reviewable AetherDroid patch series:
   - **Patch 01 (`aether-headless-win64`):** Enables `aether-vm-x86_64.exe` (`CONFIG_HEADLESS`, `aemu-ui-headless`) + `aether-qemu-img.exe` on `WINDOWS_MSVC_X86_64` with **zero Qt 6.5.3 / QtWebEngine build or runtime dependencies**, fixing optional `atls::atls` CMake guards on MSVC 14.50 and resolving the `Kemu/LEGAL.md` Qt provenance blocker outright.
   - **Patch 02 (`aether-direct-shm-display`):** Hooks `gfxstream`'s host `android_setPostCallback` directly into a triple-buffered lock-free Win32 Named Shared Memory ring (`Local\AetherDroidFB_<port>`) + Win32 Event (`Local\AetherDroidFrameEvt_<port>`), allowing `AetherDroid.exe` to map live GPU-rendered frames directly from `aether-vm-x86_64.exe` with **zero HTTP bounce, zero PNG/JPEG encode, and zero FFmpeg** (while retaining gRPC `ImageTransport::MMAP` as a clean secondary path for AetherLink).
   - **Patch 03 (`aether-runtime-identity-and-legal`):** Clean AetherDroid runtime identification (`AetherRuntime`), `OPTION_CRASHUPLOAD=NONE` (zero telemetry), and accurate Qt-free `NOTICE.txt` / `NOTICE.csv` generation.
3. **Independent Source-Built `AetherOS` (AOSP 16 QPR2 + Digitalis ARM64):**
   - Maintained in dedicated `aether-os` and `aether-os-manifest` repositories.
   - Integrates **Digitalis ARM64 Berberis** (built from pinned source & verified with `berberis_arm64_host_tests`), **Kemu's `virtio_balloon` guest free-page reporting**, **ANGLE-on-Vulkan (`ro.hardware.egl=angle`)**, and **AetherHome** directly into the AOSP 16 system image.
   - Clearly separated editions:
     - **AetherOS Lite:** Minimal GMS-free AOSP 16 + Digitalis ARM64 + `virtio_balloon` (AFK & multi-instance).
     - **AetherOS Gaming:** Gaming-tuned AOSP 16 + Digitalis ARM64 + ANGLE/Vulkan + AetherHome (GMS-free by default; legitimate GMS certification/licensing constraints documented honestly — zero unauthorized Google binary redistribution).
     - **AetherOS Developer:** Full ADB + developer tools + optional root (`userdebug`).
     - **SDK Compatibility Backend (`SdkCompatibility`):** Existing Google SDK backend preserved as an explicit, non-default compatibility option for users requiring official Play Store images under Google's SDK license.
4. **Separate Research Track:** `crates/aetherdroid-whpx` remains explicitly documented as an experimental Rust WHPX capability/VMM research crate, never counted as an Android boot engine.
