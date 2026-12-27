# SOFTWARE_INVENTORY.md & INSTALLATION_GUIDE.md

## Host Toolchain & Runtime Inventory
- **OS:** Windows 11 Pro 10.0.26300 (Build 26300), WHPX active (`WinHvPlatform.dll`).
- **Rust:** `rustc 1.94.0` / `cargo 1.94.0` (`x86_64-pc-windows-msvc`, `aarch64-linux-android`).
- **Java (for Android SDK & AetherLink Gradle builds):** Eclipse Temurin JDK 17.0.21 (`C:\Program Files\Eclipse Adoptium\jdk-17.0.21.102-hotspot`).
- **Android Runtime:** Official Google AOSP Emulator `37.3.10.0` (`gfxstream` + WHPX) + Platform-Tools `37.0.3` + Android 14 (API 34) x86_64 system image (`runtime/android-sdk/`).
- **Reverse Engineering & Security Scanners:** REA CLI `7.2.0`, `gitleaks`.
- **Installed Competitor Baseline:** MuMuPlayer Global `6.8.24.0` (`C:\Program Files\Netease\MuMuPlayer`, 6,892.74 MB).

## Installation & Launch Guide
1. **Run from Portable Package:** Unzip `dist/aetherdroid-0.1.0-windows-x86_64-portable.zip` and run `Launch-AetherDroid.bat`.
2. **Run from Source with Full Android 14 Runtime:**
   ```powershell
   cargo build --release --workspace
   .\target\release\aetherdroidd.exe --ui-dir .\ui\dist --port 47290
   ```
   Open `http://127.0.0.1:47290` and paste the generated token from `api.token`.
3. **Run Live Android 14 Full-System E2E & APK Suite:**
   ```powershell
   .\tests\live_android14_e2e.ps1
   ```
