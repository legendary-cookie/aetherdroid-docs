# AetherDroid v0.9.2 — Centralized Runtime Graphics Compatibility & Safety Policy

**Canonical Implementation:** `crates/aetherdroid-lab/src/graphics_policy.rs`  
**Enforced By:** `aetherdroid-backend` (`RunningAetherInstance`, `RunningAospInstance`, `RunningQemuInstance`), `aetherdroid-daemon` (`aetherdroidd`), `aetherdroid-gui` (`AetherDroid.exe` via `gui/src/lab_safety.rs`), `aetherdroid-lab` (`aether-lab.exe`), and `scripts/AetherLabCoordinator.psm1`.

---

## 1. Policy Modes & Decision Matrix

All graphics backend flags, Vulkan loader environment variables, feature flags, concurrency limits, and DLL-isolation audits are derived from ONE centralized pure-Rust resolver (`resolve_graphics_launch_plan`). Individual workspaces, scripts, or UI buttons **cannot** invent ad-hoc `-gpu` or `-feature` combinations that bypass the policy.

| Mode (`AETHER_GRAPHICS_POLICY`) | Intended Use | Effective `-gpu` | Vulkan Layer & ICD Environment | Reserved `-feature` Flags | Max HW GPU VMs | Host Gaming Gate | Driver-Hold Gate |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **`safe_software_qa`** *(default for all QA / headless harnesses)* | Automated QA, CI, APK/daemon/UI tests without touching RX 9070 XT Vulkan | `swiftshader_indirect` *(forced regardless of instance config)* | `VK_LOADER_LAYERS_DISABLE=~all~`, `VK_DRIVER_FILES` & `VK_ICD_FILENAMES` pinned to bundled `lvp_icd.json` / `vk_swiftshader_icd.json`, `VK_ADD_DRIVER_FILES` cleared | `-Vulkan,-GuestAngle,VirtioGpuNext` *(host Vulkan & GuestAngle strictly disabled)* | `0` | Blocks all VM launches while host game runs | Allowed once host idle (software path verified) |
| **`single_instance_hardware_test`** | Controlled single-VM RX 9070 XT / RTX 3060 / Arc 140V graphics validation | `host` / `angle_indirect` (validated) | `VK_LOADER_LAYERS_DISABLE=~implicit~` *(verified against `vulkan-1.dll >= 1.3.234`)* | `-GuestAngle,Vulkan` | `1` *(requires explicit active `HwApprovalWindow` + `primary-rx9070xt` reservation)* | **Hard-blocked** | **Hard-blocked** unless incident explicitly acknowledged |
| **`approved_multi_instance_hardware_test`** | Explicitly approved multi-VM hardware GPU scaling benchmark | `host` / `angle_indirect` | `VK_LOADER_LAYERS_DISABLE=~implicit~` | `-GuestAngle,Vulkan` | `<= approved_max` *(requires explicit `HwApprovalWindow`)* | **Hard-blocked** | **Hard-blocked** unless incident explicitly acknowledged |
| **`normal_consumer_gaming`** | Interactive consumer desktop gaming (never auto-selected by QA daemons) | Instance-selected (`vulkan` / `angle` / `swiftshader`) | `VK_LOADER_LAYERS_DISABLE=~implicit~` (for HW modes) | `-GuestAngle` *(plus `Vulkan` when enabled)* | `1` default (configurable ceiling; symmetric GPU exclusion enforced) | **Hard-blocked** while competing host game detected by coordinator | Warned / gated when hold active |

### Non-Escalation & Non-Downgrade Rules
- A daemon started in any QA mode (`safe_software_qa`, `single_instance_hardware_test`, `approved_multi_instance_hardware_test`) **refuses** HTTP requests asking for `normal_consumer_gaming` (`HTTP 423 Locked`).
- A consumer daemon **honors** explicit stricter QA requests (`safe_software_qa`) on `/api/v1/lab/instances/{id}/start` so QA scripts never silently inherit hardware Vulkan.
- Extra feature overrides (`AETHER_EXTRA_FEATURES`) are parsed against a strict allowlist (`validate_extra_feature_tokens`) and **cannot** toggle policy-reserved flags (`GuestAngle`, `Vulkan`, `GLDirectMem`, `VulkanNativeSwapchain`, `VirtioGpuNext`, `WindowsOnDemandSnapshotLoad`).

