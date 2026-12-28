# Aether Lab Coordinator Protocol — Multi-Agent Host Safety Contract (Agents 1–4)

**Status:** Mandatory across all AetherDroid workspaces, Git worktrees, daemons, GUI launches, and automated QA scripts on the shared Windows workstation.  
**Canonical Implementation:** `crates/aetherdroid-lab` (`aether-lab.exe`) in `legendary-cookie/aetherdroid`  
**Canonical Shared State Directory:** `C:\ProgramData\aetherdroid\lab-coordinator\` (resolved directly via Win32 `SHGetKnownFolderPath(FOLDERID_ProgramData)`, ignoring process `PROGRAMDATA` environment variables and rejecting reparse points)  
**State Schema / Daemon Lab API Protocol:** `schema_version = 2` / `protocol_version = 2` (`POST /api/v1/lab/instances/{id}/start`)  
**Related Incident Report:** [HOST_FREEZE_INCIDENT_2026_12_28.md](HOST_FREEZE_INCIDENT_2026_12_28.md)

---

## 1. Why This Protocol Exists

A separate Git worktree provides source isolation, **not hardware isolation**. On 2026-12-28, uncoordinated concurrent host-Vulkan VMs and snapshot operations launched from stale pre-mitigation daemon binaries across multiple agent workspaces overlapped on the single physical AMD Radeon RX 9070 XT GPU (`14:28:40–14:30:16 +08:00`).

Every agent (Agents 1, 2, 3, and 4), daemon (`aetherdroidd.exe`), desktop app (`AetherDroid.exe`), and QA script **must** coordinate through the single machine-wide `Aether Lab Coordinator` before starting any VM, running snapshots, or claiming shared hardware. All checks **fail closed** (exit code `90`/`91`/`92` or Rust `LabError`).

---

## 2. Shared Machine-Wide Files & Lock Discipline

| Path | Purpose | Locking / Atomicity |
|---|---|---|
| `%PROGRAMDATA%\aetherdroid\lab-coordinator\coordinator.lock` | Cross-process OS mutex | Win32 `LockFileEx` (`LOCKFILE_EXCLUSIVE_LOCK`), 10 s timeout, fail-closed (unsupported non-Windows OSes fail closed) |
| `%PROGRAMDATA%\aetherdroid\lab-coordinator\state.json` | Active VM leases (`Pending`/`Committed`/`CleanupRequired`), active snapshot leases, tokenized HW reservations, emergency stop, driver hold, HW approval window, CPU/RAM budgets | `schema_version = 2`, strict invariant validation, atomic temp-write + `ReplaceFileW` (no silent rename fallback); corrupted JSON fails closed |
| `%PROGRAMDATA%\aetherdroid\lab-coordinator\sessions.jsonl` | Persistent append-only audit log of every grant, commit, denial, release, DLL audit, snapshot lease, and emergency stop | Appended under `coordinator.lock` |
| `C:\ProgramData\aetherdroid\lab-coordinator\approved_runtimes.json` | Synced canonical runtime SHA-256 manifest + quarantined stale binary denylist (`crates/aetherdroid-lab/runtime-manifest.json`) | Always validated against compile-time floor (exact mandatory pinned digests, monotonic min loader version, unioned quarantine & blocked DLLs) |
| `SHGetKnownFolderPath(ProgramData)\aetherdroid\EMERGENCY_STOP`<br>`SHGetKnownFolderPath(LocalAppData)\aetherdroid\EMERGENCY_STOP`<br>`C:\ProgramData\aetherdroid\lab-coordinator\EMERGENCY_STOP` | Machine-wide kill-switch sentinels (compatible with Agent 4's `qa_safety_guard.py`) | Fallible `symlink_metadata` check; any sentinel present, inspection error, **or** `state.json` flag blocks all new VM admissions, pre-resume commits, snapshot/Quickboot ops, and WHPX execution (does not forcibly kill already-running VMs without explicit stop/cleanup) |

---

## 3. Centralized Runtime Graphics Compatibility Policy

| Mode (`AETHER_GRAPHICS_POLICY`) | Intended Audience | Effective `-gpu` & Env | Hardware Vulkan? | Concurrent Limit | Required Gates |
|---|---|---|---|---|---|
| **`safe_software_qa`** *(Default for all QA & headless daemon)* | Automated QA, CI, compat tests | `-gpu lavapipe` (fallback `swiftshader`) + `ANDROID_EMU_VK_ICD=lavapipe` + `VK_DRIVER_FILES=<abs lvp_icd.json>` + `VK_ICD_FILENAMES=<abs lvp_icd.json>` + `VK_LOADER_LAYERS_DISABLE=~implicit~` + `-GuestAngle,-VulkanSnapshots,ForceLavapipe` | **NO** (post-spawn Win32 `TH32CS_SNAPMODULE` DLL audit verifies zero `amdvlk64.dll` / HW ICDs) | 1 (max 2) | No `EMERGENCY_STOP`, approved runtime SHA-256, non-quarantined daemon, zero active user games, no untracked VMs, CPU/RAM headroom |
| **`single_instance_hardware_test`** | Controlled single-VM RX 9070 XT validation | `-gpu host` + `-GuestAngle,VulkanBatchedDescriptorSetUpdate` + `VK_LOADER_LAYERS_DISABLE=~implicit~` + scrubbed `VK_DRIVER_FILES` | **YES** | Strictly **1** machine-wide | All above + `vulkan-1.dll >= 1.3.234` + zero `driver_health_hold` + active `hw_approval_window` + `AETHER_HW_VULKAN_APPROVED=1` |
| **`approved_multi_instance_hardware_test`** | User-approved multi-VM scaling benchmarks | Same as above | **YES** | `<= hw_approval_window.max_vms` | All above + explicit `approved_multi_instance_hardware_test` window |
| **`normal_consumer_gaming`** | Interactive end-user via `AetherDroid.exe` | `-gpu host` + `-GuestAngle,VulkanBatchedDescriptorSetUpdate` + `VK_LOADER_LAYERS_DISABLE=~implicit~` | **YES** (never sacrificed permanently) | Host-budgeted (cannot overlap HW QA leases) | No `EMERGENCY_STOP`, approved runtime SHA-256, `vulkan-1.dll >= 1.3.234`, no conflicting QA GPU lease |

> **Critical Fix:** `-gpu angle_indirect` is **banned** (`aether-runtime 37.2.10` `main-emugl.cpp` rejects it as invalid and silently falls back to `auto` → hardware Vulkan). `GraphicsBackend::Angle` now resolves strictly through `resolve_graphics_launch_plan`.

---

## 4. Adoption Guide for Agents 2, 3, and 4

### 4.1 Locate the Canonical CLI
Use `<AETHERDROID_REPO>\target\release\aether-lab.exe` (or build `cargo build --release -p aetherdroid-lab` once merged into your branch).

### 4.2 PowerShell Integration (Recommended for QA Scripts)
```powershell
$ErrorActionPreference = "Stop"
Import-Module "<AETHERDROID_REPO>\scripts\AetherLabCoordinator.psm1" -Force

