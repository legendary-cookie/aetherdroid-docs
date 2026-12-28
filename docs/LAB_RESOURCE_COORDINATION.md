# AetherDroid v0.9.2 — Machine-Wide Lab Resource Coordination Architecture

**Canonical Crate:** `crates/aetherdroid-lab` (`aether-lab.exe`)  
**PowerShell Module:** `scripts/AetherLabCoordinator.psm1`  
**Machine-Wide Root:** `C:\ProgramData\aetherdroid\lab-coordinator` (resolved via Win32 `SHGetKnownFolderPath(FOLDERID_ProgramData)`, never spoofable via `%PROGRAMDATA%` overrides)  
**State Schema:** `schema_version = 2`

---

## 1. Problem Statement: Why Separate Git Worktrees Do Not Provide Hardware Isolation

During parallel multi-agent development (Agents 1–4 operating across `aetherdroid`, `aetherdroid-v090-integration`, `aetherdroid-qa-lab`, and `aetherdroid-parallel`), separate Git worktrees isolated source files on disk while sharing ONE physical Ryzen 7 9700X CPU, 32 GB RAM pool, and RX 9070 XT GPU. Without a single machine-wide authority, old worktree builds bypassed safety patches and launched overlapping GPU workloads.

In v0.9.2, **all duplicate per-agent `lab_safety.rs` implementations (PR #2's `gui/src/lab_safety.rs` and PR #3's `backend/src/lab_safety.rs`) are retired.** Every component — daemon, backend, CLI, desktop GUI (via a thin `aetherdroid-lab`-backed adapter), and every PowerShell QA/benchmark harness — routes exclusively through `crates/aetherdroid-lab`.

---

## 2. Machine-Wide Safety Controls (`crates/aetherdroid-lab`)

| Capability | Mechanism | Fail-Closed Behavior |
| :--- | :--- | :--- |
| **Cross-Workspace Exclusive Lock** | Win32 `LockFileEx` exclusive lock on `C:\ProgramData\aetherdroid\lab-coordinator\coordinator.lock` | Fails closed on lock timeout or non-Windows unsupported host; atomic temp-file + `sync_all` + rename for `state.json`. |
| **Immutable Manifest Integrity Floor** | Compile-time embedded `runtime-manifest.json` merged monotonically with disk manifest (`load_manifest_with_floor`) | External files cannot drop pinned runtime hashes, downgrade `min_vulkan_loader_version`, or clear `quarantined_stale_binaries` / `blocked_hw_vulkan_dlls_in_software_mode`. |
| **Two-Phase `Pending -> Committed` VM Lease** | `begin_vm_launch_preflight` creates `Pending` lease -> process spawned `CREATE_SUSPENDED` inside Win32 Job Object -> `commit_attach_and_resume_vm(pid)` re-checks all gates under lock, verifies exact `(pid, creation_filetime, image_path)`, transitions to `Committed`, and resumes suspended threads (`1 -> 0` exact transition across all threads). | Any pre-resume failure, PID mismatch, untracked `aether-vm-x86_64.exe` detection, or resume error kills the Job Object and cleans up the lease before guest code ever executes. |
| **Exact Process Identity Binding** | `WinProcessIdentity { pid, creation_filetime, image_path }` verified via `OpenProcess` + `GetProcessTimes` + `QueryFullProcessImageNameW` | Closes Windows PID-reuse races across VM leases, hardware reservations, daemon identity verification (`query_listening_pid_for_port`), and competitor benchmark cleanup (`run_v09x_competitor_bench.ps1`). |
| **Symmetric Multi-Mode GPU Exclusion** | `reserve_hardware` (`primary-rx9070xt`) and VM admission mutually exclude across ALL 4 modes (`SafeSoftwareQa`, `SingleInstanceHardwareTest`, `ApprovedMultiInstanceHardwareTest`, `NormalConsumerGaming`) in both orders; lifetime-held `WhpxExecutionGuard` (`acquire_whpx_execution_guard`) blocks native WHPX execution across both daemon and CLI while `EMERGENCY_STOP` or `primary-rx9070xt` reservation is active. | Unauthenticated CLI `--owner-pid` spoofing blocked by strict depth-1 direct-parent verification (`verify_direct_parent_process`; live-verified rejecting `explorer.exe` with `exit=90`). |
| **Persistent Snapshot Operation Leases** | `acquire_snapshot_lease` records active QCOW2/Quickboot snapshot ops in `state.json`, verifies pinned `aether-qemu-img.exe` SHA-256, and serializes disk/Quickboot transitions. | Refuses overlapping snapshot operations or snapshot ops during active host gaming / `EMERGENCY_STOP`. |
| **Driver-Health Hold, GPU Cooldown & Device-Loss Interlock** | Scans Windows System Event Log (`EventID 41`, `6008`, `4101`) with freshness enforcement (`AUTHORITATIVE_DRIVER_SCAN_HOURS = 24`), enforces Phase-1 & Phase-2 `gpu_lifecycle_cooldown_ms` (`3,000 ms`, fail-closed on clock skew/corruption) between hardware GPU lifecycle transitions, and persists `runtime_device_loss_active` (`record_gpu_device_loss`) on confirmed hardware-VM device-loss/abnormal exits without mutating Event Log `last_scan_utc` | Blocks ALL host-GPU launch modes (including `NormalConsumerGaming`) fail-closed when `runtime_device_loss_active` is set (preventing repeated hardware-Vulkan retries until acknowledged); unit-tested (live HW exit awaits non-gaming window). |
| **CPU, RAM & Active Gaming Budgets** | `cpu_budget_max_host_pct = 70%`, `ram_budget_min_free_mb_qa = 6144 MB`, `max_concurrent_software_vms = 1` (default), plus live host gaming process detector (`RobloxPlayerBeta.exe`, etc.) enforced across ALL QA modes, snapshot ops, and host-GPU launches (including `NormalConsumerGaming`). | Blocks launches whenever any user game is running or host RAM/CPU headroom falls below budget. |
| **Emergency Stop & Audit Trail** | Machine-wide `EMERGENCY_STOP` sentinel + `state.json` flag + append-only `sessions.jsonl` / `test_sessions.jsonl` | Blocks all VM launches, WHPX partitions, snapshots, destructive daemon operations (`DELETE /api/v1/instances/{id}`, `POST /restore`, `POST /backup/restore` -> HTTP `423 Locked`), and GUI lifecycle actions until explicitly cleared. **Documented Safe Exception:** `POST /api/v1/instances/{id}/stop` and `POST /api/v1/instances/batch/stop` remain permitted during `EMERGENCY_STOP` so operators can cleanly shut down already-running instances. |

---

## 3. Authenticated Daemon Handshake & Existing-VM Adoption Protocol (v2)

1. Every QA harness imports `scripts/AetherLabCoordinator.psm1`, verifies `aether-lab.exe` and `aetherdroidd.exe` SHA-256 against the coordinator manifest, and checks `GET /api/v1/lab/status` (`protocol_version: 2`, verified `daemon_pid` and `daemon_sha256`).
2. When adopting an already-running VM, scripts perform daemon handshake and authenticated `POST /api/v1/lab/instances/{id}/adopt` **before** launch preflight (so a `max_concurrent_software_vms = 1` cap does not falsely block adopting the single tracked VM). The daemon serializes adoption under `try_lock_instance(id)`, verifies live process identity, authoritative non-empty `adb_serial`, exact effective `graphics_policy`, and coordinator `Committed` lease ownership.
3. Unverified/stale daemons are refused by both `AetherDroid.exe` (`client::verify_listening_daemon_identity` + `CREATE_SUSPENDED` pre-resume check) and all QA scripts.

---

## 4. Essential Operator & Agent CLI Commands (`aether-lab.exe`)

```powershell
# Inspect machine-wide safety state, active leases, gaming processes, and driver-health hold
.\target\release\aether-lab.exe status --json

# Scan all sibling workspaces for stale or quarantined binaries
.\target\release\aether-lab.exe scan-workspaces --root "C:\Users\<user>\.gemini\antigravity\scratch" --json

# Arm or clear machine-wide emergency stop
.\target\release\aether-lab.exe emergency-stop --reason "<reason>" --by "<operator>"
.\target\release\aether-lab.exe clear-emergency-stop --by "<operator>"

# Explicitly open a time-boxed non-gaming hardware GPU test window (user-approved only)
.\target\release\aether-lab.exe approve-hw-window --minutes 30 --max-hw-vms 1 --approved-by "<user>" --reason "<test>"
```
