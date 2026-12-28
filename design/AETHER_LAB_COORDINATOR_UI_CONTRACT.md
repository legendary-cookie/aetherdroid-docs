# Aether Lab Coordinator — Shared GUI & Multi-Agent Safety Contract

**Owner:** Agent 3 (Consumer/Lab UI Integration — adopting Agent 1's machine-wide Aether Lab Coordinator)
**Date:** 2026-12-28
**Status:** Implemented in `crates/aetherdroid-gui/src/lab_safety.rs` (Thin Client — No Competing Backend)

---

## 1. Purpose

A separate Git worktree does **not** isolate the host GPU, Vulkan driver, RAM, or CPU. This contract defines the exact read-only JSON state/policy interface that `AetherDroid.exe` (`crates/aetherdroid-gui`) inspects so Agents 1, 2, 3, and 4 enforce one single machine-wide safety boundary with **fail-closed** behavior.

---

## 2. Discovery Order (Read-Only)

`lab_safety::LabSafetySnapshot::inspect()` resolves the machine-wide coordinator directory in order:
1. `AETHER_LAB_COORDINATOR_DIR` environment variable (process-local override)
2. `%ProgramData%\AetherDroid\lab-coordinator`
3. `%LOCALAPPDATA%\AetherDroid\lab-coordinator`
4. `%LOCALAPPDATA%\aetherdroid\lab-coordinator`

Inside the coordinator directory, the GUI checks:
- **Emergency Stop Flag Files:** `EMERGENCY_STOP`, `emergency_stop`, or `emergency_stop.flag` (plus process-local `AETHER_LAB_EMERGENCY_STOP=1`)
- **Coordinator Policy/State JSON:** `policy.json` (fallback: `state.json`, `coordinator.json`)

---

## 3. Shared Policy JSON Schema

```json
{
  "emergency_stop": false,
  "emergency_reason": null,
  "graphics_mode": "safe_software_qa",
  "max_concurrent_vms": 2,
  "max_concurrent_hw_vms": 0,
  "allow_hw_vulkan": false,
  "allow_snapshots": false,
  "user_gaming_active": false,
  "driver_fault_detected": false,
  "driver_fault_detail": null,
  "gpu_reservation_owner": "none",
  "runtime_revision": "8164c211",
  "expected_daemon_sha256": "<64-char-hex>",
  "expected_gui_sha256": "<64-char-hex>"
}
```

### Supported `graphics_mode` Values (Runtime Graphics Policy)
| Policy Value | Default Max HW GPU VMs | Intended Use |
|---|---|---|
| `safe_software_qa` | `0` | Default for all automated QA (requires runtime-verified software rendering) |
| `single_instance_hw_test` | `1` | Controlled single-VM hardware validation with exclusive GPU lease |
| `approved_multi_instance_hw_test` | `4` | Multi-instance hardware testing ONLY after explicit validation + user window |
| `normal_consumer_gaming` | `8` | Standard consumer workstation (hardware acceleration preserved with centralized `-GuestAngle` + `VK_LOADER_LAYERS_DISABLE=~implicit~` where supported) |

---

## 4. Fail-Closed Enforcement Matrix in `aetherdroid-gui`

| Condition | Daemon Autostart (`client.rs`) | Start / Batch Start (`main.rs`) | Snapshot (`main.rs`) | UI Feedback |
|---|---|---|---|---|
| `emergency_stop == true` or `EMERGENCY_STOP` file | **BLOCKED** | **BLOCKED** (all VMs) | **BLOCKED** | Red Emergency Stop banner + toast |
| `AETHERDROID_REQUIRE_COORDINATOR=1` & missing/malformed JSON | **BLOCKED** | **BLOCKED** (all VMs) | **BLOCKED** | Red Fail-Closed banner |
| `expected_daemon_sha256` or `expected_gui_sha256` mismatch | **BLOCKED** | **BLOCKED** | **ALLOWED** (read-only) | Red Stale Binary banner + SHA-256 mismatch badge |
| `driver_fault_detected == true` | Allowed | **BLOCKED** for HW GPU (`SwiftShader` allowed) | **BLOCKED** | Red Driver Fault banner |
| `user_gaming_active == true` | Allowed | **BLOCKED** for HW GPU | **BLOCKED** | Amber Gaming Active banner |
| `graphics_mode == safe_software_qa` or `allow_hw_vulkan == false` | Allowed | **BLOCKED** for HW GPU (`SwiftShader` allowed) | Policy-controlled | Amber Safe Software QA banner; Create modal defaults to `SwiftShader` |
| `running_hw + requested_hw > max_concurrent_hw_vms` | Allowed | **BLOCKED** | Allowed | Inline error + toast |
| Standalone consumer (no coordinator dir, no required flag) | Allowed | Allowed (`normal_consumer_gaming`) | Allowed | Zero extra banner clutter |

---

## 5. Coordination Notes for Agent 1, Agent 2 & Agent 4

- **Agent 1 (Coordinator Owner):** Once the canonical Aether Lab Coordinator CLI/service lands, writing the fields above to `%ProgramData%\AetherDroid\lab-coordinator\policy.json` (or `state.json`) automatically activates fail-closed enforcement in `AetherDroid.exe` without requiring GUI rewrites. Any additional fields added by Agent 1 are safely ignored via `serde` defaults.
- **Agent 2 (Integration & Automation):** Pass `AETHER_LAB_MODE=safe_software_qa` and `AETHERDROID_REQUIRE_COORDINATOR=1` in automated QA scripts so cached binaries or ungated hardware-Vulkan VMs can never bypass the coordinator.
- **Agent 4 (Independent Verification):** `Tools -> Performance -> Host Safety & Runtime Integrity` displays live GUI & Daemon SHA-256 digests and coordinator state for audit verification. Agent 4's `FAIL` verdict remains a hard production release blocker until reconciled against the exact integrated candidate.
