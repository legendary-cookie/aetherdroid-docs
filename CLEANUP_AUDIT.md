# CLEANUP_AUDIT.md — Workstream 14 Accountability & Clean-Room Verification

## 1. Primary Workstation (`zl-main-desktop`)
- **Generated Project Files:** `C:\Users\Zhen Li\.gemini\antigravity\scratch\aetherdroid\` (source + gitignored `runtime/`, `test-apks/`, `dist/`, `benchmarks/results/`).
- **Persistent Services / Drivers / Firewall Rules Added:** **0** (zero kernel drivers, zero Windows services, zero firewall rules, zero registry changes).
- **Temporary Test Artifacts:** Ephemeral `%TEMP%\aetherdroid-*` data directories deleted automatically in `finally` blocks after every run.

## 2. Physical Samsung Galaxy S22 Ultra (`R5CT43RHBYV`, `SM-S908E`)
- **Starting State:** Android 14 (API 34), `verifiedboot=green`, Battery `79%`, Temp `29.1°C`.
- **Modifications Made:** Installed `dev.aetherdroid.link` (`AetherLink-debug.apk`, 8.34 MB) for live testing. No personal data accessed, modified, or deleted. No rooting, bootloader changes, or system settings altered.
- **Temporary Resources Cleaned Up:**
  - `adb -s R5CT43RHBYV reverse --remove tcp:47510` & `tcp:47290` executed.
  - `/sdcard/window_dump.xml` removed.
  - `dev.aetherdroid.link` force-stopped after test (`AetherLink` remains cleanly installed for immediate use; remove anytime via `adb uninstall dev.aetherdroid.link`).
- **Ending State:** Battery `79%`, Temp `29.2°C`, 0 crashes.

## 3. ASUS TP3407S (Strict Clean-Room Verification)
- **Files Written:** **0**
- **Network Connections Initiated:** **0**
- **Internal Storage / OS Modifications:** **NONE (100% Untouched)** — `zl-laptop` on Tailscale was intentionally NOT probed via SSH/WinRM until its identity (Gigabyte G5 KD vs ASUS TP3407S) is confirmed.

## 4. TrueNAS SCALE (`truenas`)
- **Commands Executed:** Single read-only `ssh -o BatchMode=yes truenas "uname -srm; uptime"`.
- **Datasets / Jellyfin / Apps / Base OS Modified:** **NONE (0 changes)**.

## 5. Proxmox VE (`pve`)
- **Connections / Changes Made:** **NONE (0)** — held pending explicit authorization.
