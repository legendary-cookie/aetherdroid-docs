# AetherDroid v0.9.2 — Host GPU Stability Incident Report (AMD Radeon RX 9070 XT)

**Incident Date:** `2026-12-28` (UTC+8 workstation local time)  
**Affected Host:** Primary development workstation — AMD Ryzen 7 9700X (8C/16T), AMD Radeon RX 9070 XT 16 GB, 32 GB DDR5, Windows 11  
**Report Classification:** Shared Project-Wide Post-Incident Engineering Record (distinguishing demonstrated facts from suspected causal mechanisms)  
**Verification Status:** **MITIGATIONS IMPLEMENTED & UNIT/COORDINATOR-VERIFIED; LIVE HARDWARE REPRODUCTION REMAINS SUSPENDED PENDING EXPLICIT NON-GAMING USER WINDOW**

---

## 1. Observed Freeze & Unexpected-Shutdown Timeline

| Event | Local Time (`2026-12-28`, UTC+8) | Authoritative Source | Observed Detail |
| :--- | :--- | :--- | :--- |
| Pre-Freeze #1 runtime build | `12:07` | Build artifact metadata | Pre-patch `aether-runtime-src/build/libgfxstream_backend.dll` (`sha256: 69996f57d48c216cb4e8a89a254705f0fabfce6fc9286a9a768d7ccb2b2716b6`) — now quarantined in `crates/aetherdroid-lab/runtime-manifest.json`. |
| Unexpected shutdown #1 (OS record) | `12:23:25 PM` | Windows System Event Log (`EventLog`, Event ID `6008`) | `The previous system shutdown at 12:23:25 PM on 12/28/2026 was unexpected.` |
| Reported desktop freeze #1 | `12:50:40 PM` | User incident report | Complete Windows desktop hang requiring hard power reset. |
| Reboot #1 after unexpected shutdown | `1:01:46 PM` / `1:01:54 PM` | Windows System Event Log (`Kernel-Power` ID `41`, `EventLog` ID `6008`) | System rebooted without clean shutdown. |
| Post-Freeze #1 runtime build | `13:34` | `aether-runtime` @ `8164c211` | Qt-free `aether-vm-x86_64.exe` (`6b4f15ffa0f4c22f...`) + patched `libgfxstream_backend.dll` (`b66e5570dfc74649...`) with `#if defined(__linux__)` AMD memory guard. |
| Reported desktop freeze #2 | `2:30:14 PM` | User incident report | Second complete Windows desktop freeze while multi-workspace agents and stale binaries were present on the same host. |
| Unexpected shutdown #2 (OS record) | `4:33:33 PM` | Windows System Event Log (`EventLog`, Event ID `6008`) | `The previous system shutdown at 4:33:33 PM on 12/28/2026 was unexpected.` |
| Reboot #2 after unexpected shutdown | `5:06:39 PM` / `5:06:45 PM` | Windows System Event Log (`Kernel-Power` ID `41`, `EventLog` ID `6008`) | `2026-12-28T09:06:45.6757626Z` — detected by `aetherdroid-lab` (`events_detected = 7` across 24h window), automatically arming `driver_health_hold.active = true`. |

---

## 2. Host Hardware, Graphics Driver & Runtime Inventory

### 2.1 Windows Display Adapters (Live `Win32_VideoController` Query)

| Adapter | Driver Version | Driver Date | Notes |
| :--- | :--- | :--- | :--- |
| **AMD Radeon RX 9070 XT** | `32.0.32031.5009` | `2026-12-13` | Primary discrete GPU (RDNA 4 / 16 GB VRAM). |
| AMD Radeon(TM) Graphics | `32.0.21045.35002` | `2026-12-10` | Integrated Ryzen 7 9700X iGPU. |
| MuMuPlayer Virtual Display Adapter | `22.3.52.447` | `2026-08-19` | Pre-existing competitor virtual display driver. |

### 2.2 Approved vs. Quarantined Runtime Binaries (`crates/aetherdroid-lab/runtime-manifest.json`)

