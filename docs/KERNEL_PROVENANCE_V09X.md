# AetherDroid v0.9.x — Independent Guest Kernel Provenance & Build Verification

## 1. Summary

In v0.9.0, `AetherOS 16` still relied on a prebuilt `kernel-ranchu` binary (`6.12.38-android16-5-maybe-dirty`). In **v0.9.x**, we locally compiled the `x86_64` Android 16 guest kernel (`bzImage` -> `kernel-ranchu`) and **all 140 in-tree + out-of-tree kernel modules (`.ko`)** from pinned source trees, verified local SHA-256 checksums and ABI `vermagic` consistency, repacked them into AVB-signed `AetherOS 16` partition images, and booted live under Enforcing SELinux.

> **Honest GPLv2 §3 Redistribution Scope:** Local artifact identity and live boot are verified below, the local reference module inventory is recorded in `aether-os/provenance/local-6.12.38-module-inventory.txt` (`96` GKI + `44` Goldfish = `140` unique `.ko`), and the hardened clean-checkout build/repack scripts are committed in `legendary-cookie/aether-os`. However, **public binary redistribution of `kernel-ranchu` and `.ko` modules remains BLOCKED** until a fresh clean-checkout end-to-end build reproduces the release artifacts and a complete GPLv2 §3 corresponding-source distribution bundle is published alongside any distributed binaries.

## 2. Pinned Upstream Sources & License

| Repository | Full Pinned Commit SHA | License | Role |
| :--- | :--- | :--- | :--- |
| `https://github.com/kuloPo/Kemu-kernel` | `3f901503b7d4751d87915b5566e84ff1bb6b167c` | **GPL-2.0-only** (Linux kernel) | Android 16 Common Kernel `6.12.38` (`vmlinux` / `bzImage` + 96 GKI `.ko` modules + 39 in-tree virtual-device modules) |
| `https://github.com/kuloPo/Kemu-kernel_common-modules_virtual-device` | `739a8e562144e8d44d4c4ca1b7ff9cb25fd6bcee` | **GPL-2.0-only** | 5 out-of-tree virtual-device `.ko` modules (`goldfish_pipe.ko` with WHPX shared RX/TX doorbells, `goldfish_address_space.ko`, `goldfish_sync.ko`, `v4l2loopback.ko`, `vkms.ko`) |

## 3. Exact Build Toolchain & Configuration

- **Host Environment:** WSL Debian 13 (Trixie, `x86_64`)
- **Compiler & Linker:** `LLVM=1` (`clang 19.1.7`, `lld`, `llvm-ar`, `llvm-strip`)
- **Key Kernel Configuration (`aetheros-6.12.38.config`, SHA-256 `1526fe31600fa2177dbb22dfd94bcd8513ec92a8b1b64099078abcb804365a42`):**
  - `CONFIG_LOCALVERSION="-android16-aetheros"`
  - `CONFIG_CFI_CLANG=y` (Control-Flow Integrity preserved)
  - `CONFIG_VIRTIO_BALLOON=m` (enabled for AFK free-page memory reclamation)
  - `CONFIG_ANDROID_BINDER_IPC=y` (built into `vmlinux`; optional experimental `rust_binder.ko` omitted)
- **Hardened Build & Repack Scripts (committed in `legendary-cookie/aether-os`):**
  - `scripts/build-aether-kernel.sh` — rejects symlinked `KERNEL_OUT` and `STAGE_DIR` paths prior to `realpath -m` dereferencing, canonicalizes `KERNEL_SRC`, `KERNEL_OUT`, and `STAGE_DIR` before any `cd`, validates both `KERNEL_OUT` and `STAGE_DIR` against unsafe/overlapping/non-directory/nested-Git/unmarked-non-empty directories before destructive cleanup, enforces exact 40-char commit checkout (`3f901503b7d4751d87915b5566e84ff1bb6b167c` / `739a8e562144e8d44d4c4ca1b7ff9cb25fd6bcee`), rejects dirty trees, defaults to pinned in-tree `gki_defconfig` (requiring explicit `AETHER_BASE_CONFIG_SHA256` if `AETHER_BASE_CONFIG` is supplied), compiles `bzImage` + all in-tree GKI `.ko` + all out-of-tree virtual-device `.ko`, stages both `gki_modules/` and `goldfish_modules/`, and writes `KERNEL_SHA256SUMS.txt` + `KERNEL_PROVENANCE.json` directly from the controlled build output.
  - `scripts/repack-aetheros-kernel-images.sh` — verifies `(cd "$KSRC" && sha256sum -c --quiet KERNEL_SHA256SUMS.txt)` AND enforces **exact closed-set manifest membership** with immutable `readonly` counts (`96` GKI + `44` Goldfish = `140` unique `.ko`; `8` `vendor_ramdisk` + `96` `system_dlkm` + `42` `vendor` = `146` placements, zero wildcard `.ko` copies), cleans module staging trees recursively before copying, reconciles `system_dlkm` and `vendor` AOSP filter lists strictly against manifest-derived module basenames, recursively verifies staged trees prior to packing, and directly inspects packed `vendor_ramdisk.cpio.lz4` (`lz4 -dc | cpio -t`), `system_dlkm.img` (`fsck.erofs --extract`), and `vendor.img` (`debugfs`) for exact `.ko` set equality. *(Note: these hardened build/repack checks govern future clean-checkout rebuilds and were not retroactively executed on the earlier local artifacts tabulated below.)*

## 4. Staged Local Artifact Identity Verification (SHA-256)

| Partition / Artifact | Staged Module Count | Mismatched ABI `vermagic` | Verified Local SHA-256 |
| :--- | ---: | ---: | :--- |
| `kernel-ranchu` (`19,469,312` bytes) | — | **0** | `e702bf55c5ce3debb60e5430d5d52ac8c61fe497ebc4147a3212ffe8d96a8822` |
| `ramdisk.img` (`vendor_ramdisk/lib/modules`) | **8 `.ko`** | **0** | `7803ef94ff63dd1569d2f6d15947dfc9ad338eb3c2cd2f0e622f833789dacd10` |
| `system_dlkm` (inside `system.img`) | **96 `.ko`** (incl. `virtio_balloon.ko`) | **0** | `a67ee31e31fdbeff29de7be32e645b716caa28244ef32ad29f777e10d3f090a4` (`system.img`) |
| `vendor` (inside `system.img`) | **42 `.ko`** (incl. `goldfish_pipe.ko`, `goldfish_sync.ko`, `goldfish_address_space.ko`) | **0** | *(combined in `super.img` / `system.img`)* |
| `VerifiedBootParams.textproto` | — | — | `c47e46a6c4c69546f770f9cddb2889df1902f6f22e7bad152d5c4398dc230b7c` (`vbmeta.digest=13b7b4a8da90ca8232eed98acc44b50c07138d51ad51573e64f97631c54c25af`) |

## 5. Live Guest Boot Proof

Booted cleanly on AMD Ryzen 7 9700X / WHPX in **16.8 s** with AVB `veritymode=enforcing`:

```text
uname -a: Linux kemu 6.12.38-android16-aetheros+ #1 SMP PREEMPT Mon Dec 28 12:51:59 +08 2026 x86_64 Toybox
ro.berberis.flags: []
ro.dalvik.vm.native.bridge: libberberis_arm64.so
getenforce: Enforcing
lsmod (selected):
  virtio_balloon         28672  0
  goldfish_pipe          32768  44
  goldfish_address_space 24576  22
  goldfish_sync          20480  5
  virtio_gpu             98304  0
  virtio_net            102400  0
  virtio_snd             53248  0
```
