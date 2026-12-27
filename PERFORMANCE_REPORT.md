# PERFORMANCE_REPORT.md & REMOTE_STREAMING_REPORT.md

## 1. Multi-Instance Scaling & Memory Anatomy (Ryzen 7 9700X · 32 GB DDR5)
- **1 Instance:** Boot `38.51 s` | Daemon RSS `23.75 MB` | VM RSS `3,238.15 MB` | VM Commit `14,766.65 MB` | Guest `MemAvail` `1,737 / 2,475 MB`.
- **2 Instances:** Boot `36.09 s` | Daemon RSS `24.55 MB` | VM RSS `6,467.11 MB` | VM Commit `29,684.93 MB`.
- **3 Instances:** Boot `35.41 s` | Daemon RSS `24.73 MB` (**+0.98 MB** delta across 3 live VMs) | VM RSS `9,702.30 MB` | VM Commit `44,519.01 MB`.
- **Root Cause Identified:** AOSP Android 14 enforces a `2,475 MB` guest RAM floor + ~760 MB host `qemu-system-x86_64`/`gfxstream` overhead per VM.

## 2. Cross-Vendor Native WHPX Micro-VMM Latency
- **AMD Ryzen 7 9700X (AMD-V):** `0.68 ms` median (26 COM1 serial VM exits).
- **Intel Core i5-11400H (Gigabyte G5 KD, Intel VT-x):** `0.81 ms` median (26 COM1 serial VM exits, `"AetherDroid WHPX Live OK"`).

## 3. Remote Streaming & Network Telemetry (`REMOTE_STREAMING_REPORT.md`)
- **Workstation ↔ Gigabyte G5 KD (Tailscale):** `4.2 ms` avg RTT (0% loss), SCP `58.7 Mbps`, local LAN ICMP `< 1 ms`.
- **Workstation ↔ Samsung Galaxy S22 Ultra (Wi-Fi LAN):** `49.4 ms` avg RTT (10/10 replies, 0% loss).
- **Hardware Encoding Headroom:** AMD AMF HEVC `479.8 fps` (8.0× 1080p60), NVIDIA NVENC HEVC `280.0 fps` (4.67× 1080p60).
- **Security Controls:** Full Desktop Mode verified `403 Forbidden` by default / `200 OK` when authorized; RBAC, replay protection, sliding-window rate limiting, and instant revocation verified.
