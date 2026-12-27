# COMPATIBILITY.md — Platform, Hardware & Android Runtime Compatibility

## 1. Host Platform Support
| Component | Status | Verified Hardware / OS |
|---|---|---|
| Windows 11 Pro (Build 26300) + WHPX | **Verified** | AMD Ryzen 7 9700X (8C/16T), 31.1 GB RAM, AMD Radeon RX 9070 XT |
| Windows 10/11 Intel VT-x + WHPX | **Supported** | Hybrid P/E-core affinity policy implemented in `aetherdroid-governor` |
| Windows 11 VBS / HVCI / Secure Boot / WSL2 | **Verified** | Coexists cleanly; zero ring-0 drivers |
| Linux KVM | **Architecture Ready** | Isolated behind `BackendKind::Kvm` and OS-gated FFI modules |

## 2. Graphics Backend Fallback Matrix
- `Auto` → `Vulkan` → `Direct3D 11` → `ANGLE` → `OpenGL ES` → `SwiftShader` (software fallback).
- Vendor-neutral design supporting AMD, NVIDIA, and Intel GPUs.

## 3. Android Runtime & Package Compatibility
| Feature | Support Level | Notes |
|---|---|---|
| x86 / x86_64 Android Apps | Native WHPX | Full hardware virtualization speed |
| ARM / ARM64 Apps | Via User-Installed Translation | Supports `libndk_translation` / user-supplied compliant translation layers |
| `.apk` / `.xapk` / `.apkm` / Split-APK | **Implemented** | Native ZIP unpacker + `adb install-multiple` in `aetherdroid-backend` |
| Android 12 / 13 / 14 / 15 System Images | **Supported** | Managed independently in `images/` read-only registry |
