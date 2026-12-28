# AetherDroid v1.0 — Host-Side Latency & Frame-Pacing Audit (`DEF-PERF-002`)

**Date:** 2026-12-28  
**Scope:** `crates/aetherdroid-gui/src/emulator_window.rs`, `crates/aetherdroid-gui/src/main.rs`

## Findings
1. **SHM v2 Frame Transport (`emulator_window.rs:1473`):** Already uses Win32 event-driven `shm.wait_and_read_outcome(&mut raw, Duration::from_millis(50))` — zero coarse polling sleep on active frames. The `80 ms` sleep at line `1465` is strictly in the initial SHM attach retry loop before the first frame arrives.
2. **UI Repaint Loop (`main.rs:2008`):** Uses `ctx.request_repaint_after(Duration::from_millis(50))` (20 Hz idle fallback) while active frames trigger immediate `ctx.request_repaint()`.
3. **Next Step:** Stage-level causal latency profiling (`154–242 ms` reported in Round 3) requires a live non-gaming RX 9070 XT window to measure guest `SurfaceFlinger`, `gfxstream`, and gRPC/ADB input stages separately.
