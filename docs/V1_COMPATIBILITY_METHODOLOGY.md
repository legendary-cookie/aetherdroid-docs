# AetherDroid v1.0 — Strict Level-4 Application Compatibility Methodology & Android Platform Roadmap

**Date:** 2026-12-28  
**Reconciles:** Agent 4 `V091_CLAIMS_AUDIT.md`, `ABI_COMPATIBILITY_REPORT.md`, `DIGITALIS_VALIDATION_REPORT.md`

---

## 1. Why Earlier Compatibility Results Were Insufficient

Agent 4's audit of the v0.9.1 `85/87` run exposed four methodological defects that v1.0 permanently retires:
1. **Dirty-Userdata Preinstalled Shortcuts:** 27/87 packages were already present on reused userdata and skipped fresh install + SHA-256 verification.
2. **Zero-Frame & Static-Frame False Passes:** Checking only `pidof` after a blind center-tap marked apps with **`0` rendered frames** (`Godot4`, `MuPDF`, `LibreTorrent`) and **`1` rendered frame** (`HeliBoard`, `K9Mail`, `AetherLink`) as `PASS`.
3. **ARM32 Omission Bias:** Reporting `0` ARM32 failures only because zero ARM32-only APKs were included in the 87-APK set obscured the fact that 64-bit-only `AetherOS 16` has **`0%` ARM32 support**.
4. **Desktop-Freeze Temporal Overlap:** The run overlapped Freeze #2 (`14:30:14 +08:00`).

---

## 2. Mandatory v1.0 Level-4 Compatibility Grading Contract (`scripts/verify_v10_strict_compat.py`)

Every compatibility result published for AetherDroid v1.0 MUST satisfy all six hard gates:
1. **Cryptographic APK Provenance:** Full 64-character SHA-256 verification against a pinned manifest before installation; zero skipped preinstalls (target package is uninstalled first and clean-installed via `adb install -r -g`).
2. **Explicit ABI Accounting:** Every APK records its exact native ABI classification (`x86_64`, `arm64-v8a`, `native_multi_abi`, `noarch_dex`, `arm32_only`). `arm32_only` APKs are explicitly tracked and classified as `unsupported_arm32_expected` (never hidden).
3. **Active Rendering Proof (`>= 2` frames mandatory, AND `>= 10` frames OR `>= 0.5%` visual pixel variance):** `dumpsys gfxinfo <pkg> framestats` MUST observe **`>= 2` rendered frames unconditionally** (any `0`-frame or `1`-frame launch fails strictly as **`FAIL_ZERO_OR_STATIC_FRAME`** regardless of screenshot pixel variance). Once `>= 2` frames are rendered, passing requires `>= 10` rendered frames across the launch + interaction window OR `>= 0.5%` visual pixel variance before/after real UI input.
4. **Foreground Focus & Survival:** `dumpsys window` top-resumed activity matches the target package AND process PID remains alive after real touch/key interaction.
5. **Zero Crash / ANR / VM Faults:** `logcat` checked for `FATAL EXCEPTION`, `ANR in <pkg>`, and native `SIGSEGV`/`SIGABRT`; daemon `metrics.state` must remain `"running"`.
6. **Lab-Coordinator Safety Compliance:** Executed strictly inside an isolated `SafeSoftwareQa` or user-approved non-gaming hardware window with `aether-lab` preflight active.

---

## 3. Android Platform & Edition Priorities

| Priority | Target | Status in `release/v1.0-integration` | Engineering Plan & Honest Disclosures |
| :--- | :--- | :--- | :--- |
| **1. AetherOS 16 Stability** | `aether_x86_64` (API 36, Linux `6.12.38`, Digitalis ARM64) | **Primary Source-Built Image** (`userdebug`/`test-keys` staged; production `user`/`release-keys` + current security patch queued) | Close remaining Berberis crash (`Fennec-Browser` `libmozglue.so` `SIGSEGV`), bump AOSP security patch past `2025-11-05`, and switch final release build to `user` / `ro.debuggable=0` / `release-keys` (`DEF-SEC-008`). |
| **2. Android 11 / 12 Lightweight Image (`AetherOS 12 Lite`)** | Stripped AOSP 12L (`API 32`, low-RAM AFK/multi-instance profile) | **Cataloged (`planned_experimental`)** in `aetherdroid-catalog` | Targets `~350–450 MB` lower idle guest RSS than AOSP 16 (`~950 MB` base) for 6–10× AFK density on 32 GB hosts; shares the same `RuntimeBackend` and `AetherHome` launcher. |
| **3. Expanded ARM64 Compatibility** | Digitalis (Apache-2.0 Berberis ARM64 translator) | **Active** (`ro.berberis.flags` cleaned in v0.9.1) | Expand Level-4 corpus to cover Unity/Unreal/Godot 3D ARM64 games, social/messaging, media, and browsers with zero `0`-frame shortcuts. |
| **4. ARM32 Compatibility Research** | `armeabi-v7a` (`0%` today on 64-bit-only AetherOS 16) | **Explicitly Unsupported (`0%`) — Disclosed** | AOSP 14+ dropped 32-bit Zygote on many x86_64 targets; supporting legacy ARM32-only games requires either a 32+64 Zygote Android 11/12 image with an open-source 32-bit translator (evaluated separately in `docs/ARM32_TRANSLATION_ANALYSIS.md`) — never by redistributing proprietary `libhoudini` or `libndk_translation`. |
| **5. Lawful Google Play / GMS Policy** | Google Play Store & GMS-dependent games | **Explicit Limitation (`gms_count=0` on custom AetherOS)** | AetherDroid does **not** redistribute proprietary Google APKs or bypass Play Integrity, DRM, or Google Mobile Services certification. Supported lawful paths: (a) AetherOS with F-Droid / Aurora / direct verified APKs + optional user-installed microG (explicitly disclosed as non-Play-Integrity-certified), or (b) user-side official Android SDK Compatibility Edition downloaded directly by the user under Google's SDK terms. |
