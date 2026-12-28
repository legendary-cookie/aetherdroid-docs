# AetherDroid v0.9.x — Expanded Application & Game Compatibility Database

## Test Environment (Single Uninterrupted Hardware Session)

- **Timestamp (UTC):** `2026-12-28T06:23:46.1961278Z`
- **Guest OS & Kernel:** `AetherOS 16` (`6.12.38-android16-aetheros+`, 100% source-built Linux 6.12.38 + 146 source-built `.ko` modules)
- **ARM64 Binary Translation:** Digitalis / Berberis (`ro.berberis.flags` = `""` -> **MachineIR validation ON**)
- **SELinux Mode:** `Enforcing`
- **Graphics Pipeline:** `host (-GuestAngle, hardware RX 9070 XT OpenGL ES 3.0 + Vulkan 1.4)`
- **Methodology & Honest Qualifications:** Every APK was inspected for native ELF ABIs. In the recorded single-session run (`benchmarks/v09x_compat_results.json`), **60 APKs were freshly installed** via `adb install -r -g` and **27 packages were already installed (`preinstalled`)** on the persistent test instance userdata from earlier v0.9.x validation (the harness bypassed reinstall for those 27 without re-verifying APK hash equality against the staged APK). Each app was launched via `monkey`, exercised with live touch tap + swipe inputs (in the recorded run, interaction checked non-timeout; `scripts/run_v09x_compat_suite.ps1` has since been hardened to require `ExitCode == 0` and match both `helium314.keyboard` and `helium314.keyboard.debug`), verified for live process retention (`pidof`), Digitalis `memfd:exec` mappings, and `dumpsys gfxinfo` frame-time percentiles, then force-stopped.

## Overall Results

| Metric | Result |
| :--- | :--- |
| **Total Real APKs Tested (Recorded Harness Run)** | **87** (**60 newly installed** + **27 preinstalled**; expanded from 32 in v0.9.0) |
| **Passed (Launch + Input + Process Retained)** | **85 / 87 (97.7%)** |
| **Passing Entries with `gfxinfo p50 <= 19 ms` vs `> 19 ms`** | **63 / 85** (`<= 19 ms`), **22 / 85** (`> 19 ms`, including startup/splash-heavy or 0-to-4-frame captures) |
| **VM Faults / Hangs / Unplanned Exits** | **0** |
| **Guest App Crashes / Exits** | **2** (`Fennec-Browser` ARM64 Berberis `si_addr=0x8`; `PPSSPP-Vulkan-3D` rendered in `+290ms` before harness center-tap dismissed first-run storage dialog) |
| **Unsupported ARM32-Only (`INSTALL_FAILED_NO_MATCHING_ABIS`)** | **0** (see `docs/ARM32_TRANSLATION_ANALYSIS.md` for 32-bit policy) |
| **All 4 v0.9.0 Failures Resolved** | **`2048-OpenSource` PASS, `MuPDF-Native` PASS, `Termux-FDroid`+`TermuxAPI-FDroid` PASS, `HeliBoard` PASS** |

## Breakdown by Native ABI Profile

| ABI Classification | Total | Passed | Pass Rate | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `ARM-Mixed` | 1 | 1 | 100.0% | ARM64 slice selected & translated via Digitalis (`MuPDF-Native` PASS) |
| `ARM64-Only` | 7 | 6 | 85.7% | Translated live via Digitalis/Berberis with MachineIR checks ON (`Godot4`, `Kodi`, `KOReader`, `LibreOffice`, `OsmAnd`, `TuxPaint` PASS; `Fennec` `libmozglue.so` null-deref) |
| `DEX-Only` | 23 | 23 | 100.0% | Pure ART/Dalvik bytecode (23/23 = 100% PASS) |
| `x86_64-Native` | 56 | 55 | 98.2% | Native x86_64 execution on WHPX (55/56 PASS; `PPSSPP` renders in 290ms, exited on automated center-tap) |

## Analysis of the 2 Non-Passing Harness Entries

