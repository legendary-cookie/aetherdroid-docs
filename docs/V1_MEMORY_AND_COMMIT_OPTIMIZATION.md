# AetherDroid v1.0 — Memory Allocation, Private Commit Charge & Operating Profile Optimization

**Date:** 2026-12-28  
**Hardware Reference:** AMD Ryzen 7 9700X (8C/16T), AMD Radeon RX 9070 XT 16 GB, 32 GB DDR5 (31.12 GB usable), Windows 11  
**Baseline Evidence:** Agent 4 `MULTI_INSTANCE_BENCHMARKS.md` (`QA-MI-001`) & `AFK_EFFICIENCY_REPORT.md` (`QA-AFK-001`), plus `benchmarks/v09x_afk_scaling.json`

---

## 1. Exact Anatomy of the `3.22–3.71 GB` Per-Instance Host Private Commit Charge

Independent profiling (`QA-MI-001` & `QA-AFK-001`) exposed two critical truths that earlier working-set metrics obscured:

1. **Working Set (`EmptyWorkingSet`) ≠ Memory Reclamation:**
   - Calling Win32 `K32EmptyWorkingSet` via `POST /api/v1/instances/{id}/trim` drops visible Windows Working Set from `3,216.93 MB` to `40.57 MB` (`-98.7%`), **while Private Committed Bytes remain `3,792.42 MB` (`0.00%` freed)**.
   - In the v0.9.1 8-instance `-lowram` test (`1024 MB` guest RAM, `960×540 @ 15 FPS`, `-no-audio`), net physical RAM averaged `1.60 GB/inst`, **but actual VM Private Commit was `3,224.0 MB/inst` (`25.79 GB` aggregate) and total System Commit reached `53.8 GB` (~22 GB spilled to `pagefile.sys`)**, leaving only `365.9 MB` free physical RAM.
2. **Where Every Megabyte of Private Commit Goes (per `aether-vm-x86_64.exe`):**
   - **Guest Physical RAM Reservation (`ram_mb`):** `1,536–4,096 MB`. Under WHPX + QEMU 2.12, Android 16 touches almost the entire guest physical RAM range during boot/page-cache fill, committing it upfront (`2,560 MB` configured -> `2,475.8 MB` guest `MemTotal`, of which **`1,381–1,525 MB` sits idle in `MemAvailable`** because `virtio_balloon` refcount is `0`).
   - **Host Runtime, Graphics & Translation Commit (`~1,150 MB` in full gaming mode):**
     - `libgfxstream_backend.dll` + ANGLE / Vulkan (`amdvlk64.dll`) host command pools, pipeline/shader caches, and swapchain allocations.
     - QEMU 2.12 host virtual device state, audio/camera emulation buffers, and SHM framebuffer mappings.
     - Guest Digitalis (Berberis) JIT code cache & ART dex2oat heap inside guest RAM.

---

## 2. Concrete v1.0 Engineering Fixes Implemented (Zero-VM & Launch-Path Verified)

1. **True OS Private Commit & System Commit Charge Telemetry (`DEF-PERF-001` Closed):**
   - `crates/aetherdroid-governor/src/lib.rs`: Added direct Win32 `K32GetProcessMemoryInfo` (`PROCESS_MEMORY_COUNTERS_EX.WorkingSetSize` + `.PrivateUsage`) and system-wide `K32GetPerformanceInfo` (`CommitTotal * PageSize` / `CommitLimit * PageSize`, avoiding process/job-constrained `GlobalMemoryStatusEx` values). Unavailable commit counters serialize strictly as `null` (never fabricated from virtual address space or physical+swap heuristics).
   - `crates/aetherdroid-core/src/lib.rs` & `crates/aetherdroid-daemon/src/main.rs`: Exposed `private_commit_mb` (`Option<f64>`) on `InstanceMetrics`, `host_commit` on `GET /api/v1/host`, `host_system_commit_used_mb` / `host_system_commit_limit_mb` on `GET /api/v1/profiler`, and honest `working_set_before/after_mb` + `private_commit_before/after_mb` + `private_commit_delta_mb` (`null` if either sample failed) on `POST /api/v1/instances/{id}/trim`.
   - Fixed `HostResources::estimate_max_instances_with_commit` and `sample_system_profile_with_goal` to incorporate measured system commit headroom (`CommitLimit - CommitTotal`) and return `0` when reservations or commit headroom are exhausted (removing `.max(1)` and the earlier 25% `EmptyWorkingSet` discount).
   - `crates/aetherdroid-gui/src/modals.rs`: Accurately labels `/trim` as *"Host working-set trim — Trims Windows OS working set (EmptyWorkingSet); does not shrink guest private commit"*.