# 1. Mandatory authenticated daemon handshake + fail-closed preflight
$null = Assert-AetherLabQaPreflight -AgentId "agent-2" -PolicyMode "safe_software_qa" -MaxVms 1 -RamMbPerVm 2048

# 2. Optional tokenized shared hardware reservation (concurrent scripts cannot clobber each other)
$res = Enter-AetherLabHwReservation -Resource "s22-ultra" -AgentId "agent-2" -Reason "S22U H264 E2E" -TtlMins 20
try {
    # 3. Start VM via protocol-v2 `/api/v1/lab/instances/{id}/start` (404s on legacy daemons)
    $st = Invoke-AetherLabStartInstance -InstanceId $instanceId -Headers $hdr -PolicyMode "safe_software_qa"
    # 4. Verify spawned VM process tree loaded software ICD and ZERO hardware GPU Vulkan ICDs
    Assert-AetherVmNoHwVulkan -VmPid ([int]$st.pid)
} finally {
    Exit-AetherLabHwReservation -Resource "s22-ultra" -Token $res.reservation_token
}
```

### 4.3 Python Integration (Agent 4 `qa_safety_guard.py`)
```python
import json, os, subprocess
AETHER_LAB = r"<AETHERDROID_REPO>\target\release\aether-lab.exe"

# Direct VM launch lease (`--owner-pid` defaults to direct parent and MUST equal the exact verified direct parent process)
proc = subprocess.run(
    [AETHER_LAB, "acquire-vm", "--agent", "agent-4", "--workspace", os.getcwd(),
     "--instance", instance_id, "--mode", "safe_software_qa",
     "--runtime-root", runtime_root, "--daemon-exe", daemon_exe,
     "--owner-pid", str(os.getpid()), "--json"],
    capture_output=True, text=True
)
if proc.returncode != 0:
    raise RuntimeError(f"Aether Lab Coordinator FAIL-CLOSED: {proc.stderr}")
