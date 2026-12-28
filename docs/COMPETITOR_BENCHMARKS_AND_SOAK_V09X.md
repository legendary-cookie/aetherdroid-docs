# AetherDroid v0.9.x — Competitive Benchmarks & Continuous Stability Soak

## 1. Fair Head-to-Head Benchmarks vs MuMuPlayer & LDPlayer 14

All measurements were collected on the same primary workstation (**AMD Ryzen 7 9700X 8C/16T**, **AMD Radeon RX 9070 XT 16 GB**, **32 GB DDR5**, **Windows 11**) using `scripts/run_v09x_competitor_bench.ps1`. Raw JSON evidence is stored in `benchmarks/v09x_competitor_bench.json` and `benchmarks/v09x_afk_scaling.json`.

| Metric | **AetherDroid v0.9.x** (3 GB Gaming) | **AetherDroid v0.9.x** (1 GB AFK `-lowram`) | **MuMuPlayer** (Booted Android 15) | **LDPlayer 14** *(Host-Process Sample Only; `booted: false`)* |
| :--- | ---: | ---: | ---: | ---: |
| **Complete Installed Disk Footprint** *(binaries + runtime + Android OS image)* | **`2,783.1 MB`** (`19.5`\* + `357.5` + `2,406.1` MB) | **`2,783.1 MB`** | `7,189.1 MB` (**2.58× larger**) | `5,034.7 MB` (**1.81× larger**) |
| **Android Version & Guest Kernel** | **Android 16** (source-built Linux `6.12.38-android16-aetheros+`) | **Android 16** (`6.12.38-android16-aetheros+`, `virtio_balloon` active) | Android 15 (proprietary) | `unknown` *(guest boot unconfirmed in JSON: `booted: false`)* |
| **Cold Boot Time (`sys.boot_completed=1`)** | **`16.37 s`** avg (`17.25 s`, `15.48 s`) | `27.2 s` (2× parallel) | `87.5 s` (1st launch via `MuMuManager`) | `null` *(guest boot unconfirmed in JSON: `booted: false`; cause not persisted in JSON)* |
| **Active Host Process Count** | **`2`** (`aether-vm-x86_64`, `aetherdroidd`) | **`2`** (1 VM + 1 shared daemon) | `6` (`MuMuNxDevice`, `MuMuNxMain`, `MuMuNxSVC`, + 3 `MuMuPlayerRemote*` background daemons) | `3` (`dnplayer`, `Ld9BoxHeadless`, `Ld9BoxSVC`) |
| **Host Working Set (Idle, 1×)** | `3,745.7 MB` (3 GB guest) | `2,557.2 MB` (1×) / **`1,514.9 MB/inst`** net RAM @ 4× | **`1,980.2 MB`** (5 GB guest via Hyper-V dynamic memory) | `2,631.7 MB` *(unconfirmed guest boot / no `meminfo`)* |
| **Host Private Commit Charge (Idle, 1×)** | **`5,262.1 MB`** | **`3,149.2 MB`** | `6,128.1 MB` | `7,481.8 MB` *(unconfirmed guest boot)* |
| **Idle Host CPU %** | **`0.72%`** | `4.3%` across 2× parallel | **`0.65%`** | `2.80%` |
| **Gaming Frame-Time (`Mindustry` `gfxinfo`)** | `p50 = 17 ms` (~60 FPS), `p95 = 105 ms`, `p99 = 150 ms` | — | *(Requires Google/store install inside MuMu)* | *(guest boot unconfirmed in JSON: `booted: false`)* |
| **Ads / Mandatory Account / Mandatory Telemetry** | **None / None / None** | **None / None / None** | In-app ads, trial banners, remote telemetry | In-app ads, bundled store, telemetry |

