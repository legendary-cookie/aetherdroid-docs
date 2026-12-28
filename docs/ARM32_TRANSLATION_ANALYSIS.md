# AetherDroid v0.9.x — Independent ARM32 (`armeabi-v7a`) Translation Analysis

**Date:** 2026-12-28  
**Scope:** Independent engineering evaluation of ARM32 (`armeabi-v7a`) binary translation for `AetherOS 16` (`aether_x86_64`, 64-bit-only user space) without extracting or redistributing proprietary commercial translators (`libhoudini.so` / `libndk_translation.so`).

---

## 1. Verified Baseline State in `AetherOS 16`

1. **`AetherOS 16` (`aether_x86_64`) is 64-bit-only (`x86_64,arm64-v8a`):**
   - `ro.product.cpu.abilist=x86_64,arm64-v8a`
   - `ro.product.cpu.abilist64=x86_64,arm64-v8a`
   - `ro.product.cpu.abilist32=` *(empty — no 32-bit Zygote, no 32-bit `x86` or `armeabi-v7a` runtime)*
2. **Digitalis (`libberberis_arm64.so`) translates `arm64-v8a` → `x86_64` ONLY:**
   - Confirmed directly in `frameworks/libs/binary_translation/enable_arm64_to_x86_64.mk` and `aetherdroid-catalog` (`origin/feature/parallel-research-integration`, `docs/parallel-workstream/ABI_COMPATIBILITY_MATRIX.md`).
   - Digitalis does **not** ship an ARM32→x86 translator (`libberberis_arm.so`), nor does Android 16's 64-bit-only `emu64xa` target build a 32-bit `zygote32` process or 32-bit Bionic/ART runtime.
3. **Practical impact on the Android ecosystem (2026):**
   - Google Play has mandated 64-bit (`arm64-v8a`) native libraries for all new and updated apps since August 2019 (and Play Games since August 2021); Android 14+ devices (e.g., Pixel 7/8/9, Snapdragon 8 Gen 3/Elite) increasingly run 64-bit-only user spaces.
   - Across our 87-APK modern F-Droid / open-source test corpus (`benchmarks/v09x_compat_results.json`), **0** modern maintained releases were `armeabi-v7a`-only (modern apps ship `arm64-v8a`, `noarch`, or multi-ABI); however, legacy unmaintained APKs (2015–2019) and some older Cocos2d/Unity builds remain `armeabi-v7a`-only and will be rejected by Android 16 PackageManager with `INSTALL_FAILED_NO_MATCHING_ABIS`.

---

## 2. Independent Technical Evaluation of Open-Source ARM32 Options

We evaluated four lawful, clean-room engineering options (strictly ruling out extracting proprietary `libhoudini.so` from BlueStacks/LDPlayer/MuMu or redistributing Google's closed-source `libndk_translation.so`):

| Option | License | Technical Mechanism | Performance | Maintenance Burden | Verdict |
|---|---|---|---|---|---|
| **A. AOSP Upstream Berberis ARM32 → x86 (`frameworks/libs/binary_translation`)** | Apache-2.0 | Re-enable 32-bit Zygote (`zygote64_32`) on an Android 13/14 multilib AOSP target + port Berberis's ARM32 frontend (upstream AOSP Berberis primarily targets RISC-V64 and ARM64→x86_64; ARM32 frontend is incomplete/unmaintained for modern Android 15/16). | Medium–High (JIT if completed) | **Very High** — requires maintaining a separate multilib AOSP branch (`zygote64_32` + 32-bit Bionic + 32-bit ANGLE/Vulkan ICDs) AND completing/debugging ARM32 Thumb-2 + VFP/NEON translation + JNI proxy thunks. | **Not viable for v0.9.x**; poor ROI given 64-bit-only Android 16 trajectory. |
| **B. QEMU User-Mode (`qemu-arm`) via `binfmt_misc`** | GPL-2.0-only / LGPL-2.1 | Execute standalone ARM32 ELF binaries via Linux `binfmt_misc` + `qemu-arm-static`. | Low–Medium (no Android JNI/Bionic boundary) | Medium for CLI binaries, **impossible for Android APKs** (Android apps execute inside `zygote32` via `dlopen` + ART JNI, not `execve` ELF boundaries; `binfmt_misc` cannot bridge `lib*.so` loaded into an `x86` process). | **Unsuitable for Android APKs** (only works for standalone ARM32 CLI executables). |
| **C. Box86 / FEX-Emu / ExaGear-style userspace translators** | MIT (`Box86` is x86→ARM, wrong direction; `FEX` is x86→ARM64, wrong direction) | Wrong translation direction (host is `x86_64`, guest is `armeabi-v7a`). | N/A | N/A | **Inapplicable.** |
| **D. Explicit Multilib Android 11–13 `SDK Compatibility` Edition (User-Side Local Download)** | User-accepted Google Android SDK License (zero redistribution by AetherDroid) | Users who genuinely need legacy `armeabi-v7a`-only APKs can select AetherDroid's opt-in `SDK Compatibility` profile with Google's official Android 11–13 (`API 30–33`, `x86`+`x86_64` multilib) system images downloaded locally via `sdkmanager` (which include Google's multilib `zygote64_32` + `libndk_translation` for both `arm64-v8a` and `armeabi-v7a`). | High (native `zygote64_32` + `libndk_translation`) | **Low** — already supported in `aetherdroid-backend` (`official_sdk_image_catalog`) with clear edition labeling and zero proprietary redistribution. | **Recommended Lawful Strategy** for legacy ARM32 APKs; keep `AetherOS 16` cleanly 64-bit (`x86_64` + Digitalis `arm64-v8a`). |

---

## 3. Clear Product & Diagnostics Contract

1. **`AetherOS 16` (`aetheros-16-gaming` / `lite` / `dev`)** explicitly advertises ABI support as **`x86_64` + `arm64-v8a` (via open-source Digitalis Berberis)** and does **not** claim `armeabi-v7a` support.
2. When a user attempts to install a pure `armeabi-v7a`-only APK onto `AetherOS 16`, Android PackageManager returns `INSTALL_FAILED_NO_MATCHING_ABIS`. AetherDroid surfaces a clear, actionable message explaining that the APK lacks 64-bit (`arm64-v8a`/`x86_64`) libraries and pointing the user to either a 64-bit APK release or an opt-in Android 11–13 multilib `SDK Compatibility` instance.
3. This matches the parallel workstream's `aetherdroid-catalog` ABI contract (`ABI_COMPATIBILITY_MATRIX.md`) with 100% consistency.
