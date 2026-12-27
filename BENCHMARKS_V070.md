# AetherDroid v0.7.0 — Native gRPC Runtime Bridges & ARM64 Architecture Benchmarks

**Date:** 2026-12-28  
**Host:** AMD Ryzen 7 9700X · AMD Radeon RX 9070 XT 16 GB · 32 GB DDR5 · Windows 11  
**Guest Verified Live:** Android 15 (`google-15-arm64`, `ro.build.version.release=15`, `ro.product.cpu.abilist=x86_64,arm64-v8a`, `ro.dalvik.vm.native.bridge=libndk_translation.so`)

---

## 1. Before vs. After: Replacing the 3 Wrapper Bridges

| Runtime Bridge | Previous Implementation (v0.6.0) | New Native v0.7.0 Implementation | Measured Live Improvement |
|---|---|---|---|
| **1. Input Transport** | `adb shell input` subprocess (`60.46 ms` median, single-pointer only) | Persistent loopback HTTP/2 `tonic` gRPC (`EmulatorController::sendTouch` / `sendKey` / `sendMouse` / `setClipboard`, `TCP_NODELAY`) | **`1.19 ms` median (`1.03 ms` min)** for simultaneous 2-pointer multi-touch (**`50.8× faster`**); `4.58 ms` `sendKey` |
| **2. Local Desktop Display** | `adb exec-out screenrecord` → FFmpeg H.264 decode pipe / `444 ms` `adb screencap` PNG | Native `EmulatorController::streamScreenshot(RGBA8888)` → `/api/v1/instances/{id}/stream.rgba` straight into `egui::TextureHandle` (zero FFmpeg, zero PNG!) | **`60.2 FPS` locked** (`181 frames / 3.01 s`, **`119 MB/s`** raw RGBA during live *Shattered Pixel Dungeon* gameplay); `76.1 ms` gRPC→JPEG thumbnail (**`5.8× faster`** than `444 ms` PNG) |
| **3. Remote H.264 Display** | `adb exec-out screenrecord` (180 s segment restart hitch) | Continuous gRPC `RGBA8888` → host GPU encoder (`h264_amf` / `h264_nvenc` / `h264_qsv`) | **Zero 180 s restart hitch**, verified live Annex-B H.264 stream on RX 9070 XT `h264_amf` |
| **4. Guest Image & ARM64 Games** | Hardcoded `android-34/default/x86_64` (x86_64 only) | User-side official SDK bootstrapper (`aetherdroid-cli bootstrap --image google-15-arm64`, `POST /api/v1/images/install`, Desktop Create Device selector) | **Android 15 `google_apis` live**, `arm64-v8a` + `libndk_translation.so` verified inside guest |
| **5. Guest OS Customization** | Manual `adb install AetherHome.apk` | Automatic post-boot hook (`provision_aether_home`) on every AOSP instance | Zero-touch tablet launcher provisioning verified on first boot of `Android15-ARM64` |

---

## 2. Automated Verification

- **`cargo fmt --all -- --check`**: **PASS**
- **`cargo clippy --workspace --all-targets -- -D warnings`**: **PASS (0 warnings across 14 crates)**
- **`cargo test --workspace`**: **45 / 45 PASS** (including `grpc::tests::touch_and_keyboard_protobuf_roundtrip_matches_aosp_wire_tags` and `grpc::tests::android_keycode_mapping_covers_nav_and_dpad_keys`)
- **`aetherlink-android` JVM Unit Tests (`StreamMathTest`)**: **6 / 6 PASS**
- **Total Automated Tests**: **51 / 51 PASS**
