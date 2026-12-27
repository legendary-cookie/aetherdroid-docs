# TEST_REPORT.md — AetherDroid v0.4.0 Verification Report

| Gate | Command / Script | Exit Code | Verified Evidence |
|---|---|---:|---|
| **Formatter & Clippy** | `cargo fmt --all && cargo clippy --workspace --all-targets -- -D warnings` | `0` | 0 warnings across 12 Rust crates |
| **Unit + Hardware WHPX + AetherLink Tests** | `cargo test --workspace` | `0` | **21 / 21 passed** |
| **Full Desktop Mode Security Gate** | `tests/v040_full_validation.ps1` | `0` | `403 Forbidden` by default; `200 OK` only after explicit owner opt-in |
| **1 → 2 → 3 Simultaneous Android 14 Scaling** | `tests/v040_full_validation.ps1` | `0` | 3 live VMs booted (`38.5s / 36.1s / 35.4s`), Daemon RSS `24.73 MB`, Guest `/proc/meminfo` & Commit Charge measured |
| **Multi-Instance Sync** | `POST /api/v1/instances/sync/touch` & `/sync/key` | `0` | `touch synced=3/3`, `key synced=3/3` |
| **Physical Vulkan 1.3.0 Proof** | `GET /api/v1/instances/{id}/vulkan` (`cmd gpu vkjson`) | `0` | `vulkan_verified=true`, `AMD Radeon RX 9070 XT`, Vulkan 1.3.0 (`4206592`) |
| **AetherLink Android APK** | `gradle assembleDebug` + `apksigner` + live launch | `0` | `8.34 MB` APK, `sig=True`, `p50=17–27ms`, 0 crashes |
| **Secret Scan** | `gitleaks git . --redact --no-banner` | `0` | 0 leaks across Git history |
| **Distribution & Installer** | `packaging/build_package.ps1 -Version 0.4.0` | `0` | Portable `.zip` + `.sha256` + `install_aetherdroid.ps1` + `bootstrap_runtime.ps1` + `AetherLink-0.4.0.apk` |
