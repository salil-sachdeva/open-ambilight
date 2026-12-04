# Product Requirements Document (PRD): `open-ambilight`

**Version:** 1.0  
**Target Platforms:** Android TV, Google TV, Fire TV (API 28+ / Android 9+, `targetSdk` 35; `AudioPlaybackCapture` requires API 29+)  
**License:** MIT  
**Status:** Draft

---

## 1. Overview & Vision

`open-ambilight` is a 100% open-source, free, zero-telemetry ambient lighting application for Android TV, Google TV, and Fire TV. It turns any smart light setup on the home Wi-Fi network into a low-latency Ambilight-style extension of the TV screen or TV audio—**without** an external HDMI capture box, root access, cloud accounts, subscriptions, or paywalls.

### Core Principles
- **Zero Hardware, Zero Root:** Uses standard Android `MediaProjection` and `AudioPlaybackCapture` APIs directly on the TV or streaming stick.
- **Local-First & Private:** All screen sampling, audio DSP, web companion hosting, and light control happen strictly on the local LAN. No analytics, crash reporters, ads, or licensing servers. (The sole optional external network call is `https://discovery.meethue.com/` as a fallback when mDNS cannot find a Hue Bridge.)
- **10-Foot First UI:** Built with Jetpack Compose for TV (`androidx.tv:tv-material`) for effortless D-pad navigation, paired with a unified mobile companion web app for tasks that are tedious with a remote (drag-and-drop placement, pasting tokens, JSON backup).
- **Safe by Default:** Enforces a photosensitivity slew-rate limiter across all modes and gracefully handles DRM-protected black frames.

---

## 2. Core Functional Requirements (Feature Parity)

### 2.1 Screen Sync Pipeline
- **On-Device Capture:** Request standard Android `MediaProjection` permission via a translucent `CaptureActivity` and run a persistent foreground `SyncService` (`mediaProjection | connectedDevice | microphone`).
- **Adaptive Capture Rate:** Automatically select capture pacing based on hardware capability:
  - **30 FPS (`33 ms`)** on high-tier devices (NVIDIA Shield, Google TV Streamer, native smart TVs).
  - **20 FPS (`50 ms`)** on resource-constrained streaming sticks (Chromecast with Google TV, Fire TV Stick, budget boxes).
- **Downsampled Sampling Grid:** Downsample each captured RGBA frame immediately into a `64 × 36` RGB float grid (`2,304` pixels) normalized to `[0, 1]` using Rec. 709 luminance (`0.2126 R + 0.7152 G + 0.0722 B`).
- **Dynamic Letterbox & Pillarbox Cropping:** Scan up to 25% of outer edges (9 rows top/bottom, 16 columns left/right) for luminance `< 0.035` so 21:9 cinema bars or 4:3 pillarboxes are excluded from zone sampling.
- **3D Spatial Zone Sampling:** Every light has a normalized 3D position `(x, y, z)` in `[-1, 1]` (or line/strip segment `[(x1, y1), (x2, y2)]` for LED strips). Each light samples and averages the cropped grid region corresponding to its position.
- **Color Shaping & Smoothing:**
  - User-adjustable **Brightness** (`0–150%`), **Saturation**, and **Warm Dark Floor** (keeps near-black scenes softly lit rather than snapping bulbs off).
  - Exponential temporal smoothing `alpha = 1 - exp(-dt / tau)` with **Cinema/Video** (`tau = 0.3 s`) and **Game** (`tau = 0.1 s`) responsiveness modes.
- **Photosensitivity & Seizure Protection:**
  - Mandatory first-run health notice before sync can start.
  - Hard-enforced per-frame luminance slew-rate limiter capping full-range transitions at `<= 3.0 / s` (staying below the 3 Hz photosensitive flash threshold) in both Screen Sync and Music Sync.

### 2.2 DRM / Protected Content Handling
Android's `MediaProjection` outputs black frames for Widevine / `FLAG_SECURE` apps (Netflix, Prime Video, Disney+).
- **Black-Frame Detection:** Detect sustained black output (`mean luminance < 0.012` for `> 3.0 s`) and crossfade over `2.5 s` into the configured fallback:
  1. **Ambient Glow:** Slow 60-second cosine wave across a curated warm/teal/violet palette.
  2. **Hold Last Colors:** Retains the last non-black frame colors with a gentle 8-second breathing modulation (`0.925 ± 0.075`).
  3. **Dim:** Fades smoothly to the configured dark floor.
  4. **Auto-Switch to Audio Sync (QoL Upgrade):** Automatically transition to Music/Audio Sync while DRM black frames persist (when the playing app permits `AudioPlaybackCapture`), then seamlessly crossfade back to Screen Sync when video pixels return.

