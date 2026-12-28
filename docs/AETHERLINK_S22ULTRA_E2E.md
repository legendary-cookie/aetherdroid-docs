# AetherLink Live E2E Validation on Physical Samsung Galaxy S22 Ultra & >180 s SHM v2 → `h264_amf` Stream (v0.9.x)

Raw machine-captured JSON artifact: `benchmarks/v09x_s22ultra_e2e.json` (generated end-to-end by `scripts/run_v09x_s22ultra_stream_e2e.ps1` on `2026-12-28T07:21:58Z`).

## Test Hardware & Security Posture

- **Mobile Client:** Samsung Galaxy S22 Ultra (`SM-S908E`, USB serial `R5CT43RHBYV`)
- **Client OS:** Android 14 (API 34, Security Patch `2024-07-01`, SELinux `Enforcing`, unrooted, bootloader locked)
- **Client Battery / Thermal:** `80%` charge, `28.6 °C`
- **Installed Companion App:** `dev.aetherdroid.link` (native Kotlin + Jetpack Compose)
- **Host Workstation:** AMD Ryzen 7 9700X, AMD Radeon RX 9070 XT 16 GB (`h264_amf` hardware encoder), 32 GB DDR5, Windows 11
- **Emulator Runtime:** Independent source-built `aether-vm-x86_64.exe` running `AetherOS 16` (`6.12.38-android16-aetheros+`) with Win32 SHM v2 framebuffer (`Local\AetherDroidFB_<port>_<nonce>`)

## Direct SHM v2 → AMD AMF H.264 Pipeline (v0.9.x Hardening)

In v0.9.x (`crates/aetherdroid-daemon/src/stream.rs::stream_android_h264_from_shm`), AetherLink H.264 streaming was upgraded and hardened with:
1. **Priority 0 Win32 SHM v2 → Hardware GPU Encode (`h264_amf` / `h264_nvenc` / `h264_qsv`, with automatic `libx264` fallback only if hardware probes fail):** Bypasses both gRPC screenshot polling and `adb exec-out screenrecord` (eliminating the 180-second `screenrecord` restart hitch).
2. **Async Startup Handshake & Explicit Diagnostics:** Confirms first SHM frame + first encoded Annex-B output chunk before committing HTTP 200 (falling back cleanly to gRPC → ADB on startup failure) and emits `X-Aether-Stream-Transport` and `X-Aether-Stream-Encoder` headers.
3. **Bounded Backpressure, Concurrency Cap & Auth Revocation Teardown:** Enforces per-instance/global concurrent stream limits (`429 Too Many Requests`), replaceable latest-frame slot (idle-only keepalive), in-band FFmpeg restart on guest SHM resolution flips, bounded send/write/encoder-stall deadlines, and independent authorization-revocation polling with guaranteed child kill + reap (covered by automated regression tests `stalled_consumer_and_auth_revocation_release_stream_resources_bounded`, `shm_resolution_change_restarts_encoder_without_freezing`, and `shm_startup_failure_returns_none_for_fallback`).

## Live Measured Results (`benchmarks/v09x_s22ultra_e2e.json`)

