# GOAL.md — AetherDroid Mission & Acceptance Criteria

## Primary Objective
Design, research, engineer, implement, benchmark, optimize, test, and deliver **AetherDroid**, a production-quality, next-generation Android emulator platform for Windows that combines the gaming capabilities of BlueStacks/GameLoop, the multi-instance & customization depth of LDPlayer/NoxPlayer, the rendering efficiency of MuMuPlayer, and the security/modularity of modern open-source virtualization (`WHPX`, `crosvm`/`VirtIO`, `QEMU-WHPX`, `ANGLE`/`Vulkan`).

## Target Workloads
1. High-performance Android gaming (low latency, high FPS, Vulkan/D3D11/ANGLE, keymapping, gamepad).
2. AFK gaming & permitted automation (headless/minimized operation, background FPS cap, dynamic CPU/RAM reclamation, crash recovery, macros, scheduling).
3. Multi-instance orchestration (shared read-only system layers, CoW overlays, batch ops, grid layouts, instance sync).
4. General-purpose Android app usage (clipboard, shared folders, drag-and-drop APK/XAPK/split-APK, camera/mic/GPS/sensor simulation).
5. Android development & testing (restricted loopback ADB, developer options, configurable root off by default, device profiles, CLI & REST API).

## Performance Targets (vs. Strongest Measured Baseline)
| Metric | Engineering Target |
|---|---|
| Cold boot time | 20–40% faster |
| Idle RAM | 25–50% lower |
| Idle CPU usage | 30–60% lower |
| AFK resource consumption | 30–60% lower |
| Multi-instance capacity | 25–100% higher |
| Application launch time | 10–30% faster |
| Gaming FPS & 1% lows | Match or exceed strongest baseline |
| Input latency & frame pacing | Match or improve on strongest baseline |
| Stability | Zero unhandled crashes across validated soak tests |
| Ads / Mandatory Telemetry | Zero |

## Definition of Done
- Functioning Android emulator with real WHPX hardware virtualization & bootable Android runtime.
- Reproducible build + usable Windows distribution package (portable & installer).
- Hardware-accelerated rendering on supported GPUs (Vulkan / D3D11 / ANGLE / SwiftShader fallback).
- Functional gaming controls, general Android app support, AFK mode, multi-instance manager, operating modes, automation, and security hardening.
- Automated unit, integration, and live runtime tests passing.
- Reproducible competitive benchmarks executed on host hardware against installed baselines (MuMuPlayer 12/15) with real measured numbers.
- Complete competitor feature matrix classifying every feature honestly.
