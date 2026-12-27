# DEPENDENCIES.md & DOWNLOAD_MANIFEST.md — Acquired Software & Verification Ledger

All external runtime components were acquired directly from official vendor/open-source distribution channels into project-local `runtime/` and `test-apks/` directories (gitignored).

| Component | Version | Official Source / URL | Local Path | License | SHA-256 (Verified) | Status |
|---|---|---|---|---|---|---|
| **Google Android SDK Platform-Tools** (`adb`, `fastboot`) | `37.0.3-16887417` | `https://dl.google.com/android/repository/platform-tools-latest-windows.zip` | `runtime/android-sdk/platform-tools/` | Apache-2.0 | `89D108360A3BF2924D3BEA837239EDACCC22FD6FF5BEFD3787C4348A9FE4F09D` | Verified |
| **Google Android SDK Command-Line Tools** (`sdkmanager`) | `13114758` | `https://dl.google.com/android/repository/commandlinetools-win-13114758_latest.zip` | `runtime/android-sdk/cmdline-tools/latest/` | Apache-2.0 / Android SDK | `98B565CB657B012DAE6794CEFC0F66AE1EFB4690C699B78A614B4A6A3505B003` | Verified |
| **AOSP Android Emulator Engine** (`emulator.exe`, `gfxstream`, WHPX) | `37.3.10.0` (build `16970787`) | Official Google SDK Repository via `sdkmanager "emulator"` | `runtime/android-sdk/emulator/` | GPLv2 / Apache-2.0 | Verified by `sdkmanager` XML manifest | Verified |
| **AOSP Android 14 (API 34) x86_64 System Image** | `android-34;default;x86_64` | Official Google SDK Repository via `sdkmanager` | `runtime/android-sdk/system-images/android-34/default/x86_64/` | Apache-2.0 | Verified by `sdkmanager` XML manifest | Verified |
| **F-Droid** (Test APK) | Latest Official | `https://f-droid.org/F-Droid.apk` | `test-apks/F-Droid.apk` | GPLv3 | `DAC55A0D17B1EDF7...` (12.18 MB) | Verified |
| **2048 Open Source** (Test APK) | `v25` | `https://f-droid.org/repo/com.uberspot.a2048_25.apk` | `test-apks/2048-OpenSource.apk` | MIT | `7C66CCDF3D1FB9FD...` (0.84 MB) | Verified |
| **Simple Calculator** (Test APK) | `v58` | `https://f-droid.org/repo/com.simplemobiletools.calculator_58.apk` | `test-apks/SimpleCalculator.apk` | GPLv3 | `8657B26E93E572D2...` (7.22 MB) | Verified |
| **Shattered Pixel Dungeon** (Test APK) | `v3.0.2` | `https://github.com/00-Evan/shattered-pixel-dungeon/releases/download/v3.0.2/ShatteredPD-v3.0.2-Android.apk` | `test-apks/ShatteredPixelDungeon.apk` | GPLv3 | `1ED072F7AD8D41CB...` (27.67 MB) | Verified |
