# DECISIONS.md — Architecture Decision Records (ADRs)

## ADR-001: Native Rust Workspace for All Core Services & VMM
- **Status:** Accepted
- **Context:** Legacy emulators (MuMuPlayer, BlueStacks, LDPlayer, Nox) bundle hundreds of megabytes of C++/Qt5/CEF/Poco/OpenCV DLLs, often duplicated across multiple subdirectories (e.g., MuMuPlayer's 6.89 GB install duplicates Qt5, QCefView, OpenCV, and Poco across `nx_main`, `nx_device\12.0\shell`, and `nx_device\15.0\shell`).
- **Decision:** Build the entire core platform (`aetherdroid-core`, `aetherdroid-whpx`, `aetherdroid-storage`, `aetherdroid-governor`, `aetherdroid-backend`, `aetherdroid-input`, `aetherdroid-automation`, `aetherdroid-security`, `aetherdroid-daemon`, `aetherdroid-cli`, `aetherdroid-renderer`) in a single Rust Cargo workspace.
- **Consequences:** Single-digit MB daemon footprint, zero GC frame-time spikes, compile-time memory safety, and zero duplicated runtime DLL trees.

## ADR-002: Zero-Driver Windows Hypervisor Platform (WHPX) Virtualization
- **Status:** Accepted
- **Context:** VirtualBox-derived emulators (MuMuPlayer `MuMuVMMDrv.sys`, LDPlayer, Nox) install custom ring-0 kernel drivers that conflict with Windows 11 VBS/HVCI/Core Isolation or require Hyper-V workarounds. Host probe verified `WinHvPlatform.dll` is live (`WHvCapabilityHypervisorPresent = 1`).
- **Decision:** Use WHPX (`WinHvPlatform.dll`) exclusively for hardware virtualization. Implement both a direct Rust WHPX VMM (`aetherdroid-whpx`) and a pluggable `QemuWhpxBackend` (`-accel whpx,kernel-irqchip=off`) behind a unified `VmBackend` trait.
- **Consequences:** Zero custom kernel drivers, full Windows 11 security compliance, coexistence with WSL2/Docker/HVCI, and a clean seam for a future Linux `KvmBackend`.

## ADR-003: Strict Daemon/UI Separation & Lightweight Management UI
- **Status:** Accepted
- **Context:** Running AFK or 10+ multi-instance workloads suffers when the management UI holds Chromium/Qt/QML processes in memory for every window.
- **Decision:** Run `aetherdroidd` as a headless local daemon exposing a token-authenticated `127.0.0.1` REST + WebSocket API. Serve a lightweight compiled TypeScript/Vite SPA directly from the daemon (opened in native WebView2 or browser) while individual game viewports use a native `wgpu` renderer (`aetherdroid-renderer`) that can be detached or closed completely in AFK/headless mode.
- **Consequences:** Zero UI RAM overhead during headless/AFK runs; instant CLI, scripting, and external tool integration.

## ADR-004: Copy-on-Write Shared Base Image Architecture
- **Status:** Accepted
- **Context:** Cloning full 4–8 GB disk images per instance wastes SSD capacity and slows instance creation.
- **Decision:** Keep Android system images strictly read-only in a content-addressed `images/` store. Every instance mounts a lightweight CoW overlay (`qcow2` backing file or sparse diff layer) for `/data` and runtime state, supporting near-instant cloning and point-in-time snapshots.
- **Consequences:** Sub-second instance creation/cloning and dramatic disk savings at high multi-instance counts.

## ADR-005: Clean-Room Policy for System Images, GMS, and ARM Translation
- **Status:** Accepted
- **Context:** Redistributing Google Mobile Services (GMS) or Intel `libhoudini` violates licensing terms.
- **Decision:** Separate Android system images from AetherDroid binaries. Support open-source AOSP / Android-x86 / BlissOS images out of the box, and provide documented, user-initiated import/profile hooks for legally obtained images, `libndk_translation`, or microG/user-licensed GMS packages.
- **Consequences:** 100% clean-room licensing compliance with zero proprietary redistribution risk.
