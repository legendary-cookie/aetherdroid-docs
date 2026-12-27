# AetherDroid — Next-Generation Modular Android Emulator

AetherDroid is a high-performance, zero-driver, ad-free, modular Android emulator platform engineered in Rust for Windows 10/11 (with Linux KVM portability built into its backend abstraction).

## Why AetherDroid?
- **Zero Ring-0 Drivers:** Runs directly on Microsoft's **Windows Hypervisor Platform (`WinHvPlatform.dll` / WHPX)** — fully compatible with Windows 11 VBS/HVCI, Secure Boot, WSL2, and Docker Desktop.
- **Pluggable Virtualization Backends:** Includes a native Rust WHPX VMM (`aetherdroid-whpx`) and a full hardware-accelerated `QemuWhpxBackend` (VirtIO-GPU / Vulkan / ANGLE / SwiftShader fallback + QMP + loopback ADB).
- **Strict Daemon/UI Separation:** `aetherdroidd` runs headlessly and keeps AFK and multi-instance workloads running at 0 UI RAM overhead when the management UI is closed.
- **6 Intelligent Operating Modes:** Performance, Balanced, Eco, AFK, Multi-Instance, and Custom — with live Windows CPU P/E-core & AMD CCD affinity, priority scheduling, and working-set RAM trimming.
- **Copy-on-Write Multi-Instance Storage:** Shared read-only Android system images with sparse CoW overlays (`qcow2` / native sparse CoW), sub-millisecond cloning, snapshots, ZIP backup/export, and optional AES-256-GCM vault encryption.
- **Gaming & Permitted Automation:** Per-game keymapping profiles, mouse-look, analog stick dead-zone filtering, structured macro AST (loops, delays, conditionals, webhooks), pure-Rust template-matching image recognition (zero OpenCV bloat), and permission-sandboxed plugins.
- **Zero Ads · Zero Forced Login · Zero Telemetry:** Localhost-only (`127.0.0.1`) API with 256-bit bearer token authentication, loopback-only ADB, shared-folder ACLs, and Control Flow Guard (`/guard:cf`) hardened binaries.

## Quick Start
```powershell
# 1. Verify host WHPX & hardware capabilities
.\aetherdroid.exe doctor

# 2. Run a live hardware WHPX x86_64 guest self-test
.\aetherdroid.exe whpx-test --iterations 5

# 3. Start the headless daemon + lightweight management UI
.\aetherdroidd.exe --ui-dir .\ui\dist --port 47290
# Open http://127.0.0.1:47290 and paste the generated bearer token from api.token

# 4. Run reproducible benchmarks
.\benchmarks\run_benchmarks.ps1
```

## Prerequisites
- Windows 10/11 x64 with **Windows Hypervisor Platform** enabled (`WinHvPlatform.dll`).
- Hardware virtualization enabled in BIOS (AMD-V / Intel VT-x).
- Optional for full Android 12–15 3D system image booting: `qemu-system-x86_64` (WHPX-enabled), `adb` (Google Android SDK Platform-Tools), and an open-source AOSP / Android-x86 / BlissOS system image.
