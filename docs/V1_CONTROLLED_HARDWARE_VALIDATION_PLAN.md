# AetherDroid v1.0 — Controlled Hardware Validation Plan (For Agent 4 Independent QA)

**Date:** 2026-12-28  
**Target Workstation:** AMD Ryzen 7 9700X (8C/16T), AMD Radeon RX 9070 XT 16 GB, 32 GB DDR5, Windows 11  
**Mandatory Prerequisite:** Explicit user-approved **non-gaming testing window** (`aether-lab status --json` shows `active_gaming_processes: []`, `emergency_stop_active: false`, `running_aether_vms: []`, `running_third_party_emulators: []`).

---

## Phase 0 — Preflight & Workspace Isolation Gate (Zero VM)
1. Confirm exact candidate commit SHAs & release binary SHA-256 hashes match `docs/V1_INTEGRATION_HANDOFF_AGENT4.md`.
2. Run `aether-lab scan-workspaces --root <WORKSPACES_ROOT> --json` to verify no stale/quarantined runtime binary is active.
3. Run `aether-lab check-driver-events --hours 24 --arm-hold --json` to establish a clean Windows Event Log baseline (`Kernel-Power 41`, `EventLog 6008`, `Display 4101`, `amdkmdag`/`amdwddmg`).
4. Run all 4 zero-VM suites first (`verify_v092_zero_vm_regressions.py`, `run_agent4_zero_vm_suite.py`, `verify_def_rt_003_004_compat.py --verify-contracts`, `verify_v10_strict_compat.py --verify-contracts`) and confirm 100% PASS before starting any VM.

---

## Phase 1 — Validated Software-Rendered Guest Gate (`safe_software_qa`, 0% Host GPU)
1. Start an isolated `aetherdroidd.exe --graphics-policy safe_software_qa --tls-port <p+1>`.
2. Launch 1 `AetherOS 16` VM via `POST /api/v1/lab/instances/{id}/start` (`graphics_policy: "safe_software_qa"`).
3. Verify via `aether-lab audit-vm-dlls --pid <vm_pid> --require-sw-icd --json`:
   - `blocked_hw_vulkan_dlls_loaded == []` (zero `amdvlk64.dll`, `amdxc64.dll`, `amdxn64.dll`, `atioglxx.dll`, `atio6axx.dll`).
   - Positive `libvulkan_lvp.dll` (or `vk_swiftshader.dll`) present.
4. Execute `scripts/verify_def_rt_003_004_compat.py --policy safe_software_qa` (fresh uninstall + install + Level-4 `gfxinfo` / visual-diff check) on all 6 pinned APKs.
5. Verify live WASAPI guest audio (`GET /api/v1/instances/{id}/stream.audio` returns HTTP 200, `X-Aether-Audio-Source: wasapi_process_loopback`, valid 24-byte `AETH` frames) over built-in pinned TLS (`https://127.0.0.1:<tls_port>`).
6. Stop VM cleanly; confirm 0 orphan processes and clean coordinator lease release.

---

## Phase 2 — Controlled Single-Instance RX 9070 XT Hardware Vulkan Gate (`single_instance_hardware_test`)
1. Operator explicitly grants a time-boxed window:
   `aether-lab grant-hw-window --mode single_instance_hardware_test --max-vms 1 --ttl-mins 30 --by user --reason "v1.0 RX 9070 XT validation"`
2. Set `AETHER_HW_VULKAN_APPROVED=1` in the isolated QA shell ONLY (never globally).
3. Launch 1 `Gaming` profile VM (`4 vCPU`, `4096 MB`, `1920×1080`, `-GuestAngle`, `VK_LOADER_LAYERS_DISABLE=~implicit~`).
4. Verify:
   - Actual physical GPU Vulkan rendering (`dumpsys SurfaceFlinger`, `vkjson`, 3D frame pacing, 1% low FPS, frame time stability).
   - 5 consecutive clean start -> run 3D workload -> bounded shutdown cycles spaced by `gpu_lifecycle_cooldown_ms` (`3,000 ms`) with Event Log scan after every cycle (`0` TDR/4101/freeze events).
   - Record exact `working_set_mb`, `private_commit_mb`, `system_commit_used_mb`, and `physical_available_mb` via `GET /api/v1/host` and `GET /api/v1/profiler`.

---

## Phase 3 — Controlled Multi-Instance Private-Commit Scaling & Competitor Comparison
1. Only after Phase 2 passes with **0** Display/TDR events, grant an explicit multi-instance window (`approved_multi_instance_hardware_test`, `--max-vms 4`).
2. Benchmark **1×, 2×, and 4×** concurrent VMs across `Balanced`, `Eco`, and `AFK` profiles, recording:
   - Per-VM **Working Set** AND **Private Commit (`PrivateUsage`)**
   - Aggregate **System Commit Charge** (`GlobalMemoryStatusEx`) and **Host Free Physical RAM**
   - Abort immediately (never push into `< 4 GB` free physical RAM or pagefile thrash!).
3. Run identical workloads against MuMuPlayer Global and LDPlayer 14 under exclusive `aether-lab reserve-hw --resource primary-rx9070xt` reservations (zero concurrent emulators).

---

## Phase 4 — Physical Samsung Galaxy S22 Ultra End-to-End Validation (User Unlocked Device)
1. With the user unlocking the connected Galaxy S22 Ultra (`SM-S908E`, Android 14), install the unified `release/v1.0-integration` `AetherLink` APK (`aetherlink-android @ 2b2f684`).
2. Pair via local Wi-Fi using the daemon's built-in self-signed pinned TLS (`https://<lan-ip>:<tls-port>` + 64-char SHA-256 fingerprint).
3. Validate live MediaCodec H.264 decode, decoupled `AudioStreamPlayer` A/V drift (`avOffsetMs`), `BoundedInputQueue` rapid multi-touch/gamepad bursts (0 stuck keys), View-Only enforcement, Full Desktop Mode, and 15-minute Wi-Fi stability soak.
4. Revoke `hw-window` and confirm `aether-lab status --json` is pristine.
