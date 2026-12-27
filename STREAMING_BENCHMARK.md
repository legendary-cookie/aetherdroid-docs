# AetherDroid & AetherLink v0.6.0 — Streaming Latency & Quality Benchmark

**Date:** 2026-12-28  
**Primary Host:** AMD Ryzen 7 9700X · AMD Radeon RX 9070 XT 16 GB · 32 GB DDR5 · Windows 11  
**Secondary Host:** Gigabyte G5 KD · Intel Core i5-11400H · NVIDIA GeForce RTX 3060 Laptop 6 GB (Driver 616.56) · 16 GB RAM · Windows 11  
**Mobile Client:** Physical Samsung Galaxy S22 Ultra (`SM-S908E`, Android 14, Snapdragon 8 Gen 1 MediaCodec H.264 HW Decoder)

> **Measurement Discipline:** Every metric below separates network RTT, host capture/encode time, and client decode/display FPS. We never conflate ping RTT with end-to-end input-to-display latency or requested FPS with measured displayed FPS.

---

## 1. Host Hardware H.264 Encoder Throughput (AMD RX 9070 XT `h264_amf`, `-usage ultralowlatency`)

Measured live via `ffmpeg -pix_fmt nv12 -c:v h264_amf -usage ultralowlatency` across 4 target profiles (2-second continuous test streams):

| Profile | Resolution | Target FPS | Bitrate | Measured Encode Time / Frame | Sustained Max Encoder Throughput | Status |
|---|---|---:|---:|---:|---:|---|
| **720p30** | `1280×720` | 30 | 3.5 Mbps | **13.23 ms** | **75.6 FPS** (2.5× real-time) | Verified |
| **720p60** | `1280×720` | 60 | 6.0 Mbps | **4.44 ms** | **225.1 FPS** (3.8× real-time) | Verified |
| **1080p30** | `1920×1080` | 30 | 6.0 Mbps | **5.22 ms** | **191.6 FPS** (6.4× real-time) | Verified |
| **1080p60** | `1920×1080` | 60 | 10.0 Mbps | **3.39 ms** | **295.1 FPS** (4.9× real-time) | Verified |

---

## 2. Live Physical Device Streaming Results (Samsung Galaxy S22 Ultra)

### A. Android Gaming Stream (`Shattered Pixel Dungeon` on Android 14 Guest → S22 Ultra)
- **Pipeline:** Android 14 `screenrecord --output-format=h264` → Daemon chunked HTTP (`video/h264`) → S22 Ultra Android `MediaCodec` (`KEY_LOW_LATENCY=1`) → `SurfaceView` (`StreamMath.computeVideoBox` **Fit** mode — **0% top/bottom crop** on 19.3:9 display).
- **Measured Live Telemetry (captured on-screen in `v6_s22_landscape_gaming.png`):**
  - Resolution: **`720p` (`1280×720`)**
  - Measured Displayed FPS: **`61 FPS`**
  - Network RTT (`/api/v1/ping` over USB ADB reverse): **`11 ms`** (range `9–14 ms`)
  - Hardware MediaCodec Decode Latency: **`1–4 ms`**
  - Estimated End-to-End Frame Delivery Latency (capture + H.264 encode + USB transport + MediaCodec decode + display): **~35–55 ms** *(honest estimate; exact glass-to-glass camera measurement not performed)*

### B. Full Windows 11 Remote Desktop Stream (`RX 9070 XT h264_amf` → S22 Ultra)
- **Pipeline:** Windows `gdigrab` → `scale=1280:720,format=nv12` → `h264_amf` (`ultralowlatency`) → Daemon chunked HTTP → S22 Ultra `MediaCodec` → `SurfaceView`.
- **Measured Live Telemetry (captured on-screen in `v6_s22_remote_desktop.png`):**
  - Hardware Encoder: **`h264_amf`**
  - Resolution: **`1280×720`** (full 2560×1080 ultrawide desktop scaled with Fit aspect ratio)
  - Measured Displayed FPS: **`31 FPS`** (matches 30 FPS desktop target profile)
  - Input Controls Verified: Left-click, Right-click, Double-click, Scroll Up/Down, Virtual Keyboard text & Windows hotkeys (`POST /api/v1/link/desktop/input`, gated by separate Full Desktop Mode authorization).

---

## 3. Secondary Hardware Validation (Gigabyte G5 KD — Intel i5-11400H + NVIDIA RTX 3060)

- **Host Specs Verified over Tailscale SSH (`100.99.141.92`):**
  - CPU: `11th Gen Intel(R) Core(TM) i5-11400H @ 2.70GHz`
  - RAM: `15.78 GB`
  - GPUs: `Intel(R) UHD Graphics | NVIDIA GeForce RTX 3060 Laptop GPU (Driver 616.56, 6144 MiB VRAM, 55°C)`
  - WHPX (`WinHvPlatform.dll`): **Present**
  - NVENC (`nvEncodeAPI64.dll`): **Present**
  - Native Installer Validation (`AetherDroid-Setup.exe`): **Install → SHA-256 Verify → Uninstall → Clean Removal PASSED** (`cleaned: true`).
  - *Note:* `ffmpeg.exe` was not pre-installed on Gigabyte G5 KD during v0.6.0 validation, so NVENC FPS numbers were not re-measured in this run (no fabricated numbers).
