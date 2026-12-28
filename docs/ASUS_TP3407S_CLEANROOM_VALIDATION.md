# ASUS TP3407S Clean-Room Hardware Validation Report (v0.9.x)

## Target Hardware & Isolation Policy

- **Host:** `LAPTOP-9O8VU7J2` (ASUS Zenbook S 14 / TP3407S)
- **CPU:** Intel Core Ultra 7 258V (Lunar Lake, 8 cores / 8 logical processors)
- **Memory:** 31.45 GB LPDDR5X
- **GPU:** Intel Arc 140V GPU (16 GB shared), WDDM Driver `32.0.101.8860`
- **OS:** Microsoft Windows 11 Pro (Build `26300`)
- **Transport:** User-authorized ephemeral Win32-OpenSSH server on LAN (`192.168.88.17:2222`, key-only authentication)
- **Clean-Room Constraint:** Zero AetherDroid binaries, SDKs, caches, AppData directories, Windows services, scheduled tasks, or Registry Run entries may remain on internal storage after validation.

## Validation Results (Executed 2026-12-28 UTC)

Raw JSON report saved to `benchmarks/asus_tp3407s_cleanroom_v09x.json` (containing both the initial clean-room bundle run and the archived `secondary_in_memory_probe` capturing `WHvGetCapability(0)`, Vulkan `1.4.348`, Intel QSV MFTs, 5 Primary->ASUS TCP LAN RTT samples, and independent zero-residue cleanup output).

| Check | Measured Result | Status |
| :--- | :--- | :--- |
| **WHPX Hypervisor API (`WHvGetCapability(0)`)** | `hr=0x00000000`, `present=True` (`WinHvPlatform.dll` operational) | **PASS** |
| **Intel Arc 140V Vulkan Enumeration (`vulkan-1.dll`)** | `Intel(R) Arc(TM) 140V GPU (16GB)` — **Vulkan API 1.4.348** | **PASS** |
| **Intel Quick Sync Video (QSV) Hardware Encoders** | `Intel Quick Sync Video H.264 Encoder MFT`, `Intel Hardware H265 Encoder MFT`, `Intel Hardware VP9 Encoder MFT`, `Intel Hardware AV1 Encoder MFT` | **PASS** |
| **Portable `aetherdroidd.exe` Startup (`--data-dir %TEMP%\aether-cleanroom-v09x\data --port 47299`)** | `/api/v1/health` ready in **1,252.5 ms**, `/api/v1/instances` authenticated API operational | **PASS** |
| **Portable `aetherdroidd.exe` Idle Memory Footprint** | **16.29 MB Working Set** / **3.00 MB Private Commit** (target: `< 30 MB`) | **PASS** |
| **Source-Built `aether-vm-x86_64.exe` CLI Check** | `-version` executed cleanly (`Android emulator version 37.2.10.0 (build_id aether-0.9.0)`), zero Qt DLL dependencies *(note: `-accel-check` is not a valid flag on `aether-vm-x86_64.exe`, recorded honestly in `runtime_probe.accel_check`)* | **PASS (CLI / Version)** |
| **LAN Connectivity to Primary Workstation (`192.168.88.4`)** | 5-sample Primary → ASUS TCP RTT (`2222`): `64.23, 5.94, 8.57, 5.19, 4.39 ms` (**avg 17.66 ms**, steady-state **~5.1 ms**) | **PASS** |

> **Scope Qualification:** WHPX capability (`WHvGetCapability`), Vulkan `1.4.348` device enumeration, and Intel QSV MFT enumeration verify host hardware/API readiness on Lunar Lake / Arc 140V; full Android 16 guest VM boot and live `h264_qsv` video encoding were not executed on ASUS to keep clean-room payload staging minimal and transient.

## Post-Cleanup Clean-Room Verification

All temporary binaries and daemon state were staged exclusively inside `C:\Users\techa\AppData\Local\Temp\aether-cleanroom-v09x` and deleted inside a PowerShell `finally` block, followed by an independent second SSH audit:

- `clean_room_root_deleted`: **`true`** (`Test-Path %TEMP%\aether-cleanroom-v09x == False`)
- `localappdata_aetherdroid_exists`: **`false`** (`%LOCALAPPDATA%\aetherdroid` never created)
- `appdata_aetherdroid_exists`: **`false`** (`%APPDATA%\aetherdroid` never created)
- `remaining_aether_processes`: **`0`**
- `remaining_aether_services`: **`0`**
- `remaining_run_keys`: **`0`**
- Independent second-session verification output: `INDEPENDENT_CHECK: temp_exists=False localappdata_exists=False procs=0`

## Secondary Laptop Status — Gigabyte G5 KD

Re-probed during v0.9.x validation on both LAN (`192.168.88.35:22`) and Tailscale (`100.99.141.92:22`); both endpoints timed out (laptop powered off / offline). NVIDIA NVENC comparison results remain anchored to the verified v0.4.0 Gigabyte G5 KD session (`RTX 3060 Laptop GPU`), and no fabricated v0.9.x runs are claimed for the offline machine.
