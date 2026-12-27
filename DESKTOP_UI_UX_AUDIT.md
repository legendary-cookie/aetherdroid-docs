# DESKTOP_UI_UX_AUDIT.md — Native Tauri 2 + React + TypeScript Desktop Application

## 1. Architecture & Ergonomics
- **Shell:** Native **Tauri 2** Windows executable (`desktop/src-tauri/target/release/aetherdroid-desktop.exe`) with custom generated 256×256 PNG/ICO app identity (`desktop/src-tauri/icons/`).
- **Frontend:** **React 19 + TypeScript + Vite 6 + Lucide Icons** (`dist/assets/index-*.js` = **80.61 kB gzipped**, built in `1.35 s`, zero TypeScript errors).
- **Zero-Friction First Run:** Tauri IPC command `get_daemon_connection()` automatically starts `aetherdroidd.exe` on `127.0.0.1:47290` if not running and reads `api.token` transparently — users never open a browser or copy/paste bearer tokens.
- **Daemon Independence:** Closing the desktop window leaves `aetherdroidd` and all AFK/multi-instance Android VMs running headlessly at 0 UI RAM overhead.

## 2. Design System & Accessibility
- **Visual Language:** High-density virtualization & gaming workstation aesthetic (zero generic AI gradients, zero glassmorphism clutter, crisp 1px borders, tabular numeric telemetry).
- **Themes & Density:** Dark (default), Light, customizable `--accent` color picker, and 3 layout densities (`Comfortable`, `Compact`, `Advanced`).
- **Keyboard Navigation:** `Ctrl+K` quick screen jump search, semantic `<header>`, `<nav>`, `<main>`, `<footer>`, and high-contrast `:focus-visible` outlines.
- **Complete 28-Screen Coverage:** Welcome, Dashboard, Instance Manager, New Instance Wizard, Instance Detail, Multi-Instance & Sync Manager, Game Library, Launch Config, Keymapping, Macro Editor, Automation, Performance Monitor (with live AMD AMF vs NVIDIA NVENC bars), CPU/RAM Governor, GPU & Render, Android Images, APK Manager, Storage, Snapshots, AetherLink Manager, Live SurfaceFlinger Viewer, Network, Device Profiles, Plugins, Advanced Settings, Diagnostics, Audit Logs, Security, and Updates.
