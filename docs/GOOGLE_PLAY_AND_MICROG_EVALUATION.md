# Google Play, GMS Licensing & Live `microG` Evaluation (AetherDroid v0.9.x)

## 1. Executive Summary & Honesty Policy

The independently built **AetherOS 16** system image (`aetheros-16`) intentionally ships with **`gms_count = 0`** (zero proprietary Google Mobile Services APKs). AetherDroid does **not**:

- Redistribute proprietary Google Play Store, Google Play Services (`GmsCore`), Google Services Framework (`GSF`), or extracted OpenGApps/MindTheGapps binaries without authorization;
- Bypass Play Integrity, SafetyNet, Widevine L1 DRM, or Google Mobile Services (GMS) device certification;
- Advertise unsupported Google Play compatibility on custom source-built AetherOS images.

## 2. Lawful Google Play Integration Pathways Evaluated

| Pathway | Technical & Legal Status | Play Store / GMS | Play Integrity / DRM | AetherDroid Support |
| :--- | :--- | :--- | :--- | :--- |
| **A. Official Google Android SDK System Images (`google_apis` / `google_apis_playstore`)** | **Lawful via user-side SDK download** under Google's Android SDK License Agreement (user accepts Google's license and downloads directly from `dl.google.com`; AetherDroid never redistributes the image). | **Yes** (`google_apis_playstore` includes Play Store + Google Play Services + `libndk_translation.so`). | Basic / Virtualized device tier (never Strong Integrity; hardware-backed key attestation unavailable in desktop VMs). | Supported as optional **SDK Compatibility Edition** via user-side bootstrapper (`aetherdroid bootstrap` / Android Image Manager). |
| **B. Google GMS License / Android Compatibility Program (CTS / VTS / GTS)** | Legally required to preinstall Google Play Store on a custom AOSP distribution like AetherOS 16. Requires an executed Mobile Application Distribution Agreement (MADA) with Google LLC and passing CTS/VTS/GTS on certified hardware/builds. | Not available to uncertified open-source/independent desktop emulator builds without a Google MADA. | N/A without MADA certification. | Documented transparently as an external commercial/legal gate — never bypassed. |
| **C. Optional User-Installed `microG` (`GmsCore` + `FakeStore`)** | **Apache-2.0 open-source** clean-room reimplementation of a subset of GMS APIs (`github.com/microg/GmsCore`). Lawful to evaluate and for users to install optionally. | Partial API compatibility only (Maps v1/v2, unified NLP, FCM push, basic Play Services APIs). **Not** a full Google Play Store replacement; Play Integrity / Play Games Sign-In / IAP / DRM-locked games fail. | Does **not** pass Play Integrity / SafetyNet; requires ROM signature spoofing for apps that verify Google's signing certificate. | Evaluated live below; **not preinstalled** and **not** marketed as Play Store parity. |
| **D. Legitimate Open App Stores & Direct APK Installation** | **F-Droid**, **Droid-ify**, **Aurora Store** (anonymous Play catalog client), **Itch.io**, direct developer APKs. | No proprietary Google binaries redistributed. | Works for all non-Play-Integrity-locked apps & games. | **Verified live** (`F-Droid`, `Droid-ify`, `Aurora Store` all tested & passing in v0.9.x 87-APK suite). |

## 3. AetherOS Edition Architecture

AetherDroid maintains four clearly separated, honestly labeled image tiers:

1. **AetherOS Lite** — Minimal source-built AetherOS 16 (`6.12.38-android16-aetheros+`, `-lowram` ready, `virtio_balloon` active, `gms_count = 0`, ideal for 4×–8× AFK and lightweight workloads).
2. **AetherOS Gaming** — Source-built AetherOS 16 with Digitalis ARM64 translation (MachineIR checks ON), hardware RX 9070 XT OpenGL ES 3.0 + Vulkan 1.4, and Aether Home tablet launcher (`gms_count = 0`; supports F-Droid, Aurora Store, and direct APKs).
3. **AetherOS Developer** — Source-built AetherOS 16 with opt-in developer diagnostics (`-selinux permissive` when explicitly selected, ADB debugging, profiling tools).
4. **SDK Compatibility Edition (Optional User-Downloaded)** — User-downloaded official Google Android 14/15/16 `google_apis` / `google_apis_playstore` system images fetched directly from Google's SDK repository under the user's own SDK license acceptance for users who specifically need Google Play Store / GMS-dependent games.

## 4. Live `microG` Evaluation on AetherOS 16 (2026-12-28 UTC)

Raw measurement saved in `benchmarks/v09x_microg_quickboot.json`; screenshot captured at `screenshots/v09x_microg_settings.jpg`.

- **Packages Evaluated (official GitHub release `microg/GmsCore` v0.3.19.252432):**
  - `microg-GmsCore.apk` (`com.google.android.gms`, 108.6 MB) — `adb install -r -g`: **`Success`**
  - `microg-FakeStore.apk` (`com.android.vending`, 4.2 MB) — `adb install -r -g`: **`Success`**
- **Runtime Behavior on Enforcing AetherOS 16:**
  - `org.microg.gms.ui.SettingsActivity` launched cleanly (`PID 13980`) and rendered full `microG Settings` UI (`Self-Check`, `Google Accounts`, `Google device registration`) with zero crashes under SELinux `Enforcing`.
  - Standard runtime permissions (`RECEIVE_BOOT_COMPLETED`, `C2DM`, `USE_CREDENTIALS`, `MANAGE_ACCOUNTS`, `SYSTEM_ALERT_WINDOW`, etc.) granted cleanly.
- **Verified Limitation (Signature Spoofing Absent by Design):**
  - `pm list permissions | grep FAKE_PACKAGE_SIGNATURE` returned **empty (`signature_spoofing_permission_present: false`)**.
  - Because stock AetherOS 16 enforces standard Android package signature verification without signature-spoofing framework patches, apps that cryptographically verify Google's GMS signing key will **not** accept `microG` as authentic Google Play Services.
  - Furthermore, even with signature spoofing, `microG` cannot satisfy Google Play Integrity hardware attestation, Play Billing IAP, or DRM-locked Play Games titles.
- **Cleanup (Historical Result Unverified):** The historical run invoked `adb uninstall com.android.vending` and `adb uninstall com.google.android.gms`, but its script did not check uninstall exit codes or post-uninstall `pm path` status (`cleanly_uninstalled: true` was hardcoded in `benchmarks/v09x_microg_quickboot.json`), so **historical clean uninstallation remains unverified**. `scripts/run_v09x_microg_and_quickboot.ps1` has since been hardened with an explicit 3-state (`present`/`absent`/`indeterminate`) `pm path` inventory check that aborts on indeterminate queries or pre-existing user packages (unless `-AllowOverwriteExisting` is passed), uninstalls only script-installed packages, and requires strict post-uninstall `absent` confirmation (exit code 1 with empty stdout/stderr on a healthy `device` ADB target) for `cleanly_uninstalled` on future runs.
