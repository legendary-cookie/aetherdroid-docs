# BLOCKERS.md — Active & Resolved Blockers

## Active Blockers
- None currently blocking progress.

## Watchlist / Environmental Constraints
1. **Android System Images & Proprietary ARM Translation (`libhoudini`):**
   - **Constraint:** Google Play Services (GMS) and Intel `libhoudini` are proprietary and cannot be redistributed in AetherDroid.
   - **Mitigation:** Separate system image management from host runtime. Support official open-source AOSP / Android-x86 / BlissOS images, official `libndk_translation` / user-provided compliant translation layers, and user-initiated lawful GMS/microG installation flows.
2. **QEMU / Android SDK Platform-Tools not yet in PATH:**
   - **Status:** `adb` and `qemu-system-x86_64` were not on PATH during initial probe (`winget` and `choco` are available, plus MuMu's `adb` exists for MuMu benchmarking only).
   - **Mitigation:** Install official QEMU for Windows and official Google Android SDK Platform-Tools (`adb`) cleanly for testing/bundling options, and also implement our native `aetherdroid-whpx` Rust VMM with zero external hypervisor dependencies.
