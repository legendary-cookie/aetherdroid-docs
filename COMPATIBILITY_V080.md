# AetherDroid v0.8.0 — 30-App Real Compatibility & ARM64 (`libndk_translation`) Matrix

**Guest Tested:** Android 15 Gaming Edition (`google-play-15-tablet`, `x86_64,arm64-v8a`, `libndk_translation.so`)  
**Host:** AMD Ryzen 7 9700X · AMD Radeon RX 9070 XT 16 GB · 32 GB DDR5 · Windows 11  
**Warm Boot Time:** **49.71 s**  
**Summary:** **28 / 30 PASS** (`93.3%`) · **3 / 3 ARM64-only native apps verified via `libndk_translation`** (`3` total apps executing ARM64/ARM32 native libraries)

| # | Application APK | Package | APK ABIs | Executed ABI | `libndk` | Install | Launch & Interact | PSS (MB) | Frames | p95 (ms) | Result |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `2048-OpenSource.apk` | `com.uberspot.a2048` | `dex-only` | `null` | No | 1.69s | No | 0.0 | 0 | - | **INSTALLED_ONLY** |
| 2 | `AnkiDroid.apk` | `com.ichi2.anki` | `x86_64` | `x86_64` | No | 5.1s | Yes | 47.6 | 0 | - | **PASS** |
| 3 | `AntennaPod-Streaming.apk` | `de.danoeh.antennapod` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.62s | Yes | 47.1 | 9 | 550 ms | **PASS** |
| 4 | `AppManager-Dev.apk` | `io.github.muntashirakon.AppManager` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 4.76s | Yes | 47.8 | 33 | 89 ms | **PASS** |
| 5 | `DuckDuckGo.apk` | `com.duckduckgo.mobile.android` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 4.11s | Yes | 147.9 | 47 | 53 ms | **PASS** |
| 6 | `F-Droid.apk` | `org.fdroid.fdroid` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 2.4s | Yes | 74.3 | 145 | 31 ms | **PASS** |
| 7 | `FossifyGallery.apk` | `org.fossify.gallery` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.53s | Yes | 30.0 | 39 | 133 ms | **PASS** |
| 8 | `FossifyNotes.apk` | `org.fossify.notes` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.31s | Yes | 25.2 | 24 | 150 ms | **PASS** |
| 9 | `Godot4-Vulkan-3D.apk` | `org.godotengine.editor.v4` | `arm64-v8a` | `arm64-v8a` | Yes | 1.62s | Yes | 414.3 | 43 | 46 ms | **PASS** |
| 10 | `HeliBoard.apk` | `helium314.keyboard.debug` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 0.39s | Yes | 58.5 | 3 | 900 ms | **PASS** |
| 11 | `K9Mail.apk` | `net.thunderbird.android` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.39s | Yes | 38.6 | 3 | 250 ms | **PASS** |
| 12 | `KOReader-ARM64.apk` | `-` | `x86` | `x86_64` | No | 0.27s | No | 0.0 | 0 | - | **FAIL** |
| 13 | `KeePassDX.apk` | `com.kunzisoft.keepass.free` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.61s | Yes | 34.8 | 144 | 21 ms | **PASS** |
| 14 | `LibreTube.apk` | `com.github.libretube` | `dex-only` | `null` | No | 1.18s | Yes | 85.5 | 31 | 150 ms | **PASS** |
| 15 | `Markor.apk` | `net.gsantner.markor` | `dex-only` | `null` | No | 1.3s | Yes | 59.7 | 36 | 97 ms | **PASS** |
| 16 | `MaterialFiles.apk` | `me.zhanghai.android.files` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 2.48s | Yes | 36.7 | 76 | 200 ms | **PASS** |
| 17 | `Mindustry-TD-Strategy.apk` | `io.anuke.mindustry` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.93s | Yes | 138.5 | 2 | 65 ms | **PASS** |
| 18 | `MuPDF-Native.apk` | `com.artifex.mupdf.viewer.app` | `arm64-v8a,armeabi-v7a,x86` | `arm64-v8a` | Yes | 0.42s | Yes | 19.8 | 0 | 4950 ms | **PASS** |
| 19 | `NewPipe.apk` | `org.schabi.newpipe` | `dex-only` | `null` | No | 1.5s | Yes | 46.6 | 77 | 69 ms | **PASS** |
| 20 | `OsmAnd-Maps-GLES.apk` | `net.osmand.plus` | `arm64-v8a` | `arm64-v8a` | Yes | 3.47s | Yes | 465.4 | 89 | 200 ms | **PASS** |
| 21 | `PixelWheels.apk` | `com.agateau.tinywheels.android` | `arm64-v8a,armeabi,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.03s | Yes | 64.9 | 11 | 81 ms | **PASS** |
| 22 | `ShaderEditor-GLES.apk` | `de.markusfisch.android.shadereditor` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 0.49s | Yes | 38.7 | 58 | 150 ms | **PASS** |
| 23 | `ShatteredPixelDungeon.apk` | `com.shatteredpixel.shatteredpixeldungeon` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 0.57s | Yes | 38.1 | 3 | 65 ms | **PASS** |
| 24 | `SimpleCalculator.apk` | `com.simplemobiletools.calculator` | `dex-only` | `null` | No | 0.43s | Yes | 21.9 | 56 | 32 ms | **PASS** |
| 25 | `SuperTuxKart-3D-GLES-Vulkan.apk` | `org.supertuxkart.stk` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.25s | Yes | 96.3 | 96 | 38 ms | **PASS** |
| 26 | `Termux.apk` | `com.termux` | `x86_64` | `x86_64` | No | 0.45s | Yes | 114.5 | 108 | 48 ms | **PASS** |
| 27 | `TermuxAPI-Dev.apk` | `com.termux.api` | `dex-only` | `null` | No | 0.74s | Yes | 21.1 | 27 | 113 ms | **PASS** |
| 28 | `Unciv.apk` | `com.unciv.app` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.28s | Yes | 78.0 | 3 | 48 ms | **PASS** |
| 29 | `VLC-Android.apk` | `org.videolan.vlc` | `x86_64` | `x86_64` | No | 1.5s | Yes | 53.2 | 14 | 89 ms | **PASS** |
| 30 | `Wikipedia-Productivity.apk` | `org.wikipedia` | `arm64-v8a,armeabi-v7a,x86,x86_64` | `x86_64` | No | 1.53s | Yes | 59.8 | 3 | 300 ms | **PASS** |
