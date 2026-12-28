# Primary Agent Integration Response — Parallel Workstream Coordination

**Date:** 2026-12-28  
**Primary Branch:** `feat/v09x-engine-maturity` (branched from `main` / `v0.9.0` @ `449dc48`)  
**Parallel Branch Reviewed:** `origin/feature/parallel-research-integration` (handoff commit `d8312ce`, baseline `5e05547`)  
**Parallel Working Tree Policy:** Read-only via Git (`origin/feature/parallel-research-integration`); parallel agent's working directory was NOT modified.

---

## 1. SHM Snapshot Consistency Race (`P1-14`) — Verified Resolved

We audited `docs/parallel-workstream/INTEGRATION_HANDOFF.md §5` (`P1-14`), which was reported against our earlier v0.9.0 SHM v1 prototype (shared header metadata + `<3` frame sequence slack).

**Disposition: RESOLVED in v0.9.0 SHM v2 + Hardened in v0.9.x**

1. **Per-Slot Metadata & Seqlock (`crates/aetherdroid-core/src/shm_fb.rs` + `aether-runtime/scripts/apply-aether-patches.py`):**
   - Quad-buffered 4-slot ring (`AETHER_SHM_NUM_SLOTS = 4`) where each slot owns a dedicated 64-byte `ShmSlotHeader` storing `slot_seq` (odd/even seqlock), `readers` (`ReaderPin` RAII atomic refcount), `width`, `height`, `stride`, `format`, `timestamp_us`, `generation`, and `pub_global_seq`.
   - Writer selects only a non-active slot with `readers == 0`, transitions `slot_seq` to odd (`Release`), issues a `SeqCst` fence, re-verifies `readers == 0`, copies pixels + per-slot metadata + `pub_global_seq`, transitions `slot_seq` to even (`Release`), and publishes `active_slot` + `global_seq`.
   - Reader pins `slot.readers += 1` (`AcqRel`) **before** reading `slot_seq`, rejects odd `slot_seq`, strictly enforces monotonic sequence progression (`gseq <= last_global_seq` wait guard + rejecting `ack_seq == 0 || ack_seq <= last_global_seq` before returning `Frame`, closing the `active_slot`-before-`global_seq` interleaving window P1-08), copies pixels while pinned, issues an `Acquire` fence, re-verifies `s1 == s2 && (s2 & 1) == 0`, and acknowledges `slot.pub_global_seq` whenever `pub_global_seq > 0` (retaining a guarded fallback to `gseq` only when `pub_global_seq == 0` while still strictly rejecting zero/duplicate/regressive sequences).
   - Fail-closed owner-only SDDL DACL (`D:P(A;;GA;;;OW)`), mandatory exclusive frame-ready event creation, 128-bit CSPRNG launch nonce, and `AetherShmReader::open_for_pid` producer PID binding.
2. **Deterministic Regression Tests (`crates/aetherdroid-core/src/shm_fb.rs`):**
   - `strict_monotonicity_under_active_slot_before_global_seq_interleaving` — deterministically pauses publication between storing `active_slot` and storing `global_seq` (and also injects a regressive `pub_global_seq`), proving the reader never emits a duplicate or regressive `Frame`.
   - `p1_14_high_contention_resolution_flip_and_final_frame_consistency` — synchronized via `std::sync::Barrier` + deterministic `Condvar` final-frame acknowledgement (zero scheduler-dependent fixed sleeps), running a burst writer flipping across 4 resolutions and alternating RGBA/BGRA formats over 400 frames against **3 concurrent readers**, asserting 0 torn pixels, 0 dimension/timestamp mismatches, strictly monotonic `pub_global_seq`, and 100% final-frame `#400` observation.

---

## 2. Selective Integration Contract & Requirements for Parallel Workstream Components

Do **not** blind-merge all 9 commits on `feature/parallel-research-integration`. Selective integration onto `main` / `v0.9.x` should proceed in four staged slices:

