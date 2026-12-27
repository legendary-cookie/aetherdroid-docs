# RUST_POLICY.md — Rust-First Engineering & Language Inventory

## Policy
Rust (Edition 2021, MSVC + `/guard:cf`) is the primary language for AetherDroid and AetherLink.

## Language Inventory & Justifications
| Subsystem | Language | Technical Justification |
|---|---|---|
| Core types, WHPX VMM, Storage/CoW/AES-256-GCM, Governor, Security, Input, Automation, Backends, AetherLink Host, Daemon, CLI, Renderer (`crates/*`) | **Rust** | Memory safety without GC frame-time pauses, direct Win32/WHPX FFI, small single-binary footprint, compile-time concurrency safety. |
| Desktop Management UI (`ui/dist/index.html`) | **HTML / CSS / JS (ES)** | Zero-dependency lightweight UI served directly by `aetherdroidd` (12 KB), closing to 0 MB RAM during AFK/headless operation. |
| AetherLink Android Companion (`aetherlink-android/`) | **Kotlin + Jetpack Compose** | Official native Android UI toolkit for responsive mobile touch/streaming UX; communicates with Rust host over REST/JSON. |
| Android Guest Runtime (`runtime/android-sdk/`) | **AOSP (C/C++/Java)** | Standard upstream Android 14 OS & `gfxstream` engine; never rewritten unnecessarily. |
| Test/Benchmark/Packaging Scripts (`tests/`, `benchmarks/`, `packaging/`) | **PowerShell** | Native Windows host automation with zero extra runtime dependencies. |
