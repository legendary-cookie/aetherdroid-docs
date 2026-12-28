# Guest Kernel (`kernel-ranchu` `6.12.38`) Clean-Checkout Reproduction Verification

**Date:** 2026-12-28  
**Bundle:** `https://github.com/legendary-cookie/aether-os/releases/tag/kernel-v6.12.38-aetheros-r1`

## Verification Results
1. **Bundle Integrity (`sha256sum -c CORRESPONDING_SOURCE_SHA256SUMS.txt`):** **11/11 PASS**.
2. **Pinned Git Verification:**
   - `Kemu-kernel`: `3f901503b7d4751d87915b5566e84ff1bb6b167c` (clean)
   - `Kemu-kernel_common-modules_virtual-device`: `739a8e562144e8d44d4c4ca1b7ff9cb25fd6bcee` (clean)
3. **Compilation (`build-aether-kernel.sh`, 9m26s):**
   - `arch/x86/boot/bzImage` built cleanly.
   - Out-of-tree modules (`goldfish_address_space.ko`, `goldfish_pipe.ko`, `goldfish_sync.ko`, `v4l2loopback.ko`, `vkms.ko`) built cleanly.
4. **Module Inventory Check:**
   - Exact diff against `local-6.12.38-module-inventory.txt` flagged **1 extra staged module**: `+gki_modules/usbip-vudc.ko`.
   - **Actionable Finding:** Update `local-6.12.38-module-inventory.txt` (or exclude `usbip-vudc.ko` in `build-aether-kernel.sh`) before lifting the public kernel binary redistribution hold.
