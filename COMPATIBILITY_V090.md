# AetherDroid v0.9.0 — 32-App Compatibility & Open-Source Digitalis ARM64 (`libberberis_arm64.so`) Matrix

**Date:** 2026-12-28  
**Runtime:** Source-built, Qt-free `aether-vm-x86_64.exe` (`aether-runtime`, 0 `*Qt*.dll`, 0 stock Google emulator processes)  
**Guest OS:** Source-built `AetherOS 16` (`aether_x86_64`, Android 16 / API 36, Baklava, Linux `6.12.38-android16-5-kemu-gb7d10d41f`, SELinux `Enforcing`, `ro.dalvik.vm.native_bridge=libberberis_arm64.so`, `ro.hardware.egl=angle`, OpenGL ES 3.2 `196610`, virtual Vulkan device `Adreno (TM) 830` API 1.3 backed by physical host `AMD Radeon RX 9070 XT` Vulkan 1.4.359, `virtio_balloon` loaded, `gms_count=0`)  
**Host:** AMD Ryzen 7 9700X (8C/16T, Zen 5) · AMD Radeon RX 9070 XT 16 GB · 32 GB DDR5 · Windows 11  
**Evidence JSON:** [`benchmarks/v090_independent_compat.json`](benchmarks/v090_independent_compat.json) · Runner: [`scripts/run_v090_independent_suite.ps1`](scripts/run_v090_independent_suite.ps1)

---

## 1. Executive Summary & Comparison vs. v0.8.0 (Google SDK `libndk_translation`)

| Metric | v0.8.0 (Google SDK `emulator.exe` + Android 15 `libndk_translation`) | **v0.9.0 (Source-Built `aether-vm-x86_64.exe` + `AetherOS 16` + Digitalis ARM64)** |
|---|---:|---:|
| **Total APKs Tested** | 30 | **32** (includes preinstalled `AetherHome` + `AetherLink`) |
| **Pass Rate** | 28 / 30 (93.3%) | **28 / 32 (87.5%)** |
| **Pure `arm64-v8a`-Only APKs Passing** | 2 / 2 (`Godot4`, `OsmAnd`; `KOReader` was wrong ABI) | **3 / 3 (100%)** (`Godot4-Vulkan-3D`, `OsmAnd-Maps-GLES`, `KOReader-ARM64`) |
| **All Non-`x86_64` ARM64 APKs Passing** | 3 / 3 (`Godot4`, `OsmAnd`, `MuPDF`) | **3 / 4 (75.0%)** (`MuPDF-Native` hit VM exit/hang; see §3) |
| **Apps Proving Live ARM64 JIT (`memfd:exec` > 0)** | 3 (closed-source `libndk_translation.so`) | **20 / 23 ARM64-installed apps** (`4` to `37` live `memfd:exec` JIT regions via open-source `libberberis_arm64.so`) |
| **Real 2D/3D/Vulkan Games Passing** | 6 / 6 | **6 / 6 (100%)** (`SuperTuxKart`, `Mindustry`, `PixelWheels`, `ShatteredPixelDungeon`, `ShaderEditor-GLES`, `Unciv`) |
| **`SuperTuxKart` (3D GLES/Vulkan) `p50` / `p95`** | — / `38 ms` (native `x86_64`) | **`16 ms` / `29 ms`** (**ARM64 via Digitalis JIT**, `memfd:exec=10`) |
| **`Mindustry` (TD Strategy) `p50` / `p95`** | — / `65 ms` (native `x86_64`) | **`6 ms` / `20 ms`** (**ARM64 via Digitalis JIT**, `memfd:exec=5`) |
| **`OsmAnd` (`arm64-v8a`-only GLES Maps) `p50` / `p95`** | — / `200 ms` (`libndk`) | **`5 ms` / `150 ms`** (**ARM64 via Digitalis JIT**, `memfd:exec=14`) |
| **Cold / Warm Boot Time** | `47.49 s` / `49.71 s` (Play Store tablet) | **`22.64–23.85 s` cold** / **`14.54–18.24 s` warm** |
| **WHPX Host Compatibility Fix Required** | N/A | Required `aether-runtime/patches/0003-aether-whpx-xsave-cpuid-coherence.patch` (capability-derived CPUID leaf `0xD` XSAVE geometry on Zen 4/5 & AVX-512 hosts), eliminating Berberis `SIGILL` on `VPMULLD`. |

