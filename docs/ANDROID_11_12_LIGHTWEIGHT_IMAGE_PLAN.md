# Android 11 & Android 12L Lightweight Image Development Plan (Coordinated with Agent 1)

> **Honest Status & Licensing Boundary:** As of `release/v0.9.2-rc`, **only AetherOS 16 (API 36)** is an independently source-built, AVB-enforcing guest image booting on `aether-runtime`. Android 11 (API 30) and Android 12L (API 32) remain **planned / unbuilt compatibility targets** in `aetherdroid-catalog` (`SourceBuildRequired` / `ManualSdkDownload`) and MUST NOT be advertised as supported runtimes until clean-checkout builds, GPLv2 §3 kernel provenance bundles, and `SafeSoftwareQa` + controlled hardware boot gates pass.

---

## 1. Coordination Contract with Agent 1 (`aether-os` / `aether-os-manifest` / `aether-runtime`)

This plan extends Agent 1's existing `legendary-cookie/aether-os` product layout (`products/aether_x86_64.mk`), `legendary-cookie/aether-os-manifest` repo structure, and `KERNEL_PROVENANCE_V09X.md` closed-set provenance pipeline **without creating a competing AetherOS fork or runtime**:

1. **Single Runtime Binary:** Both Android 11 and Android 12L images MUST target Agent 1's existing `aether-runtime` (`qemu-system-x86_64` / WHPX / `gfxstream` / SHM v2 / `AetherLabCoordinator` safety policy). Any legacy kernel or pipe quirks are expressed declaratively in `aetherdroid-catalog` capability manifests rather than a second emulator binary.
2. **Closed-Set Kernel Provenance (GPLv2 §3):** Every locally compiled `kernel-ranchu` and `.ko` module MUST use the same pinned-SHA, symlink-hardened build/repack verification rules established in `aether-os/scripts/build-aether-kernel.sh` and `repack-aetheros-kernel-images.sh` (`KERNEL_SHA256SUMS.txt` + `KERNEL_PROVENANCE.json`, exact module inventory, zero wildcard `.ko` copies). No binary redistribution before corresponding-source publication.
3. **Host Resource & Stability Gate:** AOSP builds (~250 GB SSD, 32 GB RAM, 3–4h) MUST be scheduled via `aether-lab` / Agent 1 coordination **only when the workstation is idle (zero active user gaming, zero concurrent Agent 1/Agent 4 builds, `driver_health_hold.active == false`)**, and initial boot bring-up MUST default to **`SafeSoftwareQa`** (`swiftshader_indirect` + `-GuestAngle` + `VK_LOADER_LAYERS_DISABLE=~implicit~`) until validated.
4. **No Proprietary Native Bridges:** Neither image may bundle proprietary `libhoudini` or `libndk_translation` extracted from commercial emulators or Google Play system images.

---

## 2. Target Profiles & Pinned Upstream Baselines