| Test Case | Client / Transport | Measured Result | Status |
| :--- | :--- | :--- | :--- |
| **Native Companion App Launch on S22 Ultra** | `dev.aetherdroid.link` (on-device UI) | Launched cleanly (`PID 27961`, battery `80%`, thermal `28.6 °C`). *Note: native companion app UI launch is reported distinctly from the HTTP client H.264 stream tests below; in-app MediaCodec decoder playback was not instrumented in this run (`companion_app_video_decoder_verified: false`).* | **PASS (Launch)** |
| **S22 Ultra `adb reverse` Health Check** | S22 Ultra `curl` → `127.0.0.1:47290/api/v1/health` | `HTTP 200` (`ads:false, telemetry:false`) in **81.35 ms** (includes `adb shell` process launch) | **PASS** |
| **S22 Ultra HTTP Snapshot (`screen.jpg`)** | S22 Ultra `curl` → `aetherdroidd` `/screen.jpg` *(endpoint supports SHM v2 with gRPC/ADB fallback; transport header not recorded)* | `HTTP 200`, **`81,646 bytes`** in **`27.18 ms`** (`curl` `time_total`) | **PASS** |
| **S22 Ultra 6 s HTTP `curl` H.264 Stream Capture** | S22 Ultra `curl` → `aetherdroidd` → SHM v2 → `h264_amf` | `HTTP 200`, **`142,368 bytes`**, verified headers **`X-Aether-Stream-Transport: shm_v2`** & **`X-Aether-Stream-Encoder: h264_amf`** | **PASS** |
| **Sustained >180 s Continuous Single-Connection H.264 Stream** | Host `HttpClient` → `aetherdroidd` → SHM v2 → `h264_amf` | **`185.03 s`** continuous stream without hitch past 180 s (`5,274,815 bytes`, avg `228.1 kbps`, **`7,176` Annex-B NAL units**, `X-Aether-Stream-Transport: shm_v2`, `X-Aether-Stream-Encoder: h264_amf`; steady `357–504 KB` per 15 s bucket across all 12 buckets through `t=180.0 s`) | **PASS** |
| **Live Touch + Swipe Input During Stream** | `POST /touch` & `POST /swipe` at `t=25 s` | `live_input_during_stream_ok: true` in `benchmarks/v09x_s22ultra_e2e.json` *(harness console logged `touch_transport=grpc swipe_transport=grpc`; transport strings are not persisted as separate JSON fields)* | **PASS** |
| **Guest Orientation Commands During Stream** | `user_rotation=1` (`t=65 s`) → `user_rotation=0` (`t=110 s`) | Stream stayed open and emitted `1,237,316 bytes` after the portrait command and `2,115,814 bytes` after the landscape command *(note: the live harness did not verify changed SHM pixel dimensions or client-decoded frame orientation; in-band encoder restart on dimension flips is verified separately by Rust regression test `shm_resolution_change_restarts_encoder_without_freezing`)* | **PARTIAL (Continuity Verified)** |
| **Client Disconnect Cleanup Poll** | Close HTTP client at `t=185.03 s` | Sampled at `t+2.0 s` (`ffmpeg_children_after_disconnect: 1` while still within the `3.0 s` `send_timeout` window; disconnect-specific teardown to `0` remains an unresolved observation in this recorded run because it was not re-polled before Step 4) | **OBSERVED (1 at 2 s poll; unresolved)** |
| **Live Paired-Device Session Revocation** | Separate experiment: pair device → open `stream.h264` → `POST /api/v1/link/devices/{id}/revoke` | **`stream_closed_on_revoke: true`** with EOF observed in **`39.7 ms`**; **`ffmpeg_children_after_revoke: 0`** sampled **`500 ms`** after EOF *(note: `scripts/run_v09x_s22ultra_stream_e2e.ps1` has since been hardened to assert HTTP 200, H.264 Content-Type, transport/encoder headers, and initial Annex-B start code before revoking, plus stateful cross-chunk Annex-B NAL counting)* | **PASS (Qualified)** |

## Honest Scope Notes

- The sustained host stream and S22 Ultra 6 s `curl` capture above verified `X-Aether-Stream-Transport: shm_v2` and `X-Aether-Stream-Encoder: h264_amf` response headers using HTTP clients; the historical revocation run in `benchmarks/v09x_s22ultra_e2e.json` did not persist transport, encoder, or initial Annex-B headers (the hardened `scripts/run_v09x_s22ultra_stream_e2e.ps1` now enforces exact `video/h264` Content-Type, transport/encoder headers, bounded initial Annex-B verification, bounded revoke API `revoked: true`, single-deadline 5 s EOF wait with failure-path JSON serialization, pre-dispose child sampling, best-effort `finally` revocation retry with warning on error, and outer `try/finally` stream/reverse/VM teardown). Native on-device `MediaCodec` decoder telemetry inside `AetherLink` Android (`dev.aetherdroid.link`) remains tracked separately (`companion_app_video_decoder_verified: false`), and Agent 2's `aetherlink-android#1` adds low-latency `MediaCodec` hints and tiered recovery for selective integration.
- Full WebRTC ICE/STUN/TURN external-network mobile-data streaming and bidirectional Opus audio streaming remain tracked for v1.0.
- No personal data was modified on the S22 Ultra; temporary `adb reverse tcp:47290` and temporary paired test device were revoked/removed after testing; device remained unrooted and `Enforcing`.