- **Approved Pinned Runtime (`aether-runtime` @ `8164c2113b635f74e9cfda81ab61ddf56f418ca2`, Emulator Revision `37.2.10`, `aether-os` @ `bd3c5728a424ad842a19d590e16cf5e4b5fe2ce6`):**
  - `qemu/windows-x86_64/aether-vm-x86_64.exe`: `6b4f15ffa0f4c22f439efdff7c2bcec90ea1b1316dd0b90533b45ec39478d8fb`
  - `lib64/libgfxstream_backend.dll`: `b66e5570dfc74649edda90eaf9ef1548dd08538aaae31541d02d1c1f42f32527`
  - `aether-qemu-img.exe`: `3f013a42769817e248e79d4dfa0a653ac568592e9ed13a7e0f07093aa83240ae`
  - `lib64/vulkan/vulkan-1.dll`: `bd930cb6aeba6eadb4417413c2760b4d45697400b68fef182510389976d7baad`
  - `lib64/vulkan/libvulkan_lvp.dll` (Mesa Lavapipe CPU Vulkan 1.4.318): `dc2377b3cdc44c06e697329bbba71ce2df014828940e7c8419d7555f98193221`
  - `lib64/vulkan/vk_swiftshader.dll` (SwiftShader CPU Vulkan 1.0.5): `00763c46935be93f44f4a328a6f3359b48335abb06dda025b57c49b85a780afb`
- **Quarantined Stale Binaries (Blocked Fail-Closed Across All Workspaces):**
  - `69996f57d48c216c...` — Pre-Freeze #1 `libgfxstream_backend.dll` (`12:07` build).
  - `30642b709f9a3c80...` — Stale Agent 2 debug `aetherdroidd.exe` (missing `-GuestAngle`, implicit-layer shielding, and coordinator).
  - `4680f9db6a376e06...` / `b8bfa0a2b01a37b3...` — Stale Agent 4 v0.9.0 release `aetherdroidd.exe` & `AetherDroid.exe`.
  - `a5d4f71de1124faa...` / `fa9a36c004197d2d...` — Superseded v0.9.1 binaries predating machine-wide coordinator & software ICD pinning.
  - `4769b6be73db471c...` — Unapproved Google SDK prebuilt `libgfxstream_backend.dll`.
  - `b055bbf385b0ffa2...`, `353d14c4af36fa53...`, `1cd2b5939ab6d957...`, `428ecff1da7d8e33...` — Legacy v0.1.0–v0.4.0 dist daemons.

---

## 3. Suspected Trigger vs. Demonstrated Facts

> **Epistemic Discipline:** A patched source file, successful compilation, and passing unit tests **do NOT prove** that a kernel-level Windows display-driver freeze is eliminated. We explicitly separate demonstrated facts from suspected causal mechanisms below.

### Demonstrated Facts
1. Multiple independent agent Git worktrees (`aetherdroid`, `aetherdroid-v090-integration`, `aetherdroid-qa-lab`, `aetherdroid-parallel`) shared the same physical RX 9070 XT GPU without cross-workspace locking.
2. Stale pre-fix `aetherdroidd.exe` and `libgfxstream_backend.dll` binaries remained on disk in sibling worktrees and lacked `-GuestAngle`, Vulkan implicit-layer shielding, and snapshot/VM serialization.
3. Host-Vulkan Android emulator VMs, `gfxstream` `VkDevice` creation/teardown, and snapshot operations overlapped concurrently on the RX 9070 XT (and risked overlapping active host desktop/gaming workloads).
4. Windows System Event Log recorded unexpected hard shutdowns (`EventID 6008` + `Kernel-Power 41`) aligned with the reported freeze windows; no graceful user-space TDR (`Display 4101`) recovery completed before hard reset.

### Suspected Causal Mechanism (Not Yet Proven in Isolation)
- Concurrent `VkDevice` creation/teardown and external-memory / swapchain lifecycle operations across `gfxstream` + `GuestAngle` + third-party Windows Vulkan implicit layers (overlay hooks) + snapshot save/restore on AMD RDNA 4 Windows driver `32.0.32031.5009` are **suspected** of triggering a non-recoverable kernel display-driver deadlock.
- Process termination or an external watchdog **cannot** recover a kernel-mode GPU hang once entered; prevention requires strict serialization, software-rendering isolation for QA, implicit-layer disabling, and zero concurrent host-Vulkan workloads during user gaming.