### Engineering Takeaways
*\*Historical footprint qualification: in the recorded `benchmarks/v09x_competitor_bench.json` run, `aetherdroid_binaries` (`19.5 MB`) was hardcoded before `scripts/run_v09x_competitor_bench.ps1` was upgraded to dynamically sum deduplicated release binaries (`aetherdroidd.exe`, `AetherDroid.exe`, `aetherdroid-cli.exe`, `AetherDroid-Setup.exe` = `19.43 MB` on disk), preserve failed trials, and verify LDPlayer ADB serial ownership. Competitive footprint conclusions remain qualified until the hardened harness is rerun.*
- **Where AetherDroid v0.9.x already wins decisively:** 1.8×–2.6× smaller complete installed footprint *(qualified above)*, 5.3× faster cold boot than MuMuPlayer's launch, 14–30% lower private commit charge than MuMu/LDPlayer, only 2 clean host processes (zero background ad/telemetry services), Android 16 with source-built Linux 6.12.38 kernel, and 8× simultaneous `-lowram` AFK scaling (`1.60 GB/inst` net physical RAM).
- **Where MuMuPlayer still leads (honest v1.0 optimization target):** MuMuPlayer's Hyper-V dynamic memory balloon keeps single-instance Working Set at `1,980 MB` even on a 5 GB guest, whereas AetherDroid's QEMU/WHPX + host AMD OpenGL/Vulkan driver maps `~3.7 GB` WS on a 3 GB guest (`~2.2–2.6 GB` WS on a 1 GB `-lowram` guest). Driving active `virtio_balloon` host inflation + shared DXGI surface composition is our top v1.0 memory roadmap item.

---

## 2. Real Continuous Multi-Workload Stability Soak (`benchmarks/v09x_stability_soak.json`)

Executed via `scripts/run_v09x_stability_soak.ps1 -DurationMinutes 5` on `AetherOS 16` (`6.12.38-android16-aetheros+`, RX 9070 XT `-gpu host`, `2048 MB` RAM, 4 vCPUs):

| Soak Metric | Measured Result (Exact) |
| :--- | :--- |
| **Actual Measured Elapsed Duration** | **`5.52 minutes` (`331.3 seconds`)** *(honestly reported; no unelapsed multi-hour claim)* |
| **Continuous Workload Cycles Completed** | **22 cycles** rotating `Mindustry`, `2048-OpenSource`, `MuPDF-Native`, `PixelWheels`, and `Unciv` with live touch taps & swipes |
| **Mid-Soak Stop + Restart Cycle** | Exercised at Cycle 6 (`t=91.0 s -> 123.3 s`, followed by 16 subsequent cycles with 0 VM faults and 2 app exits on Cycles 13 & 18). *Honest qualification: the recorded JSON predates per-sample `vm_pid` logging and strict restart assertions (`scripts/run_v09x_stability_soak.ps1` has since been hardened to record `vm_pid` per sample and assert stop HTTP status, PID replacement, and `boot_completed=1`).* |
| **Daemon `/screen.jpg` HTTP Endpoint Health** | **`22 / 22` (100.0%)** *(HTTP 200 and `> 5 KB` payload per cycle; note: `/screen.jpg` can fall back from SHM v2 to gRPC/ADB and the recorded soak JSON did not capture a transport header, so this confirms endpoint health rather than SHM-exclusivity)* |
| **VM Crashes / Hangs / ADB Drops** | **`0`** |
| **App Retention Across Cycles** | **`20 / 22`** (`app_alive: true` on 20/22 samples; app exits recorded on Cycles 13 and 18 with zero VM impact; exit cause not logged in JSON) |
| **VM Working Set Segmented by Process Lifetime** | **Pre-restart (Cycles 1–6):** `4,021.4 MB -> 4,706.4 MB` (`+685.0 MB` peak during Cycle 6 Mindustry); **Post-restart (Cycles 7–22):** `3,786.2 MB -> 3,994.8 MB` (`+208.6 MB` over 16 cycles). *(Overall endpoint delta `-26.6 MB` spans the Cycle 6 restart; a 5.52-minute soak verifies short-duration stability, NOT proof of zero long-term memory leaks.)* |
| **Daemon Working Set Growth** | `17.4 MB` -> `18.6 MB` (**`+1.2 MB` delta** over 5.52 min; remained well under `< 30 MB` target) |
