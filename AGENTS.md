# AGENTS.md — AetherDroid Engineering Guide

## Project Identity
- **Name:** AetherDroid (`aetherdroid`)
- **Mission:** Next-generation, modular, secure, high-performance Android emulator platform for Windows (with Linux KVM portability built into the backend trait).
- **Primary Workloads:** High-FPS Android gaming, long-duration AFK & permitted automation, high-density multi-instance orchestration, general Android apps, and Android dev/testing.

## Workspace Layout
- `crates/aetherdroid-core/` — Shared domain types, instance schema, operating modes, config, error model.
- `crates/aetherdroid-whpx/` — Native Windows Hypervisor Platform (`WinHvPlatform.dll`) VMM in Rust (zero kernel drivers, direct Linux/Android kernel boot, VirtIO-blk/console/balloon/input, vCPU affinity & throttling).
- `crates/aetherdroid-backend/` — Pluggable `VmBackend` trait + `WhpxNativeBackend` + `QemuWhpxBackend` (hardware-accelerated VirtIO-GPU/ANGLE/Vulkan full AOSP/Android-x86 runtime) + `AospEmulatorBackend`.
- `crates/aetherdroid-storage/` — Shared read-only base image layers, copy-on-write QCOW2/overlay disk management, fast cloning, snapshots, backup/export, optional AES-256-GCM instance encryption.
- `crates/aetherdroid-governor/` — Intelligent operating modes (Performance, Balanced, Eco, AFK, Multi-Instance, Custom), P/E-core & AMD CCD affinity, dynamic CPU throttling, memory ballooning/reclamation, health watchdog & crash recovery.
- `crates/aetherdroid-input/` — Low-latency keyboard/mouse/touch/multi-touch/XInput/DualSense gamepad engine, per-game keymapping profiles, swipe/gesture synthesis, input recorder/playback.
- `crates/aetherdroid-automation/` — Macro engine (loops, delays, conditionals), template-matching image recognition, optional OCR hook, scheduled tasks, webhooks, sandboxed plugin runner.
- `crates/aetherdroid-security/` — Localhost-only token-authenticated REST/IPC API, restricted ADB loopback binding, shared-folder permission boundaries, SBOM/dependency audit, zero telemetry by default.
- `crates/aetherdroid-daemon/` — Headless background orchestrator (`aetherdroidd`) that survives UI closure, manages multi-instance lifecycles, exposes localhost REST + WebSocket API.
- `crates/aetherdroid-cli/` — Full-featured CLI (`aetherdroid`) for scripting, headless control, diagnostics, and CI/benchmarking.
- `crates/aetherdroid-renderer/` — Native hardware-accelerated D3D11/Vulkan (`wgpu` + `winit`) low-latency viewport, FPS/frame-time HUD overlay, keymap overlay, multi-monitor & borderless fullscreen.
- `ui/` — Lightweight React/TypeScript management interface (compact & advanced modes, light/dark themes, multi-instance grid, macro editor, settings, real-time telemetry).
- `benchmarks/` — Reproducible competitive benchmarking harness (AetherDroid vs MuMuPlayer and other baselines).
- `tests/` — Integration, E2E, security, and soak tests.
- `docs/research/` & `docs/reverse-engineering/` — Verified competitor research and REA evidence.
- `packaging/` — Windows portable zip + MSI/NSIS/WiX installer scripts and reproducible build scripts.

## Engineering Rules
1. **Evidence before claims:** Never fabricate benchmarks, compatibility results, or reverse-engineering facts. Distinguish Verified, Observed, Inferred, and Unknown.
2. **Clean-room only:** Never copy proprietary binaries, Google proprietary services, or `libhoudini` into the repo. Support lawful, user-provided or officially licensed image/translation installation flows.
3. **Zero bloat:** No ads, no forced login, no covert telemetry, no mandatory background services when idle.
4. **Verify every milestone:** Run `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`, and live runtime/E2E tests before checkpointing.
5. **Maintain persistent docs:** Update `PROGRESS.md`, `NEXT_ACTIONS.md`, `DECISIONS.md`, `BENCHMARKS.md`, and `CHANGELOG.md` after every major milestone.