---

## 4. Applied Mitigations & Enforcement Boundaries

1. **Centralized Runtime Graphics Compatibility Policy (`crates/aetherdroid-lab/src/graphics_policy.rs`, documented in `docs/RUNTIME_SAFETY_POLICY.md`):**
   - Strictly separates `safe_software_qa` (default for all automated QA), `single_instance_hardware_test`, `approved_multi_instance_hardware_test`, and `normal_consumer_gaming`.
   - Applies validated `-GuestAngle` and `VK_LOADER_LAYERS_DISABLE=~implicit~` (verified against host/bundled `vulkan-1.dll >= 1.3.234`) in hardware modes.
   - In `safe_software_qa`, enforces `-gpu swiftshader_indirect` + explicit `VK_DRIVER_FILES` / `VK_ICD_FILENAMES` pinning to bundled Mesa Lavapipe (`lvp_icd.json`) / SwiftShader (`vk_swiftshader_icd.json`) + `VK_LOADER_LAYERS_DISABLE=~all~`, followed by an independent Win32 Toolhelp32 DLL tree audit (plus a pure-timer 45 s hard deadline watchdog thread inside `RunningAetherInstance`) guaranteeing **zero** hardware GPU ICD DLLs (`amdvlk64.dll`, `amdxc64.dll`, `amdxn64.dll`, `atioglxx.dll`, `atio6axx.dll`, `nvoglv64.dll`, `igvk64.dll`, etc.) are loaded in the VM process tree.
2. **Machine-Wide Aether Lab Coordinator (`crates/aetherdroid-lab`, documented in `docs/LAB_RESOURCE_COORDINATION.md`):**
   - Single host-wide authority at `C:\ProgramData\aetherdroid\lab-coordinator` protected by exclusive Win32 `LockFileEx`.
   - Two-phase `Pending -> Committed` VM admission with `CREATE_SUSPENDED` pre-resume verification, exact `(pid, creation_filetime, image_path)` identity binding, Win32 Job Object containment (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`), persistent snapshot leases, active user-game detection (`RobloxPlayerBeta.exe`, etc.), and automatic Windows Event Log `driver_health_hold` enforcement.
   - Quarantines all 11 identified stale binaries fail-closed across daemon startup, GUI autostart/lifecycle actions, and all PowerShell QA harnesses.

---

## 5. Verification Status & Remaining Uncertainties

| Check | Status | Evidence |
| :--- | :--- | :--- |
| Coordinator locking, symmetric GPU exclusion, stale-binary quarantine, hard-timer SW watchdog, exact process identity, Phase-1+Phase-2 GPU lifecycle cooldown (`3,000 ms`), dead-snapshot reap persistence, and fail-closed runtime device-loss interlock / Quickboot invalidation | **UNIT & ZERO-VM VERIFIED** *(live HW-exit path awaits non-gaming window)* | 18 `aetherdroid-lab` + 16 `aetherdroid-backend` unit tests + live zero-VM suites + Codex risk-gate reviews. |
| Automatic `driver_health_hold` detection from live Windows System Event Log | **VERIFIED** | Live `state.json` detected 7 events (latest `2026-12-28T09:06:45Z`) and blocks unapproved HW Vulkan QA fail-closed. |
| Active host gaming pause (`RobloxPlayerBeta.exe`) | **VERIFIED** | Live host probe detected `ACTIVE_GAMES=1`; zero VMs launched throughout v0.9.2 session. |
| Controlled RX 9070 XT hardware Vulkan reproduction & multi-hour soak test | **UNVERIFIED / SUSPENDED** | Requires dedicated user-approved non-gaming test window (`aether-lab approve-hw-window` + driver-hold acknowledgement) after gaming ends. **No claim is made that the RX 9070 XT driver freeze is cured until that controlled test window passes.** |
