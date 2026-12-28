# Host Stability Incident Contribution — Agent 3 (Product Design & Native UI Lab)

**Date:** 2026-12-28
**Contributor:** Agent 3 (`aetherdroid-design-lab`, branch `feat/professional-product-design`)
**Status:** Active Investigation & Safety Hardening — **Root cause NOT yet causally proven; Agent 4 FAIL release blocker remains active.**

---

## 1. Incident Timestamps & Observed Windows System Event Logs

User-reported complete Windows workstation desktop freezes on **December 28, 2026**:
- Reported freeze #1: **12:50:40 PM**
- Reported freeze #2: **2:30:14 PM**

Read-only Windows `System` Event Log records captured on `2026-12-28` (`12:00:00`–`17:30:00` local time):

| Event Timestamp | Event ID | Level | Provider | Recorded Message |
|---|---|---|---|---|
| `2026-12-28 1:01:46 PM` | `41` | Critical | `Microsoft-Windows-Kernel-Power` | System rebooted without cleanly shutting down first (unclean power loss / hang) |
| `2026-12-28 1:01:54 PM` | `6008` | Error | `EventLog` | Previous system shutdown at `12:23:25 PM` on `12/28/2026` was unexpected |
| `2026-12-28 5:06:39 PM` | `41` | Critical | `Microsoft-Windows-Kernel-Power` | System rebooted without cleanly shutting down first |
| `2026-12-28 5:06:45 PM` | `6008` | Error | `EventLog` | Previous system shutdown at `4:33:33 PM` on `12/28/2026` was unexpected |

> **Forensic Observation:** Zero `Display` (`4101` TDR recovery) or `BugCheck` events were flushed to disk around these timestamps. That pattern is consistent with a hard GPU/kernel deadlock preventing Windows TDR recovery, though it does **not** by itself constitute a proven causal mechanism.

---

## 2. Host GPU, Driver & Vulkan Configuration (Read-Only Probe)

| Display Adapter (`Win32_VideoController`) | Driver Version | Driver Date | Reported Status |
|---|---|---|---|
| **AMD Radeon RX 9070 XT** (Primary Discrete GPU) | `32.0.32031.5009` (Adrenalin `26.12.1`) | `2026-12-13` | `OK` |
| **AMD Radeon(TM) Graphics** (Integrated iGPU) | `32.0.21045.35002` | `2026-12-10` | `Error` |
| **MuMuPlayer Virtual Display Adapter** | `22.3.52.447` | `2026-08-19` | `OK` |

Runtime Vulkan / gfxstream configuration in `aetherdroid` `origin/main` (`5128ad7d`):
- `crates/aetherdroid-backend/src/aether_runtime.rs:1654–1680`:
  - `SwiftShader` → `swiftshader_indirect`
  - `Angle` → `angle_indirect`
  - `Auto | Vulkan | Direct3d11 | OpenGlEs` → `host` with `-GuestAngle`, `VulkanBatchedDescriptorSetUpdate`, optional `VulkanSnapshots`, and process-local `VK_LOADER_LAYERS_DISABLE=~implicit~` (`aether_runtime.rs:1797`).
- **Important Caveat:** Command-line flags alone (`-gpu swiftshader_indirect`, `-GuestAngle`, `VK_LOADER_LAYERS_DISABLE=~implicit~`) must be runtime-verified against the actual loaded modules/Vulkan loader on the active binary; never assume a CLI flag guarantees hardware Vulkan avoidance.

---

## 3. Agent 3 Workspace Forensic Record (`C:\Users\Zhen Li\Documents\aetherdroid-design-lab`)

### Binary Inventory & Exact SHA-256 Checksums
| Artifact Path | Present | Size | Last Modified | SHA-256 |
|---|---|---|---|---|
| `cargo-target\release\AetherDroid.exe` (pre-hardening build) | Replaced | `7.45 MB` | `2026-12-28T14:59:13` | `6FF25A5854859E5F99CB1E0835673C477660BD559074BDB408541CD3F3B6D254` |
| `cargo-target\release\AetherDroid.exe` (post-hardening fail-closed build) | Superseded | `7.50 MB` | `2026-12-28T17:34:00` | `9B90359C7E45217A451791455C8F74158F13300814769716CFD6FB153ACBE045` |
| `cargo-target\release\AetherDroid.exe` (final integrated + Agent 1 schema v1 + live E2E hardened build) | Superseded | `7.61 MB` | `2026-12-28T18:09:50` | `888EA97F4657E50085421236AB216F8B9E9C3913CCEBABC52D743EEBA076F73A` |
| `cargo-target\release\AetherDroid.exe` (unified `release/v0.9.2-rc` + `feat/v092-rc-visual-integration`, Codex PASS) | Yes | `7.9 MB` | `2026-12-28T22:20:00` | `0D491697C3506926B7F5601D8CD66D3D3542DB56B7B0ADFB084561CE1A4D43EB` |
| `cargo-target\release\aetherdroidd.exe` / `aetherdroid-daemon.exe` | **Absent** | — | — | Not built in Agent 3 workspace |
| `aether-vm-x86_64.exe` / QEMU / gfxstream runtime | **Absent** | — | — | Not built or launched in Agent 3 workspace |