| Dimension | Target 1: **AetherOS 12L Lightweight** (Priority 1 — Best Balance) | Target 2: **AetherOS 11 Legacy ARM32 / AFK** (Priority 2 — Legacy 32-bit) | Reference: **AetherOS 16** (Current Flagship) |
| :--- | :--- | :--- | :--- |
| **Proposed Catalog ID** | `aetheros-12l-tablet` *(proposed Phase 1; existing catalog has `sdk-12l-play-tablet` Google SDK entry)* | `aetheros-11-legacy-afk` *(proposed Phase 1; existing catalog has `sdk-11-play-legacy-arm32` Google SDK entry)* | `aetheros-16-gaming` *(live in catalog)* |
| **Android Version / API** | Android 12L (Sv2) / **API 32** | Android 11 (R) / **API 30** | Android 16 (Baklava) / **API 36** |
| **Pinned AOSP Tag** | `android-12.1.0_r27` (Apache 2.0 / GPLv2) | `android-11.0.0_r48` (Apache 2.0 / GPLv2) | `android-16.0.0_*` (Agent 1 `aether-os-manifest`) |
| **Guest Kernel Branch** | `common-android12-5.10` GKI (`5.10-s`) + `goldfish_pipe` WHPX doorbell backport | `common-android11-5.4` GKI (`5.4-r`) + `goldfish_pipe` v1 | `6.12.38-android16-aetheros` (`Kemu-kernel` `3f901503`) |
| **Guest Userspace ABI** | `x86_64` + `x86` (`zygote64_32`) | `x86_64` + `x86` (`zygote64_32`) | `x86_64` (64-bit-first) |
| **ARM64 Translation** | Upstream AOSP **Berberis** (`libberberis_arm64.so`, Apache 2.0, backported or built via Agent 1's Digitalis/Berberis track) | Optional Berberis (limited on API 30; x86/x86_64 first) | `libberberis_arm64.so` (live verified) |
| **ARM32 (`armeabi-v7a`)** | Open-source **Berberis ARM32** evaluation (`frameworks/libs/native_bridge_support` + Berberis `riscv64`/ARM32 status audit) — **NO proprietary libhoudini** | Same clean-room boundary; users needing proprietary ARM32 translation remain routed to explicit `ManualSdkDownload` Google SDK API 30 (`x86` + official Google translation) | Not supported natively (64-bit-only) |
| **Graphics HAL** | VirtIO-GPU (`virtgpu` + `gfxstream` GLES 3.1 / Vulkan 1.1) + `swiftshader_indirect` software QA path | Goldfish GLES 3.0 / `gfxstream` GLES 3.0 + `swiftshader_indirect` software QA path | VirtIO-GPU + `gfxstream` GLES 3.2 / Vulkan 1.3 |
| **Audio HAL** | `virtio_snd` / Goldfish audio (`audio.r_submix` + WASAPI process loopback on host) | Goldfish audio (`tinyalsa` -> host WASAPI process loopback) | `virtio_snd` + WASAPI process loopback (`DEF-LINK-001`) |
| **Target RAM Footprint** | **1536–2048 MB** (AFK Eco: 1536 MB; Gaming: 3072 MB) | **1024–1536 MB** (AFK Eco: 1024 MB; Legacy: 2048 MB) | 3072–4096 MB |
| **Target Disk Footprint** | `<= 2.2 GB` compressed base (`system.img` + `vendor.img` EROFS/ext4 read-only shared base + per-instance QCOW2 userdata overlay) | `<= 1.6 GB` compressed base (shared read-only base + QCOW2 userdata overlay) | ~3.4 GB base |
| **Security Posture** | Upstream security patches **EOL** (March 2025) — **MUST display prominent `eol_security_warning` badge in Image Manager** | Upstream security patches **EOL** (February 2024) — **MUST display prominent `eol_security_warning` badge in Image Manager** | Active upstream security support |

---

## 3. Why Android 12L First, Then Android 11?

1. **Higher Runtime Alignment (`aether-runtime`):** Android 12L (`5.10` GKI) already uses `virtio_gpu`, `virtio_balloon`, `virtio_snd`, and `gfxstream` — minimizing divergence from Agent 1's `aether-runtime` flags and SHM v2 display transport compared to Android 11's older `5.4` Goldfish-heavy stack.
2. **Tablet & Multi-Instance UX:** Android 12L natively supports desktop-style tablet windowing, letterbox overrides (`wm set-letterbox-style`), and `zygote64_32` (`x86_64` + `x86`), with a **target** idle RAM reduction of ~35–45% vs. Android 16 for multi-instance AFK farms (to be measured in Phase 2).
3. **Android 11 Targeted Role:** Android 11 (`API 30`) specifically serves legacy pre-Scoped-Storage / `minSdk < 23` / `armeabi-v7a` games and ultra-low-RAM (`1024–1536 MB`) AFK workloads where 12L's stricter foreground-service and pending-intent restrictions break older APKs.

---

## 4. Product Overlay Stripping Plan (Lightweight Footprint)

Inside `aether-os/products/aether_12l_light_x86_64.mk` and `aether-os/products/aether_11_light_x86_64.mk` (to be submitted as PRs to `legendary-cookie/aether-os` after Agent 1 sign-off):

- **Strip unnecessary phone/telecom/demo packages** (same clean-room principle as `aether_x86_64.mk`): omit `Dialer`, `Messaging`, `Telecom`, `CarrierDefaultApp`, `CellBroadcastReceiver`, `EmergencyInfo`, `QuickSearchBox`, `LiveWallpapersPicker`, `PrintSpooler`, `BluetoothMidiService`, and `SimAppDialog`.
- **Keep essential runtime & gaming services:** `SurfaceFlinger`, `InputFlinger`, `AudioFlinger`, `WebView`, `DocumentsUI`, `Settings`, `PackageInstaller`, `AetherHome` (with stock `Launcher3` fallback preserved), and `virtio_balloon` free-page reporting for AFK RAM trimming.
- **Shared Read-Only Base + QCOW2 Overlay:** System/vendor partitions stay immutable in `<data_dir>/images/<manifest_id>/` (verified by SHA-256 on import/update via `aetherdroid-catalog` and refcount-protected against deletion while referenced); each instance only writes to its own copy-on-write `userdata-qemu.img.qcow2`.
- **No Fake GMS Claims:** Both manifests set `google_services: GoogleServicesMode::None` and `distribution_class: ImageDistributionClass::SourceBuildRequired` until real builds exist, ensuring the UI never implies Google Play availability when GMS is absent.

---

## 5. Phased Execution & Verification Gates (Coordinated with Agent 1 & Agent 4)

| Phase | Owner | Deliverable | Exit Gate |
| :--- | :--- | :--- | :--- |
| **Phase 0 (Complete)** | Agent 2 | Existing Google SDK compatibility manifests (`sdk-11-play-legacy-arm32`, `sdk-12l-play-tablet`) in `aetherdroid-catalog`, `abi-audit` CLI/API, SHA-256 offline import + refcount-safe removal, honest availability labels | Verified by Rust unit tests + zero-VM daemon smoke test |
| **Phase 1 (Next, needs Agent 1 sign-off)** | Agent 1 + Agent 2 | Register proposed `aetheros-12l-tablet` / `aetheros-11-legacy-afk` (`SourceBuildRequired`) manifests in `aetherdroid-catalog`, add `aether_12l_light_x86_64.mk` + `manifest-12l.xml` + `5.10` kernel config/provenance script in `aether-os` / `aether-os-manifest` | Clean `lunch aether_12l_light-userdebug` dry-run & kernel provenance manifest review |
| **Phase 2 (Scheduled idle build window)** | Agent 1 + Agent 2 | Single-host WSL/Linux clean-checkout build of `aetheros-12l-tablet` (`KERNEL_SHA256SUMS.txt` + `KERNEL_PROVENANCE.json` + AVB `vbmeta`) | `SafeSoftwareQa` boot to `sys.boot_completed=1`, `getenforce=Enforcing`, idle RSS `<= 1.8 GB`, `aether-agent` + `AetherLink` H.264/audio smoke pass |
| **Phase 3 (Legacy track)** | Agent 1 + Agent 2 | `aether_11_light_x86_64.mk` + `5.4` kernel provenance + runtime flag compatibility check (`-feature -VulkanSnapshots` where needed) | `SafeSoftwareQa` boot + ABI audit verification on open-source `armeabi-v7a` / `x86` / `x86_64` test APKs |
| **Phase 4 (Release Gate)** | Agent 4 | Independent QA verification + GPLv2 §3 corresponding-source archive audit | Agent 4 PASS before changing catalog status from `SourceBuildRequired` to `DownloadableAetherOs` |

---

## 6. Explicit Non-Goals & Guardrails

- **Do NOT** start a 250 GB AOSP sync/build while `RobloxPlayerBeta.exe` is running, while `driver_health_hold.active == true`, or while Agent 1 is running builds on the shared Ryzen 7 9700X workstation.
- **Do NOT** copy GPLv3 BlissOS/Android-x86 desktop scripts into Apache-2.0 Rust crates; keep any GPLv2 kernel patches strictly isolated inside `aether-os` kernel repos with corresponding-source manifests.
- **Do NOT** flip `aetheros-12l-tablet` or `aetheros-11-legacy-afk` to "Supported / Ready" in `aetherdroid-catalog` until Phase 4 passes.
