# RELEASE_READINESS.md & FULL_SYSTEM_TEST_REPORT.md — AetherDroid v0.4.0

## Release Readiness Checklist
- [x] **12-Crate Rust Workspace:** `cargo fmt`, `clippy -D warnings`, 21/21 unit + WHPX + AetherLink tests passing, CFG (`/guard:cf`) hardened (verified via REA CLI 7.2.0).
- [x] **Native Windows Desktop Application:** Tauri 2 + React 19 + TypeScript + Vite (`aetherdroid-desktop.exe`, 28 screens, seamless auto-daemon IPC, custom icon, 80.61 kB gzipped frontend).
- [x] **Real Android 14 Runtime:** Booted 1, 2, and 3 simultaneous Android 14 x86_64 instances via WHPX + `gfxstream`, verified Vulkan 1.3.0 on physical AMD RX 9070 XT, Multi-Instance Sync `3/3`.
- [x] **Physical Hardware Lab:** Validated across AMD Ryzen 7 9700X / RX 9070 XT (AMF `479.8 fps`), Gigabyte G5 KD Intel i5-11400H / RTX 3060 (Intel VT-x WHPX `0.81 ms` + NVENC `280.0 fps`), ASUS TP3407S Intel Core Ultra 7 258V / Arc 140V (WHPX ready), physical Samsung Galaxy S22 Ultra (`AetherLink-debug.apk` launched `947 ms`, 0 crashes), and TrueNAS SCALE (read-only SSH `486 ms`).
- [x] **Distribution & Cleanup:** Windows installer (`install_aetherdroid.ps1`), runtime bootstrapper (`bootstrap_runtime.ps1`), portable zip (`11.14 MB`), compiled `AetherLink` APK (`8.34 MB`), `gitleaks git` 0 leaks, all 3 GitHub repos live & synchronized.

## Explicitly Documented External / Wall-Clock Boundaries
1. **Extended 1h–72h Wall-Clock Soak Tests:** Require actual elapsed hours; not claimed complete until elapsed.
2. **S22 Ultra Cellular WAN Test:** Phone currently in Airplane Mode + Wi-Fi; ready to execute once cellular radio is enabled.
3. **Proxmox VE:** Untouched pending explicit company-server authorization.
