# AetherDroid v0.6.0 — Independent Release Review

**Verdict — 🔴 NO-GO for public release**

v0.6.0 delivers a meaningful visual improvement across all three interfaces. However, authorization enforcement, remote desktop input correctness, backup integrity, and installer safety remain release blockers.

**Review scope:** Current working-tree changes against v0.5.0 (`4ae1f41`), newly added source files, relevant supporting implementations, and all seven supplied screenshots. This is a static source and visual review. I did not independently execute the Windows binaries, Android APKs, or benchmarks.

## 1. Visual design scores

| Product | v0.5.0 | v0.6.0 | Change |
|---|---:|---:|---:|
| AetherDroid Desktop | 7.6 | **8.6** | +1.0 |
| Aether Home | 8.3 | **8.8** | +0.5 |
| AetherLink | 7.7 | **8.5** | +0.8 |
| **Overall average** | **7.87** | **8.63** | **+0.76** |

### AetherDroid Desktop — 8.6/10

*Screenshots 1–2*

- Excellent compact desktop proportions, restrained colors, and consistent iconography.
- Frameless window controls and emulator toolbar look substantially more professional.
- Device management hierarchy is immediately understandable.
- **P2:** Device thumbnails are undersized, some toolbar icons lack visual distinction, and stopped-device actions could have stronger contrast.

### Aether Home — 8.8/10

*Screenshot 3*

- Strongest visual implementation in this release.
- Original wallpaper, tablet-oriented layout, translucent dock, and native application icons create a cohesive identity.
- Good separation between search, applications, and navigation.
- **P2:** Truncated game labels, the generic Android package icon in the dock, and the visible carrier utility reduce refinement.

### AetherLink — 8.5/10

*Screenshots 4–7*

- Consistent visual language with Desktop.
- Strong hierarchy, readable statuses, and well-proportioned device cards.
- Landscape gaming correctly preserves the visible 16:9 guest area in the supplied screenshot.
- **P2:** Excessive unused portrait space, exposed encoder identifiers (`h264_amf`), oversized LIVE badge, and slight thumbnail cropping.
- Remote desktop toolbar needs better adaptive sizing and telemetry presentation.

**Visual conclusion:** No confirmed P0/P1 purely visual blocker. All three interfaces are visually suitable for a release candidate.

---

## 2. P0/P1 release blockers

### 🔴 P0-01 — HTTP RBAC fails to enforce instance isolation

**Evidence:** `aetherdroid-daemon/src/main.rs:281–333,539–555`, `aetherdroid-link/src/lib.rs:292–365,579–620`

The HTTP middleware verifies session tokens and restricts Viewer mutations, but does not enforce `allowed_instances` or consistently require administrative privileges for destructive operations.

The separate `AetherLinkService::authorize()` implementation contains these checks. The HTTP request path does not invoke it.

Consequently, a paired Controller can reach destructive instance operations, including deletion, outside its intended authorization scope.

**Required fix:** Enforce centralized, action-specific authorization across every HTTP route, including listing, streaming, backup, deletion, synchronization, and batch operations. Add HTTP-level authorization regression tests.

### 🟠 P1-01 — Remote transport exposes credentials and streams

**Evidence:** `aetherdroid-daemon/src/main.rs:2178–2185`, `AetherLinkApi.kt:213–244`, Android manifest.

The daemon serves HTTP, the Android client permits cleartext traffic, and authentication uses bearer tokens.

Loopback defaults are appropriate. Direct network deployment without a protected tunnel exposes sensitive session credentials, screen contents, and remote-control traffic.

**Required fix:** Require authenticated encrypted transport for remote connections or explicitly restrict supported remote deployment to a secure tunnel.

### 🟠 P1-02 — Active streams survive authorization revocation

**Evidence:** `daemon/src/main.rs:1069–1075,1648–1664,1709–1757`, `daemon/src/stream.rs:88–173,177–267`

Authorization is checked when a stream begins. The running streaming tasks receive no session-revocation or desktop-disable cancellation signal.

A previously authorized stream can continue transmitting after permissions are withdrawn.

**Required fix:** Bind stream lifetime to the authenticated session and terminate capture immediately on revocation, expiration, or feature disablement.

### 🟠 P1-03 — Remote desktop keyboard and scrolling are broken

**Evidence:** `MainActivity.kt:2107–2111,2159–2174`, `AetherLinkApi.kt:186–205`, `daemon/src/main.rs:1807–1875`

The mobile client and daemon disagree on the input protocol.

| Operation | Android sends | Daemon expects |
|---|---|---|
| Keyboard action | `key` | `keys` |
| Keyboard shortcut | `key` | `hotkey` |
| Scroll amount | `delta` | `wheel_delta` |

