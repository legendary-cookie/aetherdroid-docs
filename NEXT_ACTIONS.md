# NEXT_ACTIONS.md — Immediate Executable Tasks

1. Parse REA JSON outputs in `docs/reverse-engineering/rea-evidence/` and write `docs/reverse-engineering/mumuplayer-rea-report.md`.
2. Write `docs/research/competitor-landscape.md`, `FEATURE_MATRIX.md`, `ARCHITECTURE.md`, and `DECISIONS.md`.
3. Check & provision open-source QEMU-WHPX + official Android platform-tools (`adb`) + AOSP/Android-x86 bootable system image for live Android runtime validation (keeping external images strictly separated from the AetherDroid repo).
4. Scaffold the Rust workspace (`Cargo.toml` + core crates: `aetherdroid-core`, `aetherdroid-whpx`, `aetherdroid-storage`, `aetherdroid-governor`, `aetherdroid-backend`, `aetherdroid-input`, `aetherdroid-automation`, `aetherdroid-security`, `aetherdroid-daemon`, `aetherdroid-cli`, `aetherdroid-renderer`).
5. Implement and live-test `aetherdroid-whpx` (native `WinHvPlatform.dll` partition creation, GPA memory mapping, vCPU execution, real x86_64 guest payload & Linux kernel boot).
6. Implement and live-test `QemuWhpxBackend` booting a real Android x86_64 image with VirtIO-GPU/ANGLE/Vulkan + ADB + CoW overlays.
