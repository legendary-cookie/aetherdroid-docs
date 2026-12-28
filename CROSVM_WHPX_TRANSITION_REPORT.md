# `crosvm` (BSD-3-Clause) Windows WHPX Transition Report

**Date:** 2026-12-28  
**Upstream Baseline:** `google/crosvm` @ `e300759657bc973f007c185acfbdec452f1b0732` (BSD-3-Clause)  
**Target Architecture:** Option C from `docs/V1_LICENSING_ARCHITECTURE_DECISION.md`

## 1. Windows Native Build Feasibility (Verified)
- Cloned `google/crosvm` into isolated workspace `aether-crosvm-src` with `third_party/minijail` and `third_party/vmm_vhost`.
- Executed `cargo build --release --features "whpx,balloon,gpu" --no-default-features` on Windows 11 (`rustc 1.88.0-x86_64-pc-windows-msvc`).
- **Result:** **PASS (`exit code 0`, `Finished release profile` in 1m 08s)** -> `target\release\crosvm.exe` (`7,163,904` bytes, SHA-256 `16671EFFAA025C9995E546E39DAF328CDF65F6CB4341E18D3074BAB8F05D93D3`). Verified all CLI flags against `crosvm.exe run --help` (`virgl_renderer` / `gfxstream` C/C++ backend features remain to be enabled when their native libraries are staged).

## 2. Opt-In `crosvm_runtime` Launch-Spec & Preflight Prototype
- Added `crates/aetherdroid-backend/src/crosvm_runtime.rs` implementing:
  - `CrosvmGpuMode` (`SoftwareVirgl` via `virglrenderer` for Safe Software QA; `GfxstreamVulkan` for FFMPEG-free `gfxstream`).
  - `CrosvmLaunchSpec::build_args()` generating `--hypervisor whpx --balloon-page-reporting --gpu ... --block ... --vsock ...` (ballooning is enabled by default in `crosvm @ e300759`).
  - `preflight_crosvm_launch()` enforcing `LabCoordinator::open_default()?.status()` fail-closed checks (Driver Hold / Emergency Stop) and binary existence checks.
  - 3/3 unit tests passing (`cargo test -p aetherdroid-backend --lib crosvm_runtime`).
- **Default Backend Policy:** `aether-runtime` remains the internal source-build baseline; `crosvm` remains opt-in until live AetherOS VirtIO guest boot (`virtio-gpu` + `virtio-balloon` + `virtio-snd` + `vsock`) is demonstrated end-to-end.