### 2.3 Music / Audio Sync
- **Internal Audio Capture:** Reuse the active `MediaProjection` token with `AudioPlaybackCaptureConfiguration` (`USAGE_MEDIA`, `USAGE_GAME`, `USAGE_UNKNOWN`) at **48 kHz mono 16-bit PCM** (API 29+, `RECORD_AUDIO` permission).
- **Zero-FFT 3-Band Crossover:** Split audio into Bass (`< 150 Hz`), Mids (`150–2500 Hz`), and Highs (`> 2500 Hz`) using two lightweight one-pole IIR filters.
- **Beat Detection & Styles:** Adaptive RMS auto-gain + beat onset detection with a `334 ms` refractory window (max ~3 beats/sec) and a 5-second silence detector.
  - **Pulse:** Beat-driven brightness kicks and hue jumps.
  - **Flow:** Continuous energy-driven color drift.
  - All audio outputs pass through the photosensitivity slew-rate limiter.

### 2.4 Supported Smart Light Protocols (8 Backends + Virtual Preview)

| System | Discovery | Streaming Transport | Target Rate | Key Capabilities |
|---|---|---|---|---|
| **Philips Hue (Entertainment)** | mDNS (`_hue._tcp`) + optional `discovery.meethue.com` fallback | **DTLS 1.2 PSK** over UDP `2100` (`HueStream` v2, up to 20 channels/pkt) | **50 Hz** | Native Entertainment Area 3D coordinates; sends 50 "hand-back" fade frames (20 ms apart) on stop before deactivating streaming. |
| **Philips Hue (REST fallback)** | Same as above | HTTPS CLIP v2 `PUT` | ≤ 10 req/s | Used for non-Entertainment rooms or older bridges; delta threshold `0.02`. |
| **WLED** | mDNS (`_wled._tcp`) + manual IP | **UDP DDP** (`4048`) + HTTP `/json/info`, `/json/state` | **50 Hz** | Interpolates colors across multi-LED strips; chunks DDP payloads up to 1,440 B (480 RGB LEDs/packet). |
| **LIFX** | UDP broadcast `255.255.255.255:56700` | **LAN UDP** `56700` (binary protocol) | **20 Hz** | RGB→HSBK conversion; single bulbs and 16-zone multizone strips. |
| **Nanoleaf** | mDNS / SSDP + pairing | OpenAPI HTTP (`16021`) + **External Control v2 UDP** (`60222`) | **20 Hz** | Enables `extControl` v2 via `PUT /state`, streams per-panel-ID RGB frames over UDP. |
| **WiZ** | UDP broadcast `38899` | **UDP JSON** `38899` (`setPilot`) | **10 Hz** | Delta-skip threshold (`0.02`) to avoid flooding Wi-Fi bulbs. |
| **Govee** | Multicast `239.255.255.250:4001` / UDP `4002` | **UDP JSON** `4003` | **10 Hz** | Requires LAN Control enabled in Govee Home; streams color + brightness with change thresholding. |
| **Yeelight** | SSDP `1982` + TCP `55443` | **Reverse TCP Music Mode** (`ServerSocket` on TV) | **10 Hz** | Opens a local `ServerSocket` and sends `set_music` so bulbs connect back to the TV, bypassing the 60 cmd/min rate limit. |
| **Home Assistant** | Companion Web App / QR (URL + Long-Lived Token) | REST `/api/states` & `/api/services/light/turn_on` (optional WS) | Throttled | Delta threshold `0.02`; **sorts changed lights by largest RGB delta first** and dispatches top batch per tick. |
| **Preview Room** | Built-in | In-memory virtual 5-light room (`left`, `top-left`, `top`, `top-right`, `right`) | **30 Hz** | Zero-hardware demo and UI testing mode. |

