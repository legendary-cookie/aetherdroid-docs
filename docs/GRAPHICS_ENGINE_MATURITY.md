# AetherDroid v0.9.x — Graphics Engine Maturity & Rendering Architecture Audit

## 1. Architecture Overview (Independent Source-Built `libgfxstream_backend.dll` + Win32 SHM v2)

AetherDroid's graphics stack is built directly from our pinned source tree (`aether-runtime-src` -> `libgfxstream_backend.dll`, zero Qt, zero Google prebuilt `emulator.exe`) and runs across three verified desktop GPU architectures:

| Host GPU | Verified Driver / API | Accelerated Path in AetherDroid v0.9.x | Verified Status |
| :--- | :--- | :--- | :--- |
| **AMD Radeon RX 9070 XT 16 GB** (Primary Workstation) | Adrenalin `26.12.1` (`amdvlk64.dll` 2.0.424, Vulkan **1.4.367**, OpenGL **4.5.0 Core Profile**) | Hardware OpenGL ES 3.0 Translator (`-GuestAngle`, `skiagl`) + Native Hardware Vulkan 1.4 passthrough (`ranchu` ICD, `VK_DEVICE_TYPE_DISCRETE_GPU`) + AMD AMF (`h264_amf`) | **LIVE VERIFIED** (85/87 APKs, 0 VM faults) |
| **Intel Arc 140V 16 GB** (ASUS TP3407S, Clean-Room) | WDDM `32.0.101.8860`, Vulkan **1.4.348**, Intel QSV H.264/HEVC/VP9/AV1 MFTs | Hardware Vulkan 1.4 + OpenGL ES + Intel Quick Sync (`h264_qsv`) | **CLEAN-ROOM VERIFIED** (`0` residual files) |
| **NVIDIA RTX 3060 Laptop GPU** (Gigabyte G5 KD, v0.4.0 reference) | NVIDIA WDDM + `h264_nvenc` / `NVDEC` | Hardware Vulkan / OpenGL ES + NVENC (laptop offline during v0.9.x re-probe; no fabricated v0.9.x runs claimed) | **REFERENCE VERIFIED (v0.4.0)** |
| **Software Fallback (`SwiftShader` / `Lavapipe`)** | Mesa Lavapipe Vulkan **1.4.344** / SwiftShader | `-gpu angle_indirect` or `-gpu swiftshader_indirect` for headless/CI/driver-isolation fallback | **LIVE VERIFIED** |

## 2. Critical Host GPU Defect Fixed in v0.9.x (AMD RDNA 4 / `amdvlk64.dll`)

During v0.9.0, `2048-OpenSource` (Chromium WebView) and `MuPDF-Native` (DocumentsUI) triggered fatal VM aborts under `-gpu host`. Root-cause investigation via live Win32 `dbghelp` (`StackWalk64` + PDB symbols) uncovered **three distinct host-side issues** that have all been fixed:

1. **Windows AMD `VulkanAllocateDeviceMemoryOnly` Leak (`emugl_config.cpp:1248`):**
   - Upstream Android Emulator enabled `VulkanAllocateDeviceMemoryOnly` for AMD GPUs (intended for Linux KVM `amdgpu` bug `b/324086743`) without an `#if defined(__linux__)` guard, erroneously stripping `HOST_VISIBLE`/`HOST_CACHED` memory types on Windows AMD GPUs.
   - **Fix:** Guarded with `#if defined(__linux__)` in `aether-runtime/patches/aether-runtime-combined.patch` and rebuilt `aether-vm-x86_64.exe`.
2. **Third-Party Desktop Overlay Implicit Vulkan Layers:**
   - Live module inspection caught `we-graphics-hook64.dll` (Wallpaper Engine/OBS Vulkan hook) and registry-installed `EOSOverlayVkLayer-Win64`, `SteamOverlayVulkanLayer64`, and `SteamFossilizeVulkanLayer64` injecting into headless `aether-vm-x86_64.exe` processes.
   - **Fix:** `aether_runtime.rs` now launches every headless VM with `VK_LOADER_LAYERS_DISABLE=~implicit~` plus per-layer disable flags; live module verification confirmed **0 third-party hook DLLs loaded**.