More seriously, the daemon defaults unknown mouse actions to a left-click. Keyboard commands can therefore cause unintended desktop clicks.

**Required fix:** Align the protocol, reject unknown actions, and add end-to-end input contract tests.

### 🟠 P1-04 — Remote desktop zoom produces incorrect clicks

**Evidence:** `MainActivity.kt:1986–2020,2047–2063`

Desktop video applies zoom and pan through `graphicsLayer`, while pointer coordinates use the original untransformed video rectangle.

Letterbox taps are also clamped to desktop edges instead of being rejected.

**Required fix:** Apply the inverse display transformation before mapping input. Reject coordinates outside the visible desktop and validate monitor boundaries.

### 🟠 P1-05 — Device backup can omit actual Android userdata

**Evidence:** `daemon/src/main.rs:1894–1923`, `storage/src/lib.rs:223–241`, `backend/src/lib.rs:182–218`

The new Backup Device action uses an exporter that archives only top-level files.

The AOSP backend stores its virtual device under a nested `avd/` directory. Snapshot files also reside in a nested directory.

A backup can report success while excluding essential device data.

**Required fix:** Implement backend-aware, consistent backups and verify complete restoration of installed applications and userdata before exposing this action as successful.

### 🟠 P1-06 — Installer integrity and uninstall safety

**Evidence:** `aetherdroid-setup/src/main.rs:103–214,308–350`

Three issues require correction:

- SHA-256 hashes are generated after installation, providing subsequent corruption detection but no independent verification of the original payload.
- Uninstallation trusts manifest file paths without revalidating containment within the installation directory.
- Repair defaults to the setup executable's directory, which may be the installed directory itself, leaving no independent recovery source.

**Required fix:** Validate against a trusted release manifest, restrict file operations to approved installation paths, require complete payloads, and repair from a verified independent source.

---

## 3. Architecture assessment

| Component | Assessment | Principal concern |
|---|---|---|
| Pure-Rust egui Desktop | 🟢 Good | Further interaction and accessibility refinement |
| Daemon HTTP/RBAC | 🔴 Blocked | Authorization policy disconnected from HTTP enforcement |
| H.264 streaming | 🟠 Needs work | Session lifetime and trustworthy performance measurements |
| Annex-B parser | 🟠 Needs integration | Standalone parser tests do not establish production decoder correctness |
| Aether Home | 🟢 Good | Application refresh and launcher lifecycle coverage |
| AetherLink | 🔴 Blocked | Input protocol and coordinate transformation |
| Native installer | 🔴 Blocked | Payload trust, repair, and uninstall safety |

### Additional P2 engineering improvements

- Replace per-action PowerShell process creation with a persistent native Windows input implementation.
- Move synchronous ZIP compression off asynchronous daemon request workers.
- Bound Annex-B parser buffering and verify its integration with actual streaming consumers.
- Surface mobile API errors instead of silently discarding failed operations through `runCatching`.
- Exclude generated Gradle directories, APK build outputs, and machine-specific `local.properties` from release commits.

## 4. Performance evidence

| Screenshot observation | Assessment |
|---|---|
| Android 14 guest visibly running | Observed |
| Landscape gaming displays 61 FPS / 11 ms | Observed HUD reading |
| Remote desktop displays 31 FPS / 822 ms | Observed HUD reading, requires investigation |
| Hardware encoder reported as `h264_amf` | Observed |
| Sustained low-latency gameplay | Unverified |
| Competitive performance against MuMuPlayer/LDPlayer | Unverified |

The displayed **822 ms** is particularly concerning. The implementation measures an HTTP ping request, so this value does not independently establish video end-to-end latency. Likewise, the gaming HUD cannot establish sustained frame pacing or input responsiveness.

## 5. Final release decision

| Release gate | Decision |
|---|---|
| Desktop visual quality | ✅ Pass |
| Android launcher visual quality | ✅ Pass |
| Mobile visual quality | ✅ Pass |
| Security and authorization | ❌ Fail |
| Remote control correctness | ❌ Fail |
| Backup and recovery integrity | ❌ Fail |
| Installer safety | ❌ Fail |
| Performance acceptance | ⚠️ Unverified |

**Final verdict — NO-GO for v0.6.0 public release.**

Retain this build as an internal release candidate. Resolve the **one P0 and six P1 findings**, then repeat workspace validation, HTTP authorization tests, live remote-input testing, backup restoration, and Windows installation lifecycle testing.

The visual redesign is successful. The next milestone should prioritize security and behavioral correctness over another visual redesign.