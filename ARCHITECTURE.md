# ARCHITECTURE.md — AetherDroid System Architecture

## 1. Design Philosophy
AetherDroid is engineered from first principles to eliminate the four structural bottlenecks found in legacy Windows Android emulators (BlueStacks, LDPlayer, NoxPlayer, GameLoop, MuMuPlayer):
1. **Ring-0 Driver & Hyper-V Conflicts** → Eliminated by using Microsoft's **Windows Hypervisor Platform (`WinHvPlatform.dll` / WHPX)** natively. Zero unsigned/custom kernel drivers, full compatibility with Windows 11 VBS/HVCI, Secure Boot, WSL2, and Docker Desktop.
2. **Monolithic UI + VM Coupling & Chromium/Qt Bloat** → Strict process separation: a lightweight native Rust background daemon (`aetherdroidd`) owns all VM lifecycles, storage, scheduling, and automation, continuing headless/AFK execution even when the UI is closed. Zero ads, zero CEF bloat inside the VM runtime, zero duplicated Qt/OpenCV/Poco DLL trees.
3. **Static Resource Waste in Multi-Instance & AFK Workloads** → Shared read-only base system images + Copy-on-Write (CoW) QCOW2/overlay storage, plus an active **Resource Governor** (`aetherdroid-governor`) that dynamically manages Windows Job Objects, P/E-core & AMD CCD CPU affinity, background FPS caps, memory working-set trimming/ballooning, and idle audio suspension.
4. **Insecure Default Exposure & Opaque Telemetry** → Localhost-only (`127.0.0.1`) APIs with cryptographic bearer tokens, loopback-only ADB binding, explicit shared-folder ACLs, optional AES-256-GCM instance storage encryption, and zero telemetry by default.

## 2. Layered Modular Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Presentation & Control Layer                      │
│  ┌─────────────────────┐  ┌───────────────────┐  ┌───────────────────┐  │
│  │ aetherdroid-ui      │  │ aetherdroid-cli   │  │ External Tools /  │  │
│  │ (Lightweight Web/   │  │ (Headless CLI,    │  │ REST/WS Clients   │  │
│  │  Desktop Manager)   │  │  Scripts, CI)     │  │ (Bearer Auth)     │  │
│  └──────────┬──────────┘  └─────────┬─────────┘  └─────────┬─────────┘  │
└─────────────┼───────────────────────┼──────────────────────┼────────────┘
              │ Localhost HTTP/WS + Auth Token (127.0.0.1)   │
┌─────────────▼───────────────────────▼──────────────────────▼────────────┐
│                   aetherdroid-daemon (aetherdroidd)                     │
│  ┌──────────────────┐ ┌──────────────────┐ ┌─────────────────────────┐  │
│  │ Instance Manager │ │ Resource Governor│ │ Automation & Macro Eng. │  │
│  │ (Lifecycle,      │ │ (Perf/Bal/Eco/   │ │ (Recorder, Loops, Cond, │  │
│  │  Groups, Sync,   │ │  AFK/Multi/Cust, │ │  Template Match, OCR,   │  │
│  │  Templates,      │ │  Affinity, Trim, │ │  Scheduler, Webhooks,   │  │
│  │  Grid Layouts)   │ │  Watchdog)       │ │  Sandboxed Plugins)     │  │
│  └────────┬─────────┘ └────────┬─────────┘ └────────────┬────────────┘  │
│  ┌────────▼─────────┐ ┌────────▼─────────┐ ┌────────────▼────────────┐  │
│  │ Storage Engine   │ │ Security Layer   │ │ Input & Gaming Engine   │  │
│  │ (RO Base Layers, │ │ (Auth, ADB Gate, │ │ (Keymap, Mouse Aim,     │  │
│  │  CoW Overlays,   │ │  Folder ACLs,    │ │  Multi-Touch, XInput/   │  │
│  │  Snapshots,      │ │  AES-256-GCM,    │ │  DualSense, Profiles)   │  │
│  │  Import/Export)  │ │  Audit Logs)     │ │                         │  │
│  └────────┬─────────┘ └────────┬─────────┘ └────────────┬────────────┘  │
└───────────┼────────────────────┼────────────────────────┼───────────────┘
            │                    │                        │
