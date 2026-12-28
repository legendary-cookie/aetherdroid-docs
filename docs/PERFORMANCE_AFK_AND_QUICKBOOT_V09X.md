# AetherDroid v0.9.x — Performance, 1×–8× AFK Scaling & Quickboot Engineering Report

## 1. Benchmark Platform

- **CPU:** AMD Ryzen 7 9700X (8 cores / 16 threads)
- **GPU:** AMD Radeon RX 9070 XT 16 GB (Adrenalin `26.12.1`, OpenGL 4.5 / Vulkan 1.4.367 / AMD AMF)
- **RAM:** 32 GB DDR5 (`31,862.3 MB` usable)
- **OS:** Windows 11 with WHPX (`WinHvPlatform.dll`)
- **Runtime:** Independent source-built `aether-vm-x86_64.exe` + `AetherOS 16` (`6.12.38-android16-aetheros+`, `virtio_balloon.ko` active, SELinux `Enforcing`, Berberis IR checks ON)

## 2. `-lowram` Memory Optimization & 1× / 2× / 4× / 8× Simultaneous AFK Scaling

### Architectural Improvements Implemented in v0.9.x
- **Bypassing the 2560 MB Android 14+ CDD RAM Floor:** `aether_runtime.rs` now passes `-lowram` whenever `cfg.ram_mb < 2560`, allowing genuine `1024 MB` and `1536 MB` guest RAM allocations (`MemTotal = 991,524 kB` / `~968 MB` inside Android 16 instead of silently clamping up to 2560 MB).
- **Source-Built `virtio_balloon.ko`:** Compiled `CONFIG_VIRTIO_BALLOON=m` from pinned Linux 6.12.38 source and confirmed `virtio_balloon` auto-loads on every single booted instance (`balloon_loaded: true` across all 8/8 instances).
- **AFK Profile Tuning:** `960×540 @ 160 DPI`, `15 FPS` cap, `-no-audio`, `2 vCPU`, shared read-only `system.img` base with per-instance userdata overlay.

### Measured Scaling Ladder (`benchmarks/v09x_afk_scaling.json`, PID-Scoped)

*Baseline before launching any AFK instances:* Host RAM used `18,666.8 MB / 31,862.3 MB` (`13,195.5 MB` free), `aetherdroidd.exe` daemon WS **`23.6 MB`** (`< 30 MB` target).

| Tier | Booted | Tier Boot Time | Net Host Physical RAM Delta | Net Host RAM / Inst | Sum VM Working Set (WS / Inst) | Sum VM Private Commit (PM / Inst) | Total System Commit | Host CPU % | Guest `MemTotal` / `MemAvailable` | `virtio_balloon` |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | :--- | :---: |
| **1× AFK (`1024 MB`)** | **1 / 1** | 53.0 s *(first-boot userdata init)* | +3,386.8 MB | 3,386.8 MB | 2,557.2 MB (2,557.2) | 3,149.2 MB (3,149.2) | 33,241 MB | 38.6% | `968 MB` / `228 MB` | **Loaded** |
| **2× AFK (`1024 MB`)** | **2 / 2** | 27.2 s | +3,845.5 MB | 1,922.8 MB | 5,144.7 MB (2,572.4) | 6,317.4 MB (3,158.7) | 33,340 MB | **4.3%** | `968 MB` / `212–242 MB` | **2 / 2** |
| **4× AFK (`1024 MB`)** | **4 / 4** | 36.3 s | **+6,059.7 MB** | **1,514.9 MB** | 10,461.7 MB (2,615.4) | 12,985.8 MB (3,246.4) | 35,095 MB | **14.3%** | `968 MB` / `196–249 MB` | **4 / 4** |
| **8× AFK (`1024 MB`)** | **8 / 8** | 53.1 s | **+12,829.6 MB** | **1,603.7 MB** | 17,853.2 MB (2,231.6) | 25,792.1 MB (3,224.0) | 53,809 MB | **34.7%** | `968 MB` / `199–259 MB` | **8 / 8** |

### Honest Physical Memory vs Commit Charge Analysis
We explicitly distinguish **physical host RAM consumption** from **virtual commit charge**:
1. **Net physical host RAM scales to `1.51 GB / instance` at 4× and `1.60 GB / instance` at 8×** on our 32 GB workstation — hitting the `< 1.5–2.0 GB` lightweight AFK physical RAM target and sustaining **8 simultaneous live Android 16 instances** cleanly (`34.7%` total CPU, `0` crashes, all `8/8` responsive over ADB).
2. **Per-process Private Commit (`~3.22 GB / instance` under `-gpu host`)** remains higher than guest `MemTotal` (`968 MB`) because each `-gpu host` VM process maps:
   - `1,024 MB` guest RAM,
   - `~1.0–1.2 GB` host AMD OpenGL 4.5 + Vulkan 1.4 driver private heaps (`amdvlk64.dll` / `atio6axx.dll`),
   - `~512 MB` `goldfish_address_space` PCI BAR & gfxstream staging buffers, and QEMU/gRPC/netsim runtime overhead.
   - Under `-gpu angle_indirect` (headless Lavapipe, verified earlier), `1024 MB -lowram` dropped per-process WS to **`1,556 MB`** and Private Commit to **`2,191 MB`** (eliminating the `~1.0 GB` AMD driver overhead), proving the remaining `~1 GB` delta is host GPU driver per-process allocation.