granted = json.loads(proc.stdout)
lease_id = granted["lease"]["lease_id"]
owner_token = granted["owner_token"]
try:
    # Spawn VM suspended, commit, verify parent-child provenance, and resume under ONE coordinator lock!
    # For `safe_software_qa` leases, process-tree software DLL auditing is enforced automatically.
    subprocess.run(
        [AETHER_LAB, "attach-vm-pid", "--lease-id", lease_id, "--owner-token", owner_token,
         "--pid", str(vm_pid), "--resume", "--allow-uninitialized"],
        check=True,
    )
finally:
    subprocess.run(
        [AETHER_LAB, "cleanup-owned", "--lease-id", lease_id, "--owner-token", owner_token],
        check=False,
    )
```

### 4.4 Operator & Incident Response Commands
```powershell
# Inspect machine-wide status, active games, leases, and host headroom
aether-lab status --json

# Scan all sibling workspaces for stale or quarantined binaries (read-only)
aether-lab scan-workspaces --root "<WORKSPACES_ROOT>" --json

# Scan Windows Event Logs (last 24h) for Kernel-Power 41 / EventLog 6008 / Display 4101 / AMD timeouts and arm hold
aether-lab check-driver-events --hours 24 --arm-hold --json

# Arm machine-wide EMERGENCY_STOP (blocks all new VM/snapshot/WHPX admissions & commits and writes global sentinels)
aether-lab emergency-stop --reason "Desktop stutter observed" --by "user"

# Sync canonical crates/aetherdroid-lab/runtime-manifest.json into machine-wide coordinator storage
aether-lab sync-manifest --source "crates/aetherdroid-lab/runtime-manifest.json"

# Clear emergency stop after investigation
aether-lab clear-emergency-stop --by "user"

# Grant an explicit user-approved 30-minute single-instance hardware-Vulkan validation window
aether-lab ack-driver-hold --by "user" --ttl-hours 4
aether-lab grant-hw-window --mode single_instance_hardware_test --max-vms 1 --ttl-mins 30 --approved-by "user" --reason "Controlled RX 9070 XT validation"
```

---

## 5. Owned-Process Cleanup & Process Identity Verification

Attachment (`attach-vm-pid` / `commit_attach_and_resume_vm`) requires exact parent-child ownership (`query_process_parent_pid(vm_pid) == lease.owner_pid` and `vm_creation_filetime >= owner_creation_filetime`), revalidates zero untracked Aether VMs under `coordinator.lock`, rejects duplicate PID attachment across leases, and checks actual Win32 `ResumeThread` return value and suspension count (marking `CleanupRequired` on failure). External CLI `acquire-vm` and `reserve-hw` restrict `--owner-pid` strictly to the exact verified direct parent of the calling CLI process (`verify_direct_parent_process`). Existing-VM adoption in QA harnesses uses daemon-backed `POST /api/v1/lab/instances/{id}/adopt` to atomically verify exact `Committed` lease UUID, canonical instance ID, policy, daemon owner PID, live `(vm_pid, vm_creation_filetime, vm_image_path)`, and ADB serial.

`aether-lab cleanup-owned --lease-id <uuid> --owner-token <hex>` requires the lease's unguessable `owner_token` (matched against `owner_token_sha256` in `state.json`), opens a single Win32 process handle (`OpenProcess`), and verifies on **that exact same handle** before `TerminateProcess` + `WaitForSingleObject(5000)`:
1. Exact 64-bit Win32 `FILETIME` creation timestamp matches `vm_creation_filetime`.
2. Canonical full executable path (`QueryFullProcessImageNameW`) matches `vm_image_path`.
3. Executable basename is an approved VM binary (`aether-vm-x86_64.exe`, `qemu-system-x86_64.exe`, `emulator.exe`, etc.) and NOT in the user gaming denylist.
4. `PID != 0` and `PID != current_pid`.

Uncertain, recycled, or mismatched identities fail closed without terminating any process, and the lease remains in `CleanupRequired` state until the target process is confirmed dead. All in-process daemon/backend launches additionally bind each spawned VM to a `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` Windows Job Object, and `RunningAospInstance::drop` terminates only retained child/Job Object handles (never serial-addressed `adb emu kill`).
