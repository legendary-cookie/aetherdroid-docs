# GPU_COMPARISON.md — Multi-Vendor Hardware GPU & Video Encoding Validation

## 1. Identical-FFmpeg Head-to-Head Hardware Video Encoding (AMD AMF vs. NVIDIA NVENC)
- **Identical Binary:** `ffmpeg version 9.1-full_build-www.gyan.dev` (same executable deployed to Gigabyte G5 KD via SCP and cleaned up immediately afterward: `Removed=True`).
- **Identical Workload:** `testsrc2`, 300 frames (5 seconds @ 1920×1080 60 fps), target bitrate `8 Mbps`, null muxer.

| Hardware Target | GPU | Encoder | Status | Encode Time (300 frames) | Encoding FPS | Headroom vs. 1080p60 |
|---|---|---|---|---:|---:|---:|
| **Primary Workstation** | **AMD Radeon RX 9070 XT (16 GB)** | **`h264_amf`** | **PASS** | **`839 ms`** | **`357.7 fps`** | **5.96× real-time** |
| **Primary Workstation** | **AMD Radeon RX 9070 XT (16 GB)** | **`hevc_amf`** | **PASS** | **`625 ms`** | **`479.8 fps`** | **8.00× real-time** |
| **Gigabyte G5 KD** | **NVIDIA GeForce RTX 3060 Laptop** | **`h264_nvenc`** | **PASS** | **`3,422 ms`** | **`87.7 fps`** | **1.46× real-time** |
| **Gigabyte G5 KD** | **NVIDIA GeForce RTX 3060 Laptop** | **`hevc_nvenc`** | **PASS** | **`1,071 ms`** | **`280.0 fps`** | **4.67× real-time** |

## 2. Live Android 14 Guest 3D Graphics Acceleration Proof
- **Vulkan (`adb shell cmd gpu vkjson`):** `vulkan_verified: true`, `device_name: "AMD Radeon RX 9070 XT"`, `vendor_id: 4098` (`0x1002`), `api_version: 4206592` (**Vulkan 1.3.0**).
- **OpenGL ES (`dumpsys SurfaceFlinger`):** `Android Emulator OpenGL ES Translator (AMD Radeon RX 9070 XT), OpenGL ES 3.1 (4.5.0 Core Profile Context 26.11.2.261114)`.
- **Real App `dumpsys gfxinfo` p50 Frame Times:** `17–21 ms` across `AetherLink`, `2048`, `ShatteredPixelDungeon` (OpenGL ES), `Termux`, `AnkiDroid`, and `VLC`.

## 3. Intel Lunar Lake Hardware Validation (ASUS TP3407S)
- **Verified Hardware:** `Intel Core Ultra 7 258V` · `Intel Arc 140V GPU (16 GB)` · `31.45 GB RAM` · `WinHvPlatform.dll = True`.