3. **Maximum Sustainable Density on 32 GB DDR5:**
   - **Estimated continuous production AFK density (engineering inference):** **4–6 simultaneous instances** *(interpolated from the measured 4× tier `+6.06 GB` net physical RAM and 8× tier `+12.83 GB`; neither a 6× tier nor multi-hour paging stability was directly measured)*.
   - **Maximum verified short-duration peak density:** **8 simultaneous instances** (`8/8` booted and responsive, `365.9 MB` free physical RAM / `53.8 GB` system commit — short-duration peak-density test establishing boot feasibility, not multi-hour operating stability; requires pagefile headroom and leaves minimal margin for foreground apps).

## 3. Opt-In Safe RAM-State Quickboot Audit (`benchmarks/v09x_microg_quickboot.json`)

### What Was Engineered & Hardened
1. **Runtime Opt-In Switch (`aether-runtime`):** Patched `android-qemu2-glue/main.cpp` and `main-common.c` (and mirrored identically in `scripts/apply-aether-patches.py`, verified byte-for-byte via `scripts/verify-patch-parity.ps1`) so exact `AETHER_ENABLE_QUICKBOOT=1` (`strcmp(..., "1") == 0`) unlocks QCOW2 userdata + `FastSnapshotV1` + `QuickbootFileBacked`, while preserving single-RAW cold boot by default when unset.
2. **Rust Lifecycle Hardening (`aether_runtime.rs`):**
   - Added `InstanceConfig.quickboot_enabled` (default `false`) and `POST /api/v1/instances/{id}/config` toggle with explicit offline mode transition (`transition_quickboot_mode`: rejects live toggling, invalidates RAM snapshots on any toggle, and transactionally flattens QCOW2 userdata back to sparse raw when disabling Quickboot).
   - Explicitly scrubs `AETHER_ENABLE_QUICKBOOT` (`.env_remove`) on cold-boot launches and validates `AETHER_EMU_EXTRA_FEATURES` against a strict developer allowlist (128-byte cap, rejecting `EncryptUserData` or unknown overrides).
   - Implemented cryptographic SHA-256 fingerprint (`compute_quickboot_fingerprint`, schema `v2:`) hashing `aether-vm-x86_64.exe`, `libgfxstream_backend.dll`, `kernel-ranchu`, `ramdisk.img`, `system.img`, and `VerifiedBootParams.textproto`, plus encryption flag, effective features, edition, RAM, vCPUs, GPU mode, display geometry, `-lowram`, and per-AVD `userdata_generation` (bumped on every offline disk restore and mode toggle).
   - Fail-closed invalidation & positive stop commit (`prepare_quickboot_state` + `finalize_quickboot_on_stop`): propagates directory removal/quarantine errors, never commits fingerprint eligibility pre-launch, and requires `status.success()` + non-empty `snapshots/default_boot/snapshot.pb` + clean VM log before clearing `.aether-quickboot-in-progress`; abnormal exits, timeouts, forced kills, or failed saves erase/quarantine partial `snapshots/default_boot` (including orphaned `ram.img`) and keep the sentinel armed.
   - Verified in unit tests (`extra_features_allowlist_rejects_disallowed_and_oversized_overrides`, `quickboot_fingerprint_hashes_artifacts_and_covers_all_inputs`, `quickboot_lifecycle_requires_positive_save_and_handles_mode_transitions`) and live crash-kill test (`crash_sentinel_detected: true`, `crash_fallback_cold_boot_sec: 17.48 s`, `crash_fallback_userdata_ok: true`).

### Honest Live Finding on WHPX + Android 16 Vulkan Snapshot Save
- **With `VulkanSnapshots` disabled:** Upstream `qemu-vm-operations-impl.cpp:239` explicitly skips saving RAM state with `Reason: UNSUPPORTED_VK_APP` because Android 16 `SurfaceFlinger` creates active Vulkan devices at boot.
- **With `VulkanSnapshots` explicitly enabled (`quickboot_enabled: true`, raw run recorded in `benchmarks/v09x_microg_quickboot.json`):** `aether-vm-x86_64.exe` attempted RAM snapshot save during the `14.75 s` stop window, logged `USER_WARNING | The emulator was unable to save default_boot and will now erase it`, left an incomplete `ram.img` (`3,072.1 MB`, without `snapshot.pb`) with `sentinel_cleared_on_clean_stop: false`, and forced a safe cold-boot fallback on subsequent starts (`19.45 s` and `18.03 s`, userdata marker preserved). Our subsequent `finalize_quickboot_on_stop` hardening in `aether_runtime.rs` now actively erases/quarantines such partial `default_boot` directories (`ram.img`) whenever `snapshot.pb` is missing or the VM log reports save failure, so orphaned 3 GB `ram.img` files no longer accumulate on disk.
- **Resulting Measured Boot Times:**
  - Cold boot (default `-no-snapshot`): **15.5–17.3 s** (meets `< 25 s` cold-boot target comfortably!).
  - Opt-in Quickboot fallback cycles: **17.5–19.5 s** (verified persistence of the `/data/local/tmp/qb_marker.txt` test marker across normal stops and simulated hard kill: `warm_resume_1_marker_ok: true`, `warm_resume_2_marker_ok: true`, `crash_fallback_userdata_ok: true`; **< 10 s RAM-state warm resume is NOT yet achieved** on WHPX + Android 16 Vulkan and is honestly documented as an open v1.0 VMM/WHPX state-migration item rather than claimed prematurely).