### Process & Workload Audit for Agent 3
- **Baseline Commits:** `aetherdroid` `449dc486`, `aetherlink-android` `ddcbad3b`, `aetherdroid-docs` `e36351c6`.
- **VM Launches / Snapshots / Host-Vulkan Workloads by Agent 3:** **ZERO.**
  - All desktop visual QA runs executed `AetherDroid.exe` (pure OpenGL `eframe/egui` UI only) with `AETHERDROID_NO_AUTOSTART=1`, isolated dummy port `49888`, and offline `--qa-fixture` data.
  - All Android visual QA runs executed strictly on the JVM via Robolectric 4.14.1 (`@GraphicsMode(NATIVE)`) — zero Android emulators, zero ADB installs to `emulator-5580` or `R5CT43RHBYV`, and zero snapshot operations were performed.

---

## 4. Suspected Trigger vs. Proven Causal Mechanism

- **Suspected Trigger (Not Yet Causally Proven):** Concurrent host-Vulkan Android emulator VM workloads (`gfxstream` / `GuestAngle` / `VkDevice` creation & teardown / snapshot operations) interacting with stale or uncoordinated runtime binaries across multiple agent workspaces on the AMD Radeon RX 9070 XT (`32.0.32031.5009` / Adrenalin `26.12.1`).
- **Remaining Uncertainties:**
  1. No crash dump / TDR `4101` stack was written to disk during the hard freezes; exact kernel/driver lock site remains unconfirmed.
  2. Exact process trees and launch arguments of the concurrent VMs active at `12:50:40 PM` and `2:30:14 PM` require consolidation with Agent 1, Agent 2, and Agent 4 logs.
  3. Whether `-gpu swiftshader_indirect` completely avoids loading `amdvlk64.dll` / creating any host `VkDevice` on the exact patched `aether-vm-x86_64.exe` must be verified via live module/loader inspection by Agent 1 in a controlled test window.

---

## 5. Mitigations Applied in Agent 3's GUI & QA Layer

Even though Agent 3 launched zero VMs, our audit uncovered latent GUI risks (silent unverified daemon autostart and ungated VM/batch/snapshot triggers). We implemented:

1. **Fail-Closed Lab Safety Client (`crates/aetherdroid-gui/src/lab_safety.rs`):**
   - Zero-dependency FIPS 180-4 SHA-256 verification for both `AetherDroid.exe` and resolved `aetherdroidd.exe`.
   - Reads Agent 1's machine-wide Aether Lab Coordinator policy/state (`AETHER_LAB_COORDINATOR_DIR`, `%ProgramData%\AetherDroid\lab-coordinator`, `%LOCALAPPDATA%\AetherDroid\lab-coordinator`) and `EMERGENCY_STOP` flags.
   - **Fail-closed behavior:** Blocks daemon autostart, single/batch VM starts, hardware VM restarts, and snapshot creation whenever Emergency Stop, malformed required policy, stale daemon/GUI SHA-256 mismatch, GPU driver fault, active workstation gaming, or concurrent host-GPU VM limits apply.
2. **Centralized 4-Mode Runtime Graphics Policy UI (`modals.rs`, `main.rs`):**
   - Supports `Safe software QA`, `Single-instance hardware testing`, `Approved multi-instance hardware testing`, and `Normal consumer gaming` without sacrificing hardware acceleration for normal consumers.
   - Defaults new Create Device dialogs to `Software (SwiftShader)` when `AETHER_LAB_MODE=safe_software_qa` is active, and clearly labels `Host GPU` vs `ANGLE (Indirect)` vs `Software (SwiftShader)`.
   - Exposes live coordinator status, GPU VM budget, and exact executable SHA-256 digests inside `Tools -> Performance -> Host Safety & Runtime Integrity`.
3. **Verification Status:**
   - Rust formatting, `clippy -D warnings`, and unit tests (including NIST SHA-256 vectors and fail-closed coordinator/checksum/concurrency tests) verified locally.
   - **Explicit Honesty Gate:** Patched GUI code, successful compilation, and passing unit tests do **NOT** prove that the host workstation desktop freeze is resolved. Hardware-accelerated VM testing remains suspended pending Agent 1's coordinator validation, Agent 4's independent re-audit, and explicit user testing-window approval.
