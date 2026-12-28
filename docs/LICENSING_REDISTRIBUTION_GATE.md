# AetherDroid v0.9.x — Redistribution Licensing Gate, Transitive Linkage Audit & Remediation Roadmap

**Status:** **PUBLIC BINARY REDISTRIBUTION OF `aether-runtime` AND `kernel-ranchu` REMAINS BLOCKED (SOURCE-BUILD ONLY)**  
**Guest Kernel GPLv2 §3 Gate:** **BLOCKED FOR PUBLIC BINARY REDISTRIBUTION (GATE UNRESOLVED)** *(local source compilation + live boot of Linux `6.12.38-android16-aetheros+` + 140 unique `.ko` modules / 146 staged placements verified; public binary distribution remains strictly prohibited until a fresh clean-checkout end-to-end reproduction and complete GPLv2 §3 corresponding-source archive are published alongside release binaries)*.  
**Host Rust Binaries (`AetherDroid.exe`, `aetherdroidd.exe`, `aetherdroid-cli.exe`, `aether-lab.exe`, `AetherDroid-Setup.exe`):** **PERMISSIVE RUST WORKSPACE (NO GPL LINKAGE)** *(Apache-2.0 / MIT / BSD / ISC / Unicode-3.0 / MPL-2.0 crates audited via `Cargo.lock` and `osv-scanner`; isolated across OS process boundaries; full per-artifact release SBOM required before external binary publication)*.  
**Android Companion & Guest APKs (`AetherLink` APK, `AetherHome` APK):** **SEPARATE GRADLE/MAVEN DEPENDENCY AUDIT REQUIRED** *(not covered by Rust `Cargo.lock`; dedicated Gradle dependency/license report and SBOM must be generated per APK before any external binary distribution)*.

---

## 1. Exact Build-Graph Transitive License Closure (`TARGET_DEPS.LST` + `LICENSES.LST`)

Rather than relying on README summaries or manual guesswork, we computed the exact transitive dependency closure of every core binary produced by `aether-runtime` directly from the CMake build graph (`build/TARGET_DEPS.LST`, `build/LICENSES.LST`, `build/ALIAS.LST` from our 60-repo source build).

### 1.1 `aether-vm-x86_64.exe` (`qemu-system-x86_64-headless`, `EXECUTABLE`)

- **Total transitive targets:** 567 (544 direct + static-archive targets before crossing `SHARED_LIBRARY` boundaries).
- **GPL-2.0-only core targets (statically linked):**
  - `android-qemu-deps` / `android-qemu-deps-headless` / `libqemu2-util` (QEMU 2.12 core, `external/qemu/LICENSE`: strictly **GPL-2.0-only**, no "or later" clause)
  - `android-qemu2-glue/main.cpp` (source header explicitly declares **GPLv2**, not Apache-2.0)
- **GPL-2.0-or-later targets:** `FFMPEG`, `emulator-libdtb` (`dtc`), `kemu-affinity`, `netsim-wifi-connection`
- **LGPL-2.1 / LGPL-2.1-only targets:** `emulator-libusb`, `glib2` (`libglib2_windows_msvc-x86_64.dll`)
- **Apache-2.0 targets statically linked directly into the same executable (413 targets across `aemu`, `android-emu`, `grpc`, `abseil`, `netsim`, `tink`):**
  - Core AOSP emulator runtime libraries: `android-emu`, `android-emu-base`, `android-emu-avd`, `android-emu-cmdline`, `android-emu-files`, `android-emu-hardware`, `android-emu-net`, `android-emu-media`, `aemu-ui-headless`, `aemu-ui-window`, `aemu-gl-init`, `aemu-gl-bridge`, `aemu-recording`, `msvc-posix-compat`, `setjmp_asm_lib`, `emulator-libext4_utils`, `emulator-libsparse`, `emulator-libkeymaster3`
  - Control/gRPC/networking stack: `grpc++`, `adb-service`, `adb-service-server-impl`, `android-grpc-services-stack`, `emulated-bluetooth-service-server-impl`, `NETSIM_DEPENDENCIES`
- **Other statically linked licenses:** MIT (10 targets: `pixman`, `libxml2`, `cares`, `emulator-libmman-win32`, `nlohmann_json`, etc.), BSD-3-Clause (6 targets: `vpx`, `libwebp`, `protobuf`, `re2`, `webrtc-yuv`), OpenSSL/BoringSSL (`ssl`, `crypto`), BSD-2-Clause (`fdt`, `lz4`), IJG (`libjpeg`), `libpng`, `zlib`.