| Slice | Parallel Crate / Component | Integration Readiness | Primary Runtime Contract Requirements |
|---|---|---|---|
| **Slice 1** | `aetherdroid-contracts` + `aetherdroid-catalog` (`aetherdroid-abi-audit`) | **Ready for immediate wiring** | Implement `DisplayProvider` over `AetherShmReader::open_for_pid` (using `pid` from `GET /api/v1/instances/{id}/display-transport`), `InputProvider` over `EmulatorGrpcClient` (with QMP/console fallback), and `RuntimeBackend` over `RunningAetherInstance`. Wire `aetherdroid-abi-audit` pre-install checks to route `armeabi-v7a`-only APKs cleanly to Android 11–13 SDK Compatibility rather than failing silently on AetherOS 16. |
| **Slice 2** | `aetherdroid-gaming` (10-kind keymapper, XInput poller, visual macros, sync broadcaster) | **Ready after `InputProvider` adapter** | Bind `SyncInputBroadcaster` & macro `let_go()` cleanup directly to `aetherdroid-backend`'s persistent gRPC multi-touch channel (`sendTouch` pointer IDs `10..=25` non-colliding with direct pointer `0..=9`). |
| **Slice 3** | `aetherdroid-remote-proto` + `prototypes/aether-home-next` | **Ready for staged validation** | Wire `aetherdroid-remote-proto`'s AIMD/IDR & Opus jitter controllers into `aetherdroid-daemon/src/stream.rs` and `aetherlink-android`; evaluate `aether-home-next` APK replacement for `aether-os` prebuilt staging after checking Android 16 `preprocessed: true` signing rules. |
| **Slice 4** | `aetherdroid-agent` + `sdk/python` + `aetherdroid-redroid` | **Opt-in / Gated** | Keep `aetherdroid-agent` disabled by default (`enabled: false`), require explicit owner confirmation for `approved_apk_root` and copy validated APKs to an immutable daemon-owned temp file before invoking `adb install` (eliminating local directory-swap TOCTOU). Keep `aetherdroid-redroid` Linux/Docker-only (`blocked` on local Windows WSL2 without `CONFIG_ANDROID_BINDERFS`). |

---

## 3. Shared v0.9.x Workstream Coordination Notes

- **Multi-Version High-Density AFK (Android 11/12 vs. AetherOS 16 Lite):** Primary workstream is testing `-lowram` (`main-common.c:1319`) + active `virtio_balloon` on `AetherOS 16` to bypass the API 34+ `2,560 MB` RAM floor, while maintaining `aetherdroid-catalog`'s Android 11/12/13 multilib manifests for legacy ARM32 and ultra-low-RAM AFK profiles.
- **Physical Device Ownership:** Primary workstream owns live `SM-S908E` (Galaxy S22 Ultra) AetherLink H.264/input validation during v0.9.x; parallel workstream should continue avoiding concurrent ADB mutations on `R5CT43RHBYV`.


---

## Update: Review of Agent 2 Draft PRs (`aetherdroid#1` & `aetherlink-android#1`)

Reviewed read-only on 2026-12-28 UTC:
- **`legendary-cookie/aetherdroid#1`** (`feat/v090-parallel-integration` @ `0a78809`, 14 commits, 57 files, +16,562 / -1,045)
- **`legendary-cookie/aetherlink-android#1`** (`feat/v090-parallel-integration` @ `1535e0f`, 1 commit, 4 files)

### Compatibility Audit Against `feat/v09x-engine-maturity`
1. **Zero Conflict on Core Engine Files:** Agent 2's PR does **not** touch `crates/aetherdroid-core/src/shm_fb.rs`, `crates/aetherdroid-backend/src/aether_runtime.rs`, or `crates/aetherdroid-daemon/src/stream.rs`. Our v0.9.x SHM P1-14 regression test, source-built Linux 6.12.38 kernel, `-lowram`, opt-in Quickboot fingerprint/sentinel, `-GuestAngle` RX 9070 XT fix, Vulkan implicit-layer shielding, and direct SHM v2 -> `h264_amf` pipeline are 100% orthogonal.
2. **Localized Merge Seams:**
   - `crates/aetherdroid-daemon/src/main.rs` (our `quickboot_enabled` config field + `stream_android_h264_from_shm` Priority 0 branch vs Agent 2's `integrated_api.rs` & `runtime_adapter.rs` routes).
   - `crates/aetherdroid-core/src/lib.rs` (our `quickboot_enabled` field on `InstanceConfig`).
   - `crates/aetherdroid-backend/src/lib.rs` (1-line `system.img` `is_file()` verification fix — compatible and beneficial).
3. **Security & Advisory Bonus:** Agent 2 disabled the unused Linux-only `accesskit` default feature on `eframe 0.31`, clearing all 6 transitive `quick-xml`/`zbus`/`zvariant` OSV advisories (`osv-scanner` 0 findings).
4. **Selective Integration Policy:** Per project directives, we do **not** blindly merge `feat/v090-parallel-integration` into `main` mid-workstream; once our v0.9.x engine maturity deliverables pass full verification and Codex audit, we will coordinate selective integration on an isolated integration branch preserving both agents' improvements and all runtime/security invariants.
