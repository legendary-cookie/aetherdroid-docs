# DESIGN_SYSTEM.md — AetherDroid Product Design System

## 1. Design Direction & Principles
Researched against BlueStacks 5, MuMuPlayer 12, LDPlayer 9, NoxPlayer, GameLoop, OSLink, MuMuPlayer Mobile, and modern virtualization consoles (Proxmox, Hyper-V Manager, Linear, VS Code).
- **Information Density over Decorative Fluff:** Zero ad banners, zero glassmorphism blur layers, zero oversized marketing hero cards.
- **Fast Keyboard-Accessible Workflows:** Global jump/filter bar, clear `:focus-visible` rings, semantic landmarks (`banner`, `navigation`, `main`).
- **Tabular Numeric Telemetry:** All RAM, CPU, FPS, and boot-latency counters use `font-variant-numeric: tabular-nums`.
- **Two Themes + Custom Accent + Density Toggle:** Dark (default), Light, user-selected `--accent`, and Compact vs Standard row density.

## 2. Design Tokens (`ui/dist/index.html`)
| Token | Dark Value | Light Value | Usage |
|---|---|---|---|
| `--bg` | `#0c1017` | `#f1f4f9` | Application canvas |
| `--surface` | `#131922` | `#ffffff` | Panels, header, sidebar |
| `--surface-2` | `#1a2230` | `#f6f8fb` | Inputs, code/log blocks, hover |
| `--border` | `#273244` | `#d2dbe7` | 1px crisp structural dividers |
| `--text` / `--muted` | `#e6ecf5` / `#8a99b0` | `#0f172a` / `#475569` | High-contrast AA/AAA text |
| `--accent` | `#38bdf8` (customizable) | `#38bdf8` | Active nav, primary CTAs, focus |
| `--ok` / `--warn` / `--err` | `#22c55e` / `#f59e0b` / `#ef4444` | same | Live VM & health indicators |
| `--radius` | `6px` | `6px` | Restrained desktop corner radius |

## 3. Complete 22-Screen Coverage
All 22 required screens are implemented in `ui/dist/index.html` across 5 navigation groups:
- **Core:** 1. Onboarding, 2. Main Dashboard, 3. Instance Manager, 4. Individual Controls, 5. Live Emulator Viewer (click-to-tap), 6. Multi-Instance Grid.
- **Gaming & Apps:** 7. Game Library, 8. APK Installation Manager, 9. Keymapping Editor, 10. Macro & Automation Editor.
- **Performance & Storage:** 11. Performance Monitor, 12. Resource Governor, 13. Android Image Manager, 14. Storage & Snapshot Manager.
- **AetherLink Remote:** 15. Remote Device Management, 16. Remote Streaming Interface.
- **System:** 17. Plugin Manager, 18. Network Configuration, 19. Advanced Settings, 20. Security & Permissions, 21. Diagnostics & Logs, 22. Update Manager.