> **Digitalis ARM64 Host Unit Test Verification (`runtime/aether-os/aetheros-16/digitalis_host_tests.log` on Ryzen 7 9700X):** **3,802 / 3,806 PASSED (0 failed, 4 skipped)**; **`16,237.0 MIPS`** integer, **`10,520.9 MIPS`** NEON, **`104,832`** AdvSIMD differential instruction pairs all matched.
>
> **Honest Configuration Disclosure:** Upstream `frameworks/libs/binary_translation/enable_arm64_to_x86_64.mk` in AOSP/Digitalis sets `ro.berberis.flags=disable-ir-check` in staged `build.prop`; this remains present in our staged `AetherOS 16` image and is tracked for cleanup in `aether-os`.

---

## 2. Complete 32-App Compatibility Matrix (Live `AetherOS 16` Run)

Multi-ABI APKs containing `arm64-v8a` were explicitly installed with `adb install --abi arm64-v8a` to stress-test Digitalis ARM64 translation rather than silently falling back to `x86_64`.

| # | Application APK | Package | APK ABIs | Non-`x86_64` ARM64? | Install | Launch | Digitalis `memfd:exec` | `gfxinfo` `p50` | `gfxinfo` `p95` | Time (s) | Result |
|---:|---|---|---|:---:|:---:|:---:|---:|---:|---:|---:|:---:|
| 1 | `AetherHome.apk` *(preinstalled)* | `dev.aetherdroid.home` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Preinstalled | Yes | 0 *(x86_64 system app)* | `450 ms` | `450 ms` | 4.7 | **PASS** |
| 2 | `AetherLink-debug.apk` | `dev.aetherdroid.link` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `150 ms` | `150 ms` | 4.9 | **PASS** |
| 3 | `AnkiDroid.apk` | `com.ichi2.anki` | `x86_64` | No | Yes | Yes | 0 *(native x86_64)* | `5 ms` | `28 ms` | 5.4 | **PASS** |
| 4 | `AntennaPod-Streaming.apk` | `de.danoeh.antennapod` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `5 ms` | `38 ms` | 5.1 | **PASS** |
| 5 | `AppManager-Dev.apk` | `io.github.muntashirakon.AppManager` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `5 ms` | `27 ms` | 5.6 | **PASS** |
| 6 | `DuckDuckGo.apk` | `com.duckduckgo.mobile.android` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **5** | `5 ms` | `16 ms` | 5.6 | **PASS** |
| 7 | `F-Droid.apk` | `org.fdroid.fdroid` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `5 ms` | `5 ms` | 5.3 | **PASS** |
| 8 | `FossifyGallery.apk` | `org.fossify.gallery` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `16 ms` | `32 ms` | 5.2 | **PASS** |
| 9 | `FossifyNotes.apk` | `org.fossify.notes` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `5 ms` | `24 ms` | 5.1 | **PASS** |
| 10 | `Godot4-Vulkan-3D.apk` | `org.godotengine.editor.v4` | `arm64-v8a` | **Yes (ARM64-only)** | Yes | Yes | **37** | `600 ms` *(editor init)* | `600 ms` | 8.0 | **PASS** |
| 11 | `HeliBoard.apk` | `helium314.keyboard.debug` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | No | 0 | — | — | 3.7 | **FAIL** *(launch timeout)* |
| 12 | `K9Mail.apk` | `net.thunderbird.android` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `57 ms` | `57 ms` | 5.0 | **PASS** |
| 13 | `KeePassDX.apk` | `com.kunzisoft.keepass.free` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `5 ms` | `5 ms` | 5.3 | **PASS** |
| 14 | `KOReader-ARM64.apk` | `org.koreader.launcher` | `arm64-v8a` | **Yes (ARM64-only)** | Yes | Yes | **4** | `5 ms` | `26 ms` | 7.0 | **PASS** |
| 15 | `LibreTube.apk` | `com.github.libretube` | `noarch` | No | Yes | Yes | 0 *(dex-only)* | `5 ms` | `22 ms` | 5.1 | **PASS** |
| 16 | `Markor.apk` | `net.gsantner.markor` | `noarch` | No | Yes | Yes | 0 *(dex-only)* | `5 ms` | `31 ms` | 5.1 | **PASS** |
| 17 | `MaterialFiles.apk` | `me.zhanghai.android.files` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `16 ms` | `24 ms` | 5.1 | **PASS** |
| 18 | `Mindustry-TD-Strategy.apk` | `io.anuke.mindustry` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **5** | **`6 ms`** | **`20 ms`** | 7.2 | **PASS** |
| 19 | `NewPipe.apk` | `org.schabi.newpipe` | `noarch` | No | Yes | Yes | 0 *(dex-only)* | `5 ms` | `24 ms` | 5.1 | **PASS** |
| 20 | `OsmAnd-Maps-GLES.apk` | `net.osmand.plus` | `arm64-v8a` | **Yes (ARM64-only)** | Yes | Yes | **14** | **`5 ms`** | `150 ms` | 7.4 | **PASS** |
| 21 | `PixelWheels.apk` | `com.agateau.tinywheels.android` | `arm64-v8a,armeabi,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **5** | **`15 ms`** | `150 ms` | 7.1 | **PASS** |
| 22 | `ShaderEditor-GLES.apk` | `de.markusfisch.android.shadereditor` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | **`16 ms`** | `81 ms` | 5.0 | **PASS** |
| 23 | `ShatteredPixelDungeon.apk` | `com.shatteredpixel.shatteredpixeldungeon` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | **`17 ms`** | `93 ms` | 7.0 | **PASS** |
| 24 | `SimpleCalculator.apk` | `com.simplemobiletools.calculator` | `noarch` | No | Yes | Yes | 0 *(dex-only)* | `5 ms` | `16 ms` | 5.0 | **PASS** |
| 25 | `SuperTuxKart-3D-GLES-Vulkan.apk` | `org.supertuxkart.stk` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **10** | **`16 ms`** | **`29 ms`** | 8.0 | **PASS** |
| 26 | `Termux.apk` | `com.termux` | `x86_64` | No | Yes | Yes | 0 *(native x86_64)* | `5 ms` | `16 ms` | 5.3 | **PASS** |
| 27 | `TermuxAPI-Dev.apk` | `com.termux.api` | `noarch` | No | No | No | 0 | — | — | 0.2 | **FAIL** *(install rejected)* |
| 28 | `Unciv.apk` | `com.unciv.app` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `65 ms` | `65 ms` | 7.2 | **PASS** |
| 29 | `VLC-Android.apk` | `org.videolan.vlc` | `x86_64` | No | Yes | Yes | 0 *(native x86_64)* | `5 ms` | `32 ms` | 5.5 | **PASS** |
| 30 | `Wikipedia-Productivity.apk` | `org.wikipedia` | `arm64-v8a,armeabi-v7a,x86,x86_64` | No | Yes | Yes | **4** | `5 ms` | `32 ms` | 6.0 | **PASS** |
| 31 | `2048-OpenSource.apk` | `com.uberspot.a2048` | `noarch` | No | Yes | No | 0 | — | — | 11.9 | **FAIL** *(VM exit or hang; failed health probe)* |
| 32 | `MuPDF-Native.apk` | `com.artifex.mupdf.viewer.app` | `arm64-v8a,armeabi-v7a,x86` | **Yes (no x86_64)** | Yes | No | 0 | — | — | 36.3 | **FAIL** *(VM exit or hang; final APK)* |

---

## 3. Honest Failure Analysis & Known Issues (4 / 32)

1. **`2048-OpenSource.apk` (`com.uberspot.a2048`) — FAIL (VM exit or hang; failed health probe):** WebView-backed app (also failed to launch in v0.8.0 as `INSTALLED_ONLY`). On `AetherOS 16` + `aether-vm-x86_64.exe`, launching it caused a VM exit or hang detected by the suite's ADB health probe; before running the next APK (`MuPDF-Native`), the test harness (`scripts/run_v090_independent_suite.ps1`) issued a stop/start via the daemon API so the final app could be tested. **Status:** Unresolved upstream WebView/gfxstream instability; tracked for v0.10.0 crash-dump triage.
2. **`MuPDF-Native.apk` (`com.artifex.mupdf.viewer.app`) — FAIL (VM exit or hang; final APK in suite):** Multi-ABI without `x86_64` (`arm64-v8a,armeabi-v7a,x86`). Passed on v0.8.0 Google `libndk_translation`, but caused a VM exit or hang on `AetherOS 16` + Digitalis ARM64 (`aether-vm-x86_64.exe`). Because `MuPDF-Native` was the final APK in the suite, no subsequent app was executed after its failed health check (the `vm_recoveries: 2` counter in the raw JSON counts failed health probes rather than verified post-MuPDF restarts). **Status:** Unresolved regression vs. `libndk_translation`; tracked for v0.10.0.
3. **`TermuxAPI-Dev.apk` (`com.termux.api`) — FAIL (`install_ok: false`):** Add-on companion requiring matching `sharedUserId` signing certificate with the installed `Termux.apk` build (`INSTALL_FAILED_SHARED_USER_INCOMPATIBLE`). Not an emulator defect.
4. **`HeliBoard.apk` (`helium314.keyboard.debug`) — FAIL (`launch_ok: false`):** Installed cleanly; missed the runner's 3.7 s launch window in the automated batch after passing in v0.8.0 (IME apps expose a setup activity that can defer foreground focus).

---

## 4. Visually Inspected Live SHM v2 Captures (`AetherOS 16` on `aether-vm-x86_64.exe`)

All 8 live captures below were read directly from the quad-buffered Win32 SHM v2 framebuffer and visually inspected (confirming crisp 1280×720 rendering, zero color inversion, zero tearing, zero stock emulator UI):
- `AetherHome` preinstalled launcher (`v9_aetheros16_home_shm.jpg`)
- `SuperTuxKart` (3D GLES/Vulkan, ARM64 Digitalis, `v9_aetheros16_supertuxkart.jpg`)
- `Godot 4` Editor (ARM64-only Vulkan 3D, `memfd:exec=37`, `v9_aetheros16_godot4_arm64.jpg`)
- `Mindustry` (TD Strategy, ARM64 Digitalis, `p50=6ms`, `v9_aetheros16_mindustry.jpg` + live `60 FPS · SHM · 0.4ms` inside `AetherDroid.exe` in `v9_desktop_emulator_mindustry_shmv2.png`)
- `PixelWheels` (2D/GLES Racer, ARM64 Digitalis, `p50=15ms`, `v9_aetheros16_pixelwheels.jpg`)
- `KOReader` (ARM64-only, `memfd:exec=4`, `p50=5ms`, `v9_aetheros16_koreader_arm64.jpg`)
- `Shattered Pixel Dungeon` (ARM64 Digitalis, `p50=17ms`, `v9_aetheros16_pixeldungeon.jpg`)
- `Unciv` (Strategy, ARM64 Digitalis, `v9_aetheros16_unciv.jpg`)