### 1.2 `aether-qemu-img.exe` (`qemu-img`, `EXECUTABLE`)

- Statically links **GPL-2.0-only** (`qemu-img`, `libqemu2-util`, `libqemustub`) alongside **Apache-2.0** `android-emu-*` and `msvc-posix-compat` static libraries inherited from upstream AOSP `external/qemu`.

### 1.3 `libgfxstream_backend.dll` (`gfxstream_backend`, `SHARED_LIBRARY`) & `libandroid-emu-shared.dll`

- **Zero GPL-2.0-only targets** in `gfxstream_backend` (226 direct+static targets: 74 Apache-2.0, 9 MIT, 7 BSD-3-Clause including ANGLE, OpenSSL/BoringSSL, 1 GPL-2.0-or-later `FFMPEG`, and dynamically linked LGPL-2.1 `libusb`/`glib2`).
- **Critical note:** Removing `FFMPEG` linkage from `libgfxstream_backend.dll` removes its GPL-2.0-or-later dependency, leaving permissive (`Apache-2.0` / `BSD-3-Clause` / `MIT`) code alongside dynamically linked LGPL-2.1 libraries (`libusb`/`glib2`, whose dynamic-relinking and corresponding-source obligations still apply unless also removed/replaced), making `gfxstream` reusable in a future license-uniform VMM (`crosvm` or Rust WHPX).

---

## 2. Why Separating gRPC Alone Does NOT Resolve the Redistribution Gate

Earlier v0.9.0 notes suggested that removing or externalizing Apache-2.0 gRPC might resolve the GPL-2.0-only / Apache-2.0 incompatibility. Our exact `TARGET_DEPS.LST` closure disproves that shortcut:

1. Under the FSF's widely held license-compatibility analysis, **Apache-2.0 is incompatible with GPL-2.0-only** (due to Apache-2.0's patent termination and indemnification clauses; Apache-2.0 is compatible with GPL-3.0, not GPL-2.0-only).
2. Even if `grpc++`, `android-grpc-services-stack`, and `netsim` were completely stripped from `aether-vm-x86_64.exe` (and replaced with QEMU's native QMP/console socket protocol), **`aether-vm-x86_64.exe` would STILL statically link >70 core Apache-2.0 libraries** (`android-emu`, `android-emu-base`, `android-emu-avd`, `aemu-ui-headless`, `aemu-gl-bridge`, `msvc-posix-compat`, `emulator-libext4_utils`, etc.) directly inside the GPL-2.0-only QEMU 2.12 binary!
3. Simply moving gRPC to a helper process does NOT clear the remaining Apache-2.0 static archives inside QEMU 2.12, nor can process separation be assumed to resolve licensing obligations for tightly coupled derivative components without formal legal counsel review.
4. Similarly, Google distributes prebuilt `emulator.exe` binaries only under Google's proprietary Android SDK Terms & Conditions (not as a pure FOSS binary release).

### Binding Release Policy (Honest Enforcement)

- **Source-Build Distribution (Allowed & Supported Today):** AetherDroid distributes its own Apache-2.0/MIT Rust workspace, patches, build scripts, and pinned manifests (`aether-runtime`, `aether-os`, `aether-os-manifest`) so users and developers can compile `aether-runtime` and `AetherOS 16` locally from source.
- **Public Prebuilt Binary Redistribution of `aether-vm-x86_64.exe` / `aether-qemu-img.exe` (BLOCKED):** AetherDroid **will NOT publicly redistribute prebuilt `aether-vm-x86_64.exe` or `aether-qemu-img.exe` binaries** until either:
  1. **Recommended v1.0 Architectural Resolution — Pure-Permissive VMM (`crosvm` BSD-3-Clause or `aetherdroid-vmm` Rust WHPX + `gfxstream` Apache-2.0/BSD-3-Clause):** Eliminates GPL-2.0-only QEMU 2.12 completely, yielding a 100% Apache-2.0 / BSD-3-Clause / MIT Windows host virtualization stack (the same license-clean architectural model used by Google Play Games for PC's Windows `crosvm` + `gfxstream`).
  2. **Alternative GPL-2.0-Only Clean VMM:** Upstream QEMU 9.x/10.x (built with strictly GPL-2.0-only / MIT / BSD / LGPL-2.1 dependencies, zero Apache-2.0 static archives) paired with MIT `virglrenderer` + BSD-3-Clause `ANGLE` (with full GPLv2 §3 corresponding source for QEMU and all linked libraries).

---

## 3. Cleanups & Resolutions Completed in v0.9.x

| Licensing Gate | v0.9.0 Status | v0.9.x Resolution |
|---|---|---|
| **Qt 6.5.3 / QtWebEngine LGPL/GPL source gate** | Eliminated via `-DAETHER_HEADLESS_ONLY=ON` (0 `*Qt*.dll`, 0 Qt imports) | **Verified Closed**; also cleaned stale `kemu-qt/LICENSE` metadata reference in `aether-runtime/CMakeLists.txt` (`NOTICE.csv`). |
| **Linux 6.12.38 `kernel-ranchu` GPLv2 §3 corresponding source** | Blocked (pinned upstream prebuilt `kernel-6.12` from `prebuilts/qemu-kernel`) | **Local Source Build Verified / Public Binary Redistribution Gate Remains BLOCKED:** Independently compiled `bzImage` (`6.12.38-android16-aetheros+`) + all GKI & Goldfish `.ko` modules (including `virtio_balloon.ko`, `goldfish_pipe.ko`, `goldfish_address_space.ko`, `goldfish_sync.ko`) from pinned source (`kuloPo/Kemu-kernel@3f901503b7d4751d87915b5566e84ff1bb6b167c` + `Kemu-kernel_common-modules_virtual-device@739a8e562144e8d44d4c4ca1b7ff9cb25fd6bcee`), with saved `.config`, hardened clean-checkout scripts (`aether-os/scripts/build-aether-kernel.sh` & `repack-aetheros-kernel-images.sh` with enforced 140/146 closed-set module inventory and committed reference list `aether-os/provenance/local-6.12.38-module-inventory.txt`), local SHA-256 verification, and live boot proof. **Public binary distribution of `kernel-ranchu` / `.ko` remains BLOCKED** until a fresh clean-checkout reproduction + corresponding-source bundle is hosted alongside any distributed release under GPLv2 §3. |
| **AOSP `AetherOS 16` guest partition notices** | Exported under `legal/android/` | Preserved & updated for source-built kernel + `aether_x86_64` rebuild. |
| **`aether-vm-x86_64.exe` GPL-2.0-only ↔ Apache-2.0 static linkage** | Disclosed as gRPC-only gate | **Full 567-target build-graph audit completed:** Proven to affect 413 Apache-2.0 targets (not just gRPC). Public binary redistribution remains **strictly BLOCKED (source-build only)** pending v1.0 migration to pure-permissive `crosvm`/Rust WHPX or pure-GPL upstream QEMU. |
| **Google Play / GMS proprietary binaries** | `gms_count=0`, zero GMS redistributed | **Verified Clean:** Zero proprietary Google APKs or `libndk_translation.so` redistributed; documented lawful paths in `docs/GOOGLE_PLAY_AND_MICROG_EVALUATION.md`. |

---

## 4. v0.9.2 Licensing Progression, `DEF-LIC-002` Metadata Correction & Evaluation of Incremental Separation vs. VMM Migration

### 4.1 Evaluation: Incremental Component Separation vs. Compatible Maintained VMM Architecture (`DEF-LIC-001`)

As directed for v0.9.2, we re-evaluated whether incremental component separation inside `aether-runtime-src` (`external/qemu` @ `8164c21`) could clear the GPL-2.0-only ↔ Apache-2.0 static-linkage gate before committing to a full VMM migration:

1. **Why Incremental Process Separation Inside QEMU 2.12 Cannot Clear the Gate Alone:**
   - Moving gRPC (`grpc++`, `android-grpc-services-stack`, `netsim`) out-of-process removes ~180 CMake targets, **but leaves >70 core Apache-2.0 libraries statically linked directly into `aether-vm-x86_64.exe`** (`android-emu`, `android-emu-base`, `android-emu-avd`, `aemu-ui-headless`, `aemu-gl-bridge`, `msvc-posix-compat`, `emulator-libext4_utils`, `emulator-libsparse`, `emulator-libkeymaster3`) and into `aether-qemu-img.exe`.
   - Re-implementing all >70 AOSP `android-emu` / `msvc-posix-compat` libraries in GPL-2.0-only C would duplicate years of upstream QEMU/AOSP plumbing without eliminating legacy QEMU 2.12 maintenance debt.
2. **Recommended Path Forward (v1.0 Architecture):**
   - **Primary Candidate — Permissive `crosvm` (BSD-3-Clause) + `gfxstream` (Apache-2.0/BSD-3-Clause, with `FFMPEG` disabled):** Eliminates GPL-2.0-only QEMU 2.12 completely, aligns with Google Play Games for PC's Windows WHPX + `crosvm` + `gfxstream` architecture, and keeps the entire host VMM permissive (BSD-3-Clause / Apache-2.0 / MIT).
   - **Secondary Candidate — Clean Upstream QEMU 9.x/10.x (pure GPL-2.0-only + MIT/BSD/LGPL-2.1, zero Apache-2.0 static archives) + `virglrenderer` (MIT) + `ANGLE` (BSD-3-Clause):** Viable if full GPLv2 §3 corresponding source is published for QEMU and every linked library.
   - **Decision for v0.9.2:** **Do NOT initiate an unscheduled VMM rewrite mid-milestone; retain the public binary redistribution hold on `aether-runtime` binaries (`aether-vm-x86_64.exe`, `aether-qemu-img.exe`) until the v1.0 VMM transition and independent legal review complete.**

### 4.2 `DEF-LIC-002` — Upstream `NOTICE.csv` Metadata Audit & Cygwin/e2fsprogs Note

- **`regex-win32` Metadata Correction:** Upstream AOSP `external/qemu` CMake generates `runtime/aether-runtime/NOTICE.csv` line 43 labeling `regex` (`android/third_party/regex-win32/NOTICE`) as `BSD-4-Clause`. Direct inspection of `runtime/aether-runtime/NOTICE.txt:4159` confirms the actual license text is Henry Spencer's permissive `regex` license (*"Copyright 1992, 1993, 1994, 1997 Henry Spencer. All rights reserved."* — zero BSD-4-Clause advertising clause, GPL-2.0-compatible). Tracked for CMake notice correction in `aether-runtime` alongside `vcredist` redistribution terms.
- **Bundled `bin64/` `e2fsprogs` + `cygwin1.dll` (`NOTICE.csv:24`):** Inherited `e2fsck.exe`, `resize2fs.exe`, `tune2fs.exe`, and `cygwin1.dll` carry GPL-2.0-only / LGPL-3.0-or-later (Cygwin) corresponding-source obligations; they are **excluded from public binary redistribution** under the existing runtime binary hold.

### 4.3 Guest Kernel (`kernel-ranchu` `6.12.38`) GPLv2 §3 Corresponding-Source Checklist

| Requirement | Current v0.9.2 State | Repo / Artifact Reference |
| :--- | :--- | :--- |
| Pinned kernel + out-of-tree module commits | **DONE** | `kuloPo/Kemu-kernel@3f901503b7d4751d87915b5566e84ff1bb6b167c`, `Kemu-kernel_common-modules_virtual-device@739a8e562144e8d44d4c4ca1b7ff9cb25fd6bcee` |
| Exact `.config`, `KERNEL_SHA256SUMS.txt` & closed-set 96 GKI / 44 Goldfish (140 unique `.ko`) inventory committed | **DONE** | `aether-os @ 663e365` (`provenance/local-6.12.38-module-inventory.txt`, `provenance/aetheros-6.12.38.config`, `provenance/KERNEL_SHA256SUMS.txt`, `provenance/CORRESPONDING_SOURCE.md`) |
| Production inventory router (`route-kernel-modules.sh`), build script & containment-hardened GPLv2 §3 archival script (production routing over 140 synthetic `.ko` + drift rejection + exact containment messages executed in WSL Debian; fresh end-to-end clean-checkout kernel compilation & archive generation pending) | **OFFLINE-ROUTING & CONTAINMENT VERIFIED (CLEAN-CHECKOUT BUILD PENDING)** | `aether-os @ 663e365` (`scripts/build-aether-kernel.sh`, `scripts/route-kernel-modules.sh`, `scripts/repack-aetheros-kernel-images.sh`, `scripts/export-kernel-corresponding-source.sh`, `scripts/test-kernel-scripts.sh` PASS in WSL Debian) |
| Pinned AOSP 16 QPR2 + Digitalis manifest | **DONE** | `aether-os-manifest @ f4a942a` (1,011 pinned repos) |
| Fresh clean-checkout reproduction + hosted GPLv2 §3 source tarball alongside binary release | **PENDING (RELEASE GATE — HOLD RETAINED)** | Public binary distribution of `kernel-ranchu` and guest `.ko` modules remains **BLOCKED** until clean-checkout reproduction + corresponding-source release hosting + independent review complete. |