### 2.5 Pre-Sync State Snapshot & Guaranteed Restore
- Before streaming begins, snapshot every participating light's current state (power, brightness, color mode, RGB/XY/HS/kelvin, active effect) and persist it locally.
- On user Stop, room switch, or TV `SCREEN_OFF`, restore all lights to their pre-sync state (acquiring a short `WakeLock` + `WifiLock` on `SCREEN_OFF` so restoration completes before sleep).
- If the app or TV crashes mid-sync, detect the un-restored snapshot on next boot/launch and offer or execute cleanup restoration.

### 2.6 Boot & Wake Auto-Start
- Optional **Start with TV** (`BootReceiver` on `BOOT_COMPLETED` + `SyncService` listener on `SCREEN_ON`).
- On Android 10+, guides the user to grant `SYSTEM_ALERT_WINDOW` ("Display over other apps") if they want `CaptureActivity` to launch automatically from the background on wake/boot.

---

## 3. Quality-of-Life (QoL) Improvements

These upgrades preserve full compatibility with the core experience while solving common real-world pain points:

1. **Mixed-Brand Unified Rooms:**  
   Users are not locked into one ecosystem per room. A single room can combine a WLED TV strip (50 Hz), two Hue floor lamps (50 Hz DTLS), and a WiZ bias bulb (10 Hz). Each adapter runs in its own paced loop so slower bulbs never throttle faster strips.
2. **Per-Light Calibration:**  
   Individual per-light **Brightness Multiplier** (`0.2×–1.5×`), **Gamma Trim**, and **Warm/Cool White-Balance Offset** so mismatched LED strips and smart bulbs match perceptually.
3. **One-Click Profiles & Presets:**  
   Built-in presets (`Cinema`, `Game`, `Sports`, `Music`, `Night`) plus user-created custom profiles that bundle smoothing `tau`, brightness, saturation, dark floor, and DRM fallback mode.
4. **Unified Companion Web App (Single Port `8787` + QR + mDNS):**  
   Replaces fragmented setup/placement servers with one responsive mobile web app (`http://<tv-ip>:8787` and `open-ambilight.local:8787`):
   - Home Assistant URL/token & manual IP entry.
   - Interactive drag-and-drop TV room map for bulbs and multi-LED strips (`x, y, z`, endpoints, edge/corner snapping, clockwise/counter-clockwise strip direction).
   - **"Identify / Blink" button** per light so users know which physical bulb they are dragging.
   - Live zone color preview, profile switching, and full JSON config export/import.
5. **Local Control API (Bidirectional Home Assistant / Automation):**  
   Lightweight LAN HTTP endpoints (`GET /api/status`, `POST /api/sync/start`, `POST /api/sync/stop`, `POST /api/profile`, `POST /api/brightness`) with optional pairing PIN/token so Home Assistant automations or smart buttons can trigger sync when a console or HDMI input turns on.
6. **TV Calibration Pattern & Toggleable Diagnostics HUD:**  
   - Built-in full-screen color-edge test pattern (red left, green top, blue right, yellow bottom + 21:9 crop test) to verify light placement without hunting for a YouTube test video.
   - Optional translucent HUD showing capture FPS, per-backend send Hz, active crop margins, DRM state, and dropped/error packet counts.
7. **Optional Zero-Prompt ADB Power-User Guide:**  
   In-app instructions showing power users how to run a one-time `adb shell appops set <package> PROJECT_MEDIA allow` command so Android skips the `MediaProjection` confirmation dialog across reboots. Standard system prompt remains the default.

---

## 4. User Interface & 10-Foot TV UX Specification

### 4.1 Design Language
- **Ambient Dark Surface:** Deep neutral charcoal/obsidian surfaces (`#0B0D12` background, `#141821` elevated cards) so UI menus do not cast unwanted bright light onto the wall while calibrating.
- **Dynamic Accent Ring:** Subtle ambient glow reflecting the live average screen/audio colors without distracting from content.
- **10-Foot Typography & Focus:** Minimum `16sp` body text, `24–36sp` headings, high-contrast focus borders with subtle scale/glow on D-pad focus, and zero focus traps (predictable `Left/Right/Up/Down/Back` navigation).

### 4.2 Information Architecture
- **First-Run 3-Step Wizard:**
  1. *Health & Photosensitivity Notice* (explicit accept required).
  2. *Connect Lights or Try Preview Room* (auto-scan + QR companion option).
  3. *Verify & Start Sync* (quick test + Start Sync).