┌───────────▼────────────────────▼────────────────────────▼───────────────┐
│                 Pluggable Hypervisor & Runtime Layer                     │
│                       (trait VmBackend)                                  │
│  ┌──────────────────────────────┐  ┌──────────────────────────────────┐ │
│  │ WhpxNativeBackend            │  │ QemuWhpxBackend                  │ │
│  │ (aetherdroid-whpx)           │  │ (Full Android 12–15 x86_64/ARM   │ │
│  │ - Direct WinHvPlatform.dll   │  │  via WHPX + VirtIO-GPU/ANGLE/VK  │ │
│  │ - Zero kernel drivers        │  │  + VirtIO-blk/net/snd/input +    │ │
│  │ - Direct x86_64 kernel boot  │  │  QMP + Loopback ADB + CoW QCOW2) │ │
│  │ - Real vCPU/GPA/IO/MMIO loop │  │                                  │ │
│  └──────────────────────────────┘  └──────────────────────────────────┘ │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
┌─────────────────────────────────▼───────────────────────────────────────┐
│                Hardware-Accelerated Viewport Layer                       │
│  aetherdroid-renderer (wgpu D3D12/Vulkan/DX11 + winit)                  │
│  - Sub-frame pacing & VSync/FreeSync control                            │
│  - Zero-bloat FPS / 1% low / frame-time HUD overlay                     │
│  - Interactive keymap overlay, borderless fullscreen, multi-monitor     │
└─────────────────────────────────────────────────────────────────────────┘
```

## 3. Technology Stack Selection & Rationale
| Layer | Chosen Stack | Alternatives Evaluated | Selection Rationale |
|---|---|---|---|
| Core Daemon, VMM, Storage, Governor, Security, Input, Automation, CLI | **Rust (Edition 2021, MSVC)** | C++, Go, C# | Memory safety without GC pauses (critical for frame-time consistency and VMM security), direct zero-cost FFI to `WinHvPlatform.dll` and Win32 APIs, single static native binaries, fast startup, tiny RSS footprint (~8–15 MB vs 200+ MB for Electron/Qt+CEF). |
| Native Hypervisor Engine | **Windows Hypervisor Platform (`WinHvPlatform.dll`)** | Custom ring-0 driver (VirtualBox fork), Hyper-V PowerShell | Zero ring-0 driver attack surface, coexists cleanly with VBS/HVCI/Secure Boot/WSL2/Docker, direct vCPU & GPA control from user mode. |
| Production Android 3D Runtime | **Pluggable `VmBackend`: `WhpxNativeBackend` + `QemuWhpxBackend` (VirtIO-GPU/ANGLE/Vulkan)** | Pure from-scratch 3D GPU translator, VirtualBox, WSL/Waydroid | `WhpxNativeBackend` provides native zero-dependency WHPX kernel virtualization; `QemuWhpxBackend` provides immediate full Android 12–15 + VirtIO-GPU/Vulkan/ANGLE compatibility with clean-room open-source components and full QMP/ADB control. |
| Hardware-Accelerated Viewport | **Rust `wgpu` (Vulkan/DX12) + `winit`** | Qt5+QCefView, SDL2-only, Electron | Direct GPU presentation on AMD/NVIDIA/Intel without vendor lock-in, tiny binary, native frame-time telemetry, zero browser engine overhead. |
| Management Interface (`ui/`) | **Lightweight TypeScript + Vite + Vanilla/React SPA served by `aetherdroidd` (or WebView2 wrapper)** | Qt5/Qt6 (150+ MB DLLs), Electron (200+ MB RAM) | Zero duplicated runtime DLLs, instant load, runs in native Edge WebView2 or any local browser, strict UI/daemon decoupling so closing the UI leaves all AFK/multi-instance VMs running at 0 UI RAM overhead. |
| Future Linux Portability | **`VmBackend` trait (`KvmBackend` ready)** | Windows-only hardcoded calls | All OS-specific code (WHPX, Job Objects, XInput) is isolated behind clean traits (`VmBackend`, `ProcessGovernor`, `InputCapture`). |

## 4. Key Architectural Invariants
1. **Daemon/UI Separation:** `aetherdroidd` owns all VM handles, storage locks, and automation schedulers. Closing the UI frees 100% of UI memory while VMs continue running uninterrupted.
2. **Read-Only Shared Base Images:** All instances derived from an Android image share one immutable base image file. Per-instance writes go to a sparse Copy-on-Write overlay (`overlay.qcow2` / `overlay.raw`), cutting disk footprint per clone from ~4–8 GB to ~10–50 MB initially.
3. **Loopback-First Security:** Management REST/WS API binds to `127.0.0.1` with a 256-bit random bearer token stored with user-only ACLs. Guest ADB ports bind strictly to `127.0.0.1:<port>` (never `0.0.0.0`) unless explicitly authorized.
4. **Clean-Room Licensing:** No proprietary emulator binaries, no bundled Google Play Services, and no bundled Intel `libhoudini`. Android system images and optional user-authorized components are downloaded/imported separately by the user.