2. **Real Per-Profile Launch & Commit Reductions (`crates/aetherdroid-backend/src/aether_runtime.rs`):**
   - Right-sized guest `vm.heapSize` (`192M` AFK, `256M` Eco, `384M` Balanced, `512M` Gaming) and `sdcard.size` (`128M` AFK, `256M` Eco, `512M` Balanced/Gaming).
   - Disabled unused emulated front/back cameras (`hw.camera.back=none`, `hw.camera.front=none`) when `camera_passthrough == false` and disabled `hw.audioInput=no` when `microphone_passthrough == false`.
   - Right-sized SHM v2 framebuffer slot allocation strictly to instance resolution (`required_shm_slot_size(width, height)` — e.g., `960×540` uses `~4 MiB` vs `33 MiB` for 4K).
   - Disabled Quickboot RAM snapshot staging unless explicitly enabled (`fastboot.forceColdBoot=yes`), avoiding `~3 GB` partial `ram.img` disk/commit bloat on AFK instances.

---

## 3. Canonical v1.0 Operating Profiles (`GET /api/v1/profiles`)

> **Honesty Note (Unvalidated Heuristic Projections):** The `Est. Host Private Commit` and `Projected 32 GB Density` columns below are **unvalidated planning heuristics** derived from prior v0.9.1 measurements and configured guest RAM budgets — NOT yet verified by live multi-instance runs on the `release/v1.0-integration` candidate (pending the user-approved non-gaming hardware test window).

| Profile | Mode | vCPU | Guest RAM | Resolution / FPS | Audio | Headless | `vm.heapSize` / `sdcard` | Unvalidated Est. Host Private Commit | Unvalidated Projected 32 GB Density |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Gaming** | `performance` | 4 | `4,096 MB` | `1920×1080 @ 60–120` | Yes | No | `512M / 512M` | `~5,246 MB` *(est.)* | 1–4 instances *(est.)* |
| **Balanced** | `balanced` | 4 | `3,072 MB` | `1280×720 @ 60` | Yes | No | `384M / 512M` | `~4,122 MB` *(est.)* | 4–6 instances *(est.)* |
| **Eco** | `eco` | 2 | `2,048 MB` | `1280×720 @ 30` | Yes | No | `256M / 256M` | `~2,948 MB` *(est.)* | 6–8 instances *(est.)* |
| **AFK** | `afk` | 2 | `1,536 MB` | `960×540 @ 15` | No | Yes | `192M / 128M` | `~2,286 MB` *(est.)* | 8–10 instances *(est., requires active balloon)* |

---

## 4. Next-Stage True Commit-Reduction Engineering (Requires VMM Upgrade / Non-Gaming HW Window)

To break below `~1.5 GB` **actual Private Commit** per Android instance (matching or beating MuMuPlayer / LDPlayer without sacrificing real app compatibility):
1. **Active `virtio-balloon` + Windows `VirtualAlloc(MEM_RESET)` / `DiscardVirtualMemory` (`crosvm` WHPX target):** Reclaims the `1.38–1.52 GB` of idle `MemAvailable` sitting inside every booted Android guest back to Windows commit charge rather than paging to `pagefile.sys`.
2. **Android 12 Lightweight Guest Image (`AetherOS 12 Lite`):** Android 16 (`API 36`) base `system_server` + ART + SystemUI consumes ~`950 MB` guest RSS even idle; an Android 11/12 stripped AFK image cuts base guest RSS by `~350–450 MB` per VM before any app launches.
3. **Headless GPU-Free AFK Graphics Suspension:** Pause/release host `gfxstream` swapchains & shader pools when an AFK instance has zero attached local or AetherLink viewers, attacking the `~1.15 GB` per-VM host runtime overhead directly.
4. **Apples-to-Apples Competitor Comparison Plan:** Once a user-approved non-gaming window opens, Agent 4 will benchmark **identical workloads** (`1×`, `2×`, `4×`, and safe max density; same resolution, FPS, and active 3D/2D apps — measuring Private Commit, Working Set, System Commit, Free Physical RAM, CPU %, 1% low FPS) against MuMuPlayer Global and LDPlayer 14 under `docs/V1_CONTROLLED_HARDWARE_VALIDATION_PLAN.md`.
