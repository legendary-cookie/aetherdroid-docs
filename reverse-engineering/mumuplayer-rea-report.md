# MuMuPlayer 6.8.24.0 (Android 12/15) — REA Binary & Architecture Investigation

- **Target:** `C:\Program Files\Netease\MuMuPlayer` (Installed local copy, version `6.8.24.0`, product `MuMu6.0`, channel `gw-overseas12`)
- **Tool:** REA CLI `7.2.0` (`npx -y rea-agents@7.2.0`)
- **Evidence Directory:** `docs/reverse-engineering/rea-evidence/`
- **Scope:** Lawful read-only static inspection of PE headers, binary hardening flags, PE imports, directory layout, configuration files, and Windows service registration. No DRM/anti-cheat circumvention, no code copying, no unauthorized modification.

## 1. Observed Footprint & Service Registration [Verified]
- **Total install footprint:** **6,892.74 MB** (~6.89 GB) on `C:\Program Files\Netease\MuMuPlayer`.
- **Duplicated DLL trees:** Complete copies of `Qt5*.dll`, `QCefView.dll`, `opencv_*4.dll`, `Poco*.dll`, `sentry.dll`, `SDL2.dll`, `icudt71.dll`, `adb.exe`, `7za.exe`, and `aria2.exe` are shipped **three times** across `nx_main\`, `nx_device\12.0\shell\`, and `nx_device\15.0\shell\`.
- **Always-on background service:** `MuMuPlayerRemoteService` is registered with `StartType = Automatic` and status `Running` even when no emulator instance is active.
- **Telemetry / reporting artifacts:** `nx_main\MuMuStatisticsReporter.exe`, `nx_main\sentry.dll`, `report_data\api_data_report_0.jsonl`.
- **Hypervisor configuration (`configs\hypervisor_config.json`):** `MuMuVMM` v6.3.51.0 installed at `C:\Program Files\MuMuVMMVbox` with ring-0 drivers `MuMuVMMDrv.sys`, `MuMuVMMNetAdp.sys`, `MuMuVMMNetAdp6.sys`, `MuMuVMMNetFlt.sys`, `MuMuVMMNetLwf.sys`.
- **Renderer probe (`configs\shell_config.json`):** Probes `dx11` (`libEGL`), `ngl`, and `vk` (`libEGL`), auto-selecting `vk` on the host AMD Radeon RX 9070 XT. Out-of-process graphics components include `nevkms.exe`, `libRenderer.dll` (13.9 MB), `libEGL.dll`, `libGLESv2.dll`, `nrd_renderer_ipc.dll`, and `VAddressDevice.dll`.

## 2. REA Binary Hardening Evidence [Verified]

| Binary | Size (Bytes) | SHA-256 (prefix) | REA Evidence ID | ASLR | High-Entropy VA | NX/DEP | CFG (`guard_cf`) | Force Integrity | Authenticode Present |
|---|---:|---|---|---|---|---|---|---|---|
| `MuMuNxMain.exe` | 1,489,344 | `d18c6455ba00` | `ev_5a3aa7f8fbcc` | enabled | enabled | enabled | **disabled** | **disabled** | enabled |
| `MuMuVMMHeadless.exe` | 220,664 | `0ca4cb989c59` | `ev_283cd0ca1bb6` | enabled | **disabled** | enabled | **disabled** | **disabled** | enabled |
| `libRenderer.dll` | 13,897,720 | `046851f91784` | `ev_c0289dca9194` | enabled | enabled | enabled | **disabled** | **disabled** | enabled |
| `nevkms.exe` | 668,152 | `cd58e6d72e66` | `ev_8aa6ee2dd36d` | enabled | enabled | enabled | **disabled** | **disabled** | enabled |
| `nemu-inputmanager.dll` | 1,443,776 | `7dfff1bdbe89` | `ev_e4faa4e9610e` | enabled | enabled | enabled | **disabled** | **disabled** | enabled |

## 3. REA PE Import Evidence [Verified]
- **`MuMuVMMHeadless.exe`** (REA Evidence ID `ev_123b21cd2f0d`, 8 DLLs / 158 imports):
  - Imports `MSVCR100.dll` (Visual C++ 2010 CRT), `MuMuVMMRT.dll` (VirtualBox IPRT: `RTR3InitExe`, `RTThreadCreate`, `RTSemEventWait`, `RTLogRelGetDefaultInstanceEx`), `ole32.dll`, `OLEAUT32.dll`, `RPCRT4.dll` (`CStdStubBuffer_Invoke`), `USER32.dll`, `KERNEL32.dll`, `ADVAPI32.dll`.
  - **Architectural conclusion [Verified]:** MuMuPlayer's VM host process is a direct derivative of Oracle VirtualBox's `VBoxHeadless` using COM/RPC out-of-process management and a ring-0 VirtualBox driver (`MuMuVMMDrv.sys`).

## 4. Engineering Takeaways for AetherDroid
1. **Eliminate ring-0 drivers and VC++ 2010 legacy stacks:** Use native Windows Hypervisor Platform (`WinHvPlatform.dll`) from modern Rust (MSVC 2022+ toolchain with ASLR, High-Entropy VA, NX, and Control Flow Guard).
2. **Eliminate DLL duplication & CEF/Qt bloat:** Ship a single compact Rust workspace (<30 MB total core binaries vs 6.89 GB MuMuPlayer install).
3. **Eliminate unwanted background services & telemetry:** Zero automatic background services when not explicitly enabled by the user; zero telemetry reporters.
4. **Match & surpass graphics and multi-instance UX:** Support hardware-accelerated Vulkan/D3D12/ANGLE rendering, fast CLI/REST automation, and clean multi-instance density without duplicated shells.