---

## 2. Validated Runtime Mitigations (Verified Against Source & Loader)

1. **`-GuestAngle` Feature Token:**
   - Verified directly in `aether-runtime` (`external/qemu/android/android-emu-base/android/base/featurecontrol/FeatureControlDefHost.h` & `FeatureControlDefGuest.h`): `GuestAngle` is a supported feature flag in Emulator Revision `37.2.10`.
   - Passing `-GuestAngle` prevents nested guest-ANGLE-over-host-Vulkan device churn implicated in RDNA 4 freezes while preserving native Vulkan / gfxstream paths for hardware modes.
2. **`VK_LOADER_LAYERS_DISABLE=~implicit~` (and `~all~` in Software QA):**
   - Verified against the Khronos Vulkan Loader specification: `VK_LOADER_LAYERS_DISABLE` requires Vulkan Loader `>= 1.3.234`.
   - `aetherdroid-lab` inspects the actual `VS_FIXEDFILEINFO` version of both `C:\Windows\System32\vulkan-1.dll` and bundled `runtime/aether-runtime/lib64/vulkan/vulkan-1.dll` before admitting any hardware Vulkan launch, failing closed if the loader cannot honor `VK_LOADER_LAYERS_DISABLE`.
3. **Software-Rendering Verification (Never Trusting Flags Alone):**
   - Passing `-gpu swiftshader_indirect` alone is **not treated as proof** that the host GPU Vulkan ICD was avoided.
   - `RunningAetherInstance` launches the VM `CREATE_SUSPENDED`, attaches it to a `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` Win32 Job Object, commits the coordinator lease atomically before resuming, and immediately spawns:
     1. A **pure-timer 45 s hard-deadline watchdog thread** holding `Arc<ProcessJobObject>` that terminates the VM unconditionally if positive software-ICD verification has not succeeded before the deadline.
     2. A **Win32 Toolhelp32 module-audit loop** (`verify_process_tree_no_hw_vulkan`) inspecting the entire VM process tree to confirm: (a) **0** blocked hardware GPU DLLs (`amdvlk64.dll`, `amdxc64.dll`, `amdxn64.dll`, `atioglxx.dll`, `atio6axx.dll`, `nvoglv64.dll`, `igvk64.dll`, etc.) are loaded, AND (b) positive evidence of a software renderer (`libvulkan_lvp.dll` or `vk_swiftshader.dll` or `libEGL.dll` inside `gles_swiftshader`).
   - If a blocked hardware GPU DLL is ever detected during `safe_software_qa`, the VM Job Object is immediately terminated and machine-wide `EMERGENCY_STOP` is triggered.

---

## 3. Lifecycle Serialization & Device-Loss Posture

- **Per-Instance Lifecycle Guard (`DaemonState::try_lock_instance`):** Serializes start, stop, restart, clone, backup, backup restore, QCOW2 snapshot, snapshot restore, Quickboot reset, and config updates with owned `'static` guards held inside `spawn_blocking` across full completion (preventing HTTP disconnect races).
- **Machine-Wide GPU & Snapshot Serialization:** `LabCoordinator::acquire_snapshot_lease` rejects concurrent QCOW2/Quickboot snapshot operations across all workspaces and blocks Quickboot/snapshot work while host gaming or hardware GPU exclusion is active.
- **No Kernel-Hang Illusion:** Watchdogs and Job Object termination protect against user-mode hangs and runaway processes, **not** kernel display-driver deadlocks. Prevention via strict software-QA defaults, serialized GPU lifecycle operations, and explicit user-approved hardware windows remains the primary defense.
