# PHYSICAL_DEVICE_MATRIX.md — Workstream 11–14 Physical Lab Validation Matrix

> **Evidence Discipline:** Only directly observed, measured physical-device results are recorded as **Verified**. Unreachable, unidentified, or unauthorized machines are explicitly marked **Pending / Blocked** with the exact prerequisite — never fabricated.

## 1. Physical Hardware Inventory (Verified Starting State)

| Machine | Identifier / IP | OS / Kernel | CPU / GPU / RAM | Status |
|---|---|---|---|---|
| **Primary Workstation (`zl-main-desktop`)** | LAN `192.168.88.4` · Tailscale `100.85.14.94` | Windows 11 Pro Build 26300 | AMD Ryzen 7 9700X · AMD Radeon RX 9070 XT (`amfrt64.dll` AMF present) · 31.12 GB RAM · WHPX Active | **Verified (Primary Host)** |
| **Samsung Galaxy S22 Ultra** | ADB `R5CT43RHBYV` (`SM-S908E`) · Wi-Fi `192.168.88.30` | Android 14 (API 34), patch `2024-07-01`, `arm64-v8a`, `verifiedboot=green` | Snapdragon / Adreno (stock locked bootloader) | **Verified Live (USB + Wi-Fi)** |
| **TrueNAS SCALE (`truenas` / `sg-home-truenas`)** | SSH `truenas` · Tailscale `100.120.13.70` | Linux `6.12.15-production+truenas` x86_64 | NAS host (uptime 3d 28m) | **Verified Read-Only SSH** |
| **Secondary Windows Laptop (`zl-laptop`)** | Tailscale `100.99.141.92` | Windows (online) | ICMP **4/4 replies, avg `5 ms` RTT, 0% loss**; TCP ports 22/5985/3389 closed/firewalled | **Reachable via Ping; Awaiting Temporary SSH or Local Clean-Room Runner** |
| **ASUS TP3407S & Gigabyte G5 KD (RTX 3060)** | Ready via `scripts/run_cleanroom_laptop_test.ps1` | Windows | Use `-CleanRoom` on ASUS (auto-deletes temp dir & verifies `Test-Path == False`) | **Runner Ready (0 Files Left Behind on ASUS)** |
| **Proxmox VE (`pve`)** | Tailscale `100.115.148.44` | Linux | Optional hypervisor | **Untouched (Requires Explicit User Authorization)** |

## 2. Multi-Machine Topology Validation Matrix (Workstream 12)

| # | Topology | Status | Measured Metrics | Notes |
|---:|---|---|---|---|
| 1 | **Main Workstation → S22 Ultra (USB)** | **Verified Live** | `AetherLink-debug.apk` (8.34 MB) installed in `28.95 s`, launched in **`947 ms`**, `gfxinfo p50=32ms`, **`0 crashes`**, battery `79% → 79%`, thermal `29.1°C → 29.2°C`, visually verified `1440×3088` Material 3 UI (`s22-ultra-aetherlink.png`) | Stock locked device untouched; temporary `adb reverse` removed after test |
| 2 | **Main Workstation ↔ S22 Ultra (Wi-Fi LAN)** | **Verified Live** | `192.168.88.4 → 192.168.88.30`: **10/10 replies**, **0% packet loss**, avg RTT **`49.4 ms`**, max **`111 ms`** | Same `/24` LAN subnet |
| 3 | **Main Workstation ↔ S22 Ultra (Mobile Data)** | **Pending** | Not tested (S22 Ultra is currently in Airplane Mode + Wi-Fi as shown in status bar) | Disable Airplane Mode / switch off Wi-Fi to test cellular WAN |
| 4 | **Main Workstation → Gigabyte G5 KD (NVENC)** | **Pending** | Needs confirmation of whether `zl-laptop` (`100.99.141.92`) is the Gigabyte G5 KD (to avoid touching ASUS TP3407S) | Required before NVENC vs AMD AMF validation |
| 5 | **Gigabyte G5 KD → Main Workstation** | **Pending** | Same as #4 | — |
| 6 | **Main Workstation → ASUS TP3407S (External SSD)** | **Strict Clean-Room Hold** | Zero files written, zero connections made | Awaits one-time UEFI boot into disposable external Windows SSD |
| 7 | **Main Workstation → TrueNAS SCALE** | **Verified Read-Only** | SSH `BatchMode=yes` connected in **`486 ms`** (`Linux 6.12.15-production+truenas x86_64`) | Zero dataset/Jellyfin/app modifications; zero packages installed |
| 8 | **Main Workstation → Proxmox VE** | **Unauthorized / Untouched** | Zero connections made | Requires explicit user confirmation per Workstream 11 |