1. **`Fennec-Browser` (`org.mozilla.fennec_fdroid`, `ARM64-Only`):** Genuine guest-app crash under Berberis ARM64 translation. Logcat captured `E berberis: LowAddr fault: sig=11 si_addr=0x8 si_code=1 guest_pc=0x7b51a9369d98 x0=0x0` immediately after loading `libmozglue.so` (Gecko's ARM64 memory/TLS initialization). Cleanly contained inside the guest app; zero VM instability. Use native `x86_64` browsers (`DuckDuckGo`, `Fennec x86_64` build) on 64-bit x86_64 guests.
2. **`PPSSPP-Vulkan-3D` (`org.ppsspp.ppsspp`, `x86_64-Native`):** Dedicated logcat trace confirmed `Surface changed. Resolution: 1280x720 Format: 4`, `Activity #1: starting the render loop`, and `Displayed org.ppsspp.ppsspp/.PpssppActivity for user 0: +290ms` with zero crash (`SIGSEGV`/`SIGABRT`/`FATAL`). The harness's blind center-screen tap `(640, 360)` interacted with PPSSPP's first-run storage dialog; counted conservatively as `CRASH` in the automated 85/87 score to avoid inflating automated harness results.

## Complete 87-Application Test Matrix

| # | Application | Package | ABI Class | Size (MB) | Status | Digitalis `memfd` | Frames | p50 (ms) |
| ---: | :--- | :--- | :--- | ---: | :--- | ---: | ---: | ---: |
| 1 | `Termux-FDroid` | `com.termux` | `x86_64-Native` | 108.6 | **PASS** | 0 | 66 | 21 |
| 2 | `TermuxAPI-FDroid` | `com.termux.api` | `DEX-Only` | 3.8 | **PASS** | 0 | 29 | 16 |
| 3 | `2048-OpenSource` | `com.uberspot.a2048` | `DEX-Only` | 0.8 | **PASS** | 0 | 51 | 15 |
| 4 | `2048-PrivacyFriendly` | `org.secuso.privacyfriendly2048` | `DEX-Only` | 8.9 | **PASS** | 0 | 27 | 18 |
| 5 | `Aegis-2FA` | `com.beemdevelopment.aegis` | `x86_64-Native` | 6.5 | **PASS** | 0 | 18 | 32 |
| 6 | `AetherHome` | `dev.aetherdroid.home` | `x86_64-Native` | 15.6 | **PASS** | 0 | 26 | 19 |
| 7 | `AetherLink-debug` | `dev.aetherdroid.link` | `x86_64-Native` | 15.0 | **PASS** | 4 | 1 | 400 |
| 8 | `AmazeFileManager` | `com.amaze.filemanager` | `x86_64-Native` | 12.2 | **PASS** | 0 | 75 | 16 |
| 9 | `AndFTP-Check` | `com.ghostsq.commander` | `DEX-Only` | 4.8 | **PASS** | 0 | 84 | 16 |
| 10 | `AndorsTrail-RPG` | `com.gpl.rpg.AndorsTrail` | `DEX-Only` | 109.9 | **PASS** | 0 | 4 | 150 |
| 11 | `AnkiDroid` | `com.ichi2.anki` | `x86_64-Native` | 36.0 | **PASS** | 0 | 10 | 19 |
| 12 | `AntennaPod-Streaming` | `de.danoeh.antennapod` | `x86_64-Native` | 15.8 | **PASS** | 4 | 14 | 19 |
| 13 | `Antimatter-Check` | `com.github.ashutoshgngwr.noice` | `DEX-Only` | 4.9 | **PASS** | 0 | 47 | 16 |
| 14 | `Anuto-TD` | `ch.logixisland.anuto` | `DEX-Only` | 6.0 | **PASS** | 0 | 129 | 5 |
| 15 | `AppManager-Dev` | `io.github.muntashirakon.AppManager` | `x86_64-Native` | 26.8 | **PASS** | 4 | 79 | 16 |
| 16 | `AuroraStore` | `com.aurora.store` | `x86_64-Native` | 8.9 | **PASS** | 0 | 11 | 34 |
| 17 | `BinaryEye-ZXing` | `de.markusfisch.android.binaryeye` | `x86_64-Native` | 7.2 | **PASS** | 0 | 68 | 16 |
| 18 | `Chess-DroidFish` | `org.petero.droidfish` | `x86_64-Native` | 62.7 | **PASS** | 0 | 230 | 18 |
| 19 | `ConnectBot-SSH` | `org.connectbot` | `x86_64-Native` | 15.2 | **PASS** | 0 | 3 | 125 |
| 20 | `Droidify` | `com.looker.droidify` | `x86_64-Native` | 5.7 | **PASS** | 0 | 171 | 16 |
| 21 | `DuckDuckGo` | `com.duckduckgo.mobile.android` | `x86_64-Native` | 82.0 | **PASS** | 5 | 81 | 15 |
| 22 | `F-Droid` | `org.fdroid.fdroid` | `x86_64-Native` | 12.2 | **PASS** | 4 | 175 | 18 |
| 23 | `Feeder-RSS` | `com.nononsenseapps.feeder` | `x86_64-Native` | 62.0 | **PASS** | 0 | 64 | 20 |
| 24 | `Fennec-Browser` | `org.mozilla.fennec_fdroid` | `ARM64-Only` | 127.3 | **CRASH** | 0 | 0 | — |
| 25 | `FossifyCalendar` | `org.fossify.calendar` | `x86_64-Native` | 7.8 | **PASS** | 0 | 70 | 16 |
| 26 | `FossifyCamera` | `org.fossify.camera` | `x86_64-Native` | 9.8 | **PASS** | 0 | 15 | 17 |
| 27 | `FossifyClock` | `org.fossify.clock` | `x86_64-Native` | 8.7 | **PASS** | 0 | 47 | 16 |
| 28 | `FossifyFileManager` | `org.fossify.filemanager` | `x86_64-Native` | 9.6 | **PASS** | 0 | 38 | 16 |
| 29 | `FossifyGallery` | `org.fossify.gallery` | `x86_64-Native` | 36.8 | **PASS** | 4 | 35 | 16 |
| 30 | `FossifyMusicPlayer` | `org.fossify.musicplayer` | `x86_64-Native` | 10.6 | **PASS** | 0 | 61 | 5 |
| 31 | `FossifyNotes` | `org.fossify.notes` | `x86_64-Native` | 9.1 | **PASS** | 4 | 46 | 5 |
| 32 | `FossifyPaint` | `org.fossify.paint` | `x86_64-Native` | 7.3 | **PASS** | 0 | 31 | 16 |
| 33 | `FossifyVoiceRecorder` | `org.fossify.voicerecorder` | `x86_64-Native` | 7.0 | **PASS** | 0 | 36 | 16 |
| 34 | `Godot4-Vulkan-3D` | `org.godotengine.editor.v4` | `ARM64-Only` | 158.0 | **PASS** | 12 | 0 | 4950 |
| 35 | `GPSLogger` | `com.mendhak.gpslogger` | `x86_64-Native` | 7.7 | **PASS** | 0 | 52 | 16 |
| 36 | `Gramophone-Audio` | `org.akanework.gramophone` | `x86_64-Native` | 12.0 | **PASS** | 0 | 41 | 5 |
| 37 | `HeliBoard` | `helium314.keyboard.debug` | `x86_64-Native` | 26.0 | **PASS** | 4 | 1 | 300 |
| 38 | `K9Mail` | `net.thunderbird.android` | `x86_64-Native` | 10.3 | **PASS** | 4 | 1 | 150 |
| 39 | `KeePassDX` | `com.kunzisoft.keepass.free` | `x86_64-Native` | 15.6 | **PASS** | 4 | 11 | 20 |
| 40 | `KeyMapper` | `io.github.sds100.keymapper` | `x86_64-Native` | 14.5 | **PASS** | 0 | 31 | 22 |
| 41 | `Kodi-Media` | `org.xbmc.kodi` | `ARM64-Only` | 173.4 | **PASS** | 4 | 20 | 16 |
| 42 | `KOReader-ARM64` | `org.koreader.launcher` | `ARM64-Only` | 28.7 | **PASS** | 4 | 27 | 16 |
| 43 | `Lemuroid-Libretro` | `com.swordfish.lemuroid` | `x86_64-Native` | 11.4 | **PASS** | 0 | 29 | 16 |
| 44 | `Lexica-WordGame` | `com.serwylo.lexica` | `DEX-Only` | 13.6 | **PASS** | 0 | 11 | 19 |
| 45 | `LibreOffice-Viewer` | `org.documentfoundation.libreoffice` | `ARM64-Only` | 86.6 | **PASS** | 4 | 12 | 32 |
| 46 | `Librera-MuPDF` | `com.foobnix.pro.pdf.reader` | `x86_64-Native` | 122.9 | **PASS** | 0 | 41 | 16 |
| 47 | `LibreTorrent-Native` | `org.proninyaroslav.libretorrent` | `x86_64-Native` | 22.7 | **PASS** | 0 | 0 | 4950 |
| 48 | `LibreTube` | `com.github.libretube` | `DEX-Only` | 8.8 | **PASS** | 0 | 150 | 19 |
| 49 | `LoopHabits` | `org.isoron.uhabits` | `DEX-Only` | 10.3 | **PASS** | 0 | 48 | 5 |
| 50 | `Luanti-Minetest-3D` | `net.minetest.minetest` | `x86_64-Native` | 41.5 | **PASS** | 0 | 21 | 16 |
| 51 | `Markor` | `net.gsantner.markor` | `DEX-Only` | 11.3 | **PASS** | 0 | 47 | 5 |
| 52 | `MaterialFiles` | `me.zhanghai.android.files` | `x86_64-Native` | 10.4 | **PASS** | 4 | 76 | 19 |
| 53 | `MicroMathPlus` | `com.mkulesh.micromath.plus` | `DEX-Only` | 8.3 | **PASS** | 0 | 61 | 16 |
| 54 | `Mindustry-TD-Strategy` | `io.anuke.mindustry` | `x86_64-Native` | 74.6 | **PASS** | 5 | 22 | 16 |
| 55 | `Minesweeper` | `org.secuso.privacyfriendlyminesweeper` | `DEX-Only` | 6.0 | **PASS** | 0 | 29 | 18 |
| 56 | `Minetest-Classic` | `org.freeminer.freeminer` | `x86_64-Native` | 132.5 | **PASS** | 0 | 119 | 16 |
| 57 | `MuPDF-Native` | `com.artifex.mupdf.viewer.app` | `ARM-Mixed` | 16.3 | **PASS** | 4 | 0 | 4950 |
| 58 | `NetGuard-Native` | `eu.faircode.netguard` | `x86_64-Native` | 2.7 | **PASS** | 0 | 71 | 16 |
| 59 | `NewPipe` | `org.schabi.newpipe` | `DEX-Only` | 11.3 | **PASS** | 0 | 64 | 15 |
| 60 | `OpenCamera` | `net.sourceforge.opencamera` | `DEX-Only` | 5.0 | **PASS** | 0 | 170 | 16 |
| 61 | `OpenSudoku` | `org.moire.opensudoku` | `x86_64-Native` | 4.4 | **PASS** | 0 | 11 | 19 |
| 62 | `OpenVPN-Native` | `de.blinkt.openvpn` | `x86_64-Native` | 37.6 | **PASS** | 0 | 40 | 5 |
| 63 | `OsmAnd-Maps-GLES` | `net.osmand.plus` | `ARM64-Only` | 154.4 | **PASS** | 14 | 114 | 25 |
| 64 | `Phyphox-Sensors` | `de.rwth_aachen.phyphox` | `x86_64-Native` | 7.6 | **PASS** | 0 | 47 | 19 |
| 65 | `PixelWheels` | `com.agateau.tinywheels.android` | `x86_64-Native` | 28.1 | **PASS** | 5 | 2 | 200 |
| 66 | `PPSSPP-Vulkan-3D` | `org.ppsspp.ppsspp` | `x86_64-Native` | 45.1 | **CRASH** | 0 | 0 | — |
| 67 | `PrimitiveFTPd` | `org.primftpd` | `DEX-Only` | 10.7 | **PASS** | 0 | 73 | 16 |
| 68 | `Puzzles-SimonTatham` | `name.boyle.chris.sgtpuzzles` | `x86_64-Native` | 10.1 | **PASS** | 0 | 91 | 16 |
| 69 | `RadioDroid-Audio` | `net.programmierecke.radiodroid2` | `DEX-Only` | 9.9 | **PASS** | 0 | 68 | 16 |
| 70 | `RedReader` | `org.quantumbadger.redreader` | `x86_64-Native` | 9.1 | **PASS** | 0 | 34 | 16 |
| 71 | `RethinkDNS-Go` | `com.celzero.bravedns` | `x86_64-Native` | 30.8 | **PASS** | 0 | 42 | 14 |
| 72 | `Seal-Ytdlp` | `com.junkfood.seal` | `x86_64-Native` | 43.1 | **PASS** | 0 | 4 | 117 |
| 73 | `ShaderEditor-GLES` | `de.markusfisch.android.shadereditor` | `x86_64-Native` | 3.5 | **PASS** | 4 | 54 | 16 |
| 74 | `ShatteredPixelDungeon` | `com.shatteredpixel.shatteredpixeldungeon` | `x86_64-Native` | 27.7 | **PASS** | 4 | 3 | 48 |
| 75 | `SigGen-Audio` | `org.billthefarmer.siggen` | `DEX-Only` | 0.1 | **PASS** | 0 | 41 | 19 |
| 76 | `SimpleCalculator` | `com.simplemobiletools.calculator` | `DEX-Only` | 7.2 | **PASS** | 0 | 67 | 16 |
| 77 | `Sudoku` | `org.secuso.privacyfriendlysudoku` | `DEX-Only` | 5.0 | **PASS** | 0 | 28 | 5 |
| 78 | `SuperTuxKart-3D-GLES-Vulkan` | `org.supertuxkart.stk` | `x86_64-Native` | 157.7 | **PASS** | 0 | 15 | 29 |
| 79 | `Transistor-Audio` | `org.y20k.transistor` | `DEX-Only` | 3.3 | **PASS** | 0 | 12 | 19 |
| 80 | `Tuner-DSP` | `org.billthefarmer.tuner` | `DEX-Only` | 0.2 | **PASS** | 0 | 245 | 32 |
| 81 | `Tusky-Social` | `com.keylesspalace.tusky` | `x86_64-Native` | 21.4 | **PASS** | 0 | 31 | 15 |
| 82 | `TuxPaint-SDL2` | `org.tuxpaint` | `ARM64-Only` | 146.2 | **PASS** | 4 | 27 | 15 |
| 83 | `Unciv` | `com.unciv.app` | `x86_64-Native` | 22.8 | **PASS** | 4 | 2 | 27 |
| 84 | `VectorPinball` | `com.dozingcatsoftware.bouncy` | `x86_64-Native` | 3.1 | **PASS** | 0 | 50 | 16 |
| 85 | `VLC-Android` | `org.videolan.vlc` | `x86_64-Native` | 36.6 | **PASS** | 0 | 10 | 19 |
| 86 | `WiFiAnalyzer` | `com.vrem.wifianalyzer` | `DEX-Only` | 2.0 | **PASS** | 0 | 259 | 16 |
| 87 | `Wikipedia-Productivity` | `org.wikipedia` | `x86_64-Native` | 103.9 | **PASS** | 0 | 33 | 16 |