3. **`GuestAngle` + `skiavkthreaded` `VK_ERROR_DEVICE_LOST` in `readColorBufferToBytesLocked`:**
   - Under `GuestAngle`, `FrameBuffer::Impl::m_emulationGl` is `nullptr`, forcing `doPostCallbacks` into `VkEmulation::readColorBufferToBytesLocked` (`vk_common_operations.cpp:3607`) while WebView/DocumentsUI concurrently invoke `vkCreateInstance` (`vk_decoder_global_state.cpp:1501`), causing `amdvlk64.dll` 26.12.1 to return `VK_ERROR_DEVICE_LOST`.
   - **Fix:** Switched default desktop feature set in `aether_runtime.rs` to `-GuestAngle` (hardware OpenGL ES 3.0 Translator over AMD OpenGL 4.5 Core Profile for Android HWUI/GLES while keeping full hardware Vulkan 1.4 passthrough active for Vulkan apps and games such as `Godot4-Vulkan-3D` and `SuperTuxKart`). Result: **0 VM faults across all 87 consecutive test APKs**.

## 3. Frame Transport & Zero-Copy Roadmapping (SHM v2 vs DXGI / D3D11 / Vulkan Interop)

| Transport Stage | Current v0.9.x Implementation | Measured Performance | Roadmap (v1.0) |
| :--- | :--- | :--- | :--- |
| **Local Viewport (`AetherDroid.exe`)** | Win32 Quad-Buffered SHM v2 (`Local\AetherDroidFB_<port>_<nonce>`, dynamic slot sizing up to 4K UHD, producer-PID binding, `ReaderPin` seqlock P1-14 hardened) | **2.47 ms** end-to-end SHM frame publish-to-read; **0 torn frames** across 400 concurrent resolution-flip stress iterations (`p1_14_high_contention_resolution_flip_and_final_frame_consistency`) | Shared DXGI `HANDLE` (`VK_KHR_external_memory_win32` -> `ID3D11Texture2D` / `wgpu::Texture` import) to eliminate host CPU readback copy at 120 FPS / 4K while preserving SHM v2 as universal fallback |
| **Remote Streaming (`AetherLink`)** | **Direct SHM v2 -> Hardware AMF / NVENC / QSV H.264** (`stream.rs::stream_android_h264_from_shm`, Priority 0, with automatic `libx264` fallback only if hardware probes fail, startup handshake fallback to gRPC/ADB, in-band resolution-flip FFmpeg restart, bounded backpressure/auth deadlines, and `X-Aether-Stream-Transport` / `X-Aether-Stream-Encoder` diagnostic headers) | Verified `X-Aether-Stream-Transport: shm_v2` + `X-Aether-Stream-Encoder: h264_amf`, **28.7 ms** live S22 Ultra JPEG snapshot, eliminates `adb screenrecord` 180 s restart hitch | Direct DXGI surface -> AMF/NVENC GPU-resident encode + WebRTC DataChannel input |
| **Shader & Pipeline Caching** | Host driver disk shader cache (`AMD LLPC` / `Intel` / `NVIDIA`) + gfxstream Vulkan descriptor batching (`VulkanBatchedDescriptorSetUpdate`) | **63 / 85** passing apps measured `p50 <= 19 ms` (representative steady subset `5–19 ms`: `Anuto-TD` `5 ms`, `2048` `15 ms`, `Luanti 3D` `16 ms`, `Mindustry` `16 ms`, `VectorPinball` `16 ms`, `Kodi ARM64` `16 ms`); **22 / 85** passing apps exceeded `19 ms` (startup/splash-heavy or sparse-frame runs) | Persistent per-AVD VkPipelineCache export/import across cold boots |

## 4. Frame-Time & Pacing Evidence (From Live 87-APK Run on RX 9070 XT)

Representative `dumpsys gfxinfo` 50th-percentile frame times measured during live interaction on `AetherOS 16` (`6.12.38-android16-aetheros+`, RX 9070 XT `-gpu host`):

- **2D / Arcade / TD Games:** `Anuto-TD` (`5 ms`, 129 frames), `2048-OpenSource` (`15 ms`, 51 frames), `VectorPinball` (`16 ms`, 50 frames), `Mindustry` (`16 ms`, 22 frames), `Chess-DroidFish` (`18 ms`, 230 frames).
- **3D OpenGL ES / Vulkan Engines:** `Luanti-Minetest-3D` (`16 ms`, 21 frames), `Minetest-Classic` (`16 ms`, 119 frames), `ShaderEditor-GLES` (`16 ms`, 54 frames), `OsmAnd-Maps-GLES` ARM64 (`25 ms`, 114 frames), `SuperTuxKart` (`29 ms`, 15 frames), `Godot4-Vulkan-3D` ARM64 (`PASS`, `memfd=12`).
- **Media & UI Productivity:** `Kodi-Media` ARM64 (`16 ms`, 20 frames), `KOReader` ARM64 (`16 ms`, 27 frames), `TuxPaint-SDL2` ARM64 (`15 ms`, 27 frames), `DuckDuckGo` (`15 ms`, 81 frames), `NewPipe` (`15 ms`, 64 frames).