- **Main App Shell:** Compact persistent left navigation rail (`Home`, `Rooms`, `Placement`, `Tuning`, `System`) that collapses to icons when content is focused.

### 4.3 Screen-by-Screen Requirements
1. **Home Dashboard:**
   - Hero **Start / Stop Sync** card with live 5-zone ambient ring preview.
   - Quick **Mode Toggle** (`Screen` / `Music`).
   - Horizontal **Profile Strip** (`Cinema`, `Game`, `Sports`, `Music`, `Night`).
   - Compact **Status Strip**: Active room name, connected light count, live FPS, DRM/fallback indicator.
2. **Rooms & Discovery:**
   - Parallel discovery scan across all 8 protocols with real-time progress chips.
   - Mixed-brand room builder (check/uncheck discovered lights into a room, rename rooms, set default room).
   - "Add via Phone (QR)" button for Home Assistant tokens or manual IPs.
3. **Placement & Calibration:**
   - Visual TV frame showing live cropped aspect ratio and placed lights/strips around/behind the TV.
   - D-pad nudging (`x, y, z`), edge/corner snap presets, strip direction flip, and **"Blink to Identify"**.
   - Embedded **QR Code** to open the exact same map on a phone for drag-and-drop editing in real time.
   - **"Launch Test Pattern"** button to display the on-screen color calibration canvas.
4. **Tuning & Safety:**
   - Live sliders (instant feedback on lights): Brightness, Saturation, Dark Floor, Smoothing (`Video` ↔ `Game`), Music Sensitivity & Style (`Pulse` / `Flow`).
   - DRM Fallback selector (`Ambient Glow`, `Hold Last`, `Dim`, `Auto-Switch to Audio`).
   - Photosensitivity Slew Limiter status (enabled by default, clearly documented).
5. **System & Diagnostics:**
   - Start on Boot / Wake toggle + `SYSTEM_ALERT_WINDOW` permission status & guided shortcut.
   - Local Control API toggle, LAN URL, and optional pairing PIN.
   - Backup & Restore (export/import JSON via Companion Web App or local storage).
   - ADB Zero-Prompt setup instructions.
   - Live Diagnostics panel (per-backend Hz, packet success/error counters, device profile tier).

---

## 5. Non-Functional Requirements, Privacy & Roadmap

### 5.1 Performance & Resource Budgets
- **End-to-End Latency:** `< 40 ms` from `ImageReader` frame availability to UDP packet transmission for Hue DTLS and WLED DDP.
- **Hot-Path Allocation:** Zero per-frame heap allocations in the downsampling and zone-sampling loop (reuse pre-allocated `FloatArray` buffers).
- **Resource Ceiling on Sticks:** `<= 10%` average CPU and `< 100 MB` RSS memory during active 20–30 FPS sync on Chromecast with Google TV / Fire TV Stick.

### 5.2 Privacy & Security
- **Zero Telemetry:** No analytics, no crash reporting SDKs, no ad networks, no account login.
- **LAN-Only Binding:** Embedded HTTP server binds strictly to private LAN interfaces and validates all inputs; sensitive credentials (Hue `clientkey`, HA Bearer token, Nanoleaf token) are stored via Android Keystore encryption.

### 5.3 Phased Delivery Roadmap
- **Phase 1 — Core Foundation:** Modular project setup, `MediaProjection` + `64×36` sampler, black-bar cropper, 3 Hz slew limiter, DRM fallback, Hue DTLS + WLED DDP + Virtual Preview, and TV Home/Placement/Tuning Compose UI.
- **Phase 2 — Full Ecosystem & Music:** Remaining 6 light protocols (LIFX, Nanoleaf, WiZ, Govee, Yeelight, HA), `AudioPlaybackCapture` 3-band IIR Music Sync, Mixed-Brand `CompositeRoomSession`, and Unified Companion Web App (`8787`).
- **Phase 3 — QoL & Automation:** Per-light calibration, `Auto-Switch to Audio` DRM fallback, Local Control API, TV Calibration Pattern, Diagnostics HUD, JSON Backup/Restore, and ADB zero-prompt guide.

### 5.4 Explicit Non-Goals
- No HDMI capture card / USB grabber support.
- No root-only frame-buffer hacks (must work on stock retail Google TV / Fire TV devices).
- No cloud relay, remote-outside-LAN control, user accounts, or paid licensing backend.
