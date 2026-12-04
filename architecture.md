# Architecture Document: `open-ambilight`

**Target:** Android TV / Google TV / Fire TV (Kotlin, Coroutines, Jetpack Compose for TV)  
**Companion:** Embedded LAN HTTP Server + Single-Page Web App (Port `8787`)  
**Corresponding PRD:** [PRD.md](./PRD.md)

---

## 1. High-Level System Architecture

`open-ambilight` separates Android OS lifecycle/capture concerns from pure-Kotlin DSP, protocol encoding, and multi-backend light orchestration. This keeps hot-path processing allocation-free and allows the color engine and wire encoders to be unit-tested on the JVM without an Android device.

```mermaid
flowchart TB
    subgraph OS["Android TV / Google TV OS"]
        MP["MediaProjection & VirtualDisplay"]
        APC["AudioPlaybackCapture (48 kHz PCM)"]
        BR["BootReceiver & SCREEN_ON / SCREEN_OFF"]
    end

    subgraph Service["SyncService (Foreground Service)"]
        SC["ScreenCapturePipeline (ImageReader -> 64x36 Grid)"]
        AC["AudioCapturePipeline (AudioRecord -> 3-Band IIR)"]
        CE["ColorEngine (Crop, Zone Sample, EMA, 3 Hz Slew Limit)"]
        DRM["DrmFallbackEngine (Black-Frame Detector & Crossfade)"]
        DISP["CompositeRoomSession (Per-Adapter Paced Loops)"]
    end

    subgraph Backends["core:lights Adapters"]
        HUE["Hue (DTLS 1.2 PSK :2100 / CLIP v2)"]
        WLED["WLED (UDP DDP :4048)"]
        LIFX["LIFX (UDP :56700)"]
        NANO["Nanoleaf (UDP :60222)"]
        WIZ["WiZ (UDP :38899)"]
        GOV["Govee (UDP :4003)"]
        YEE["Yeelight (Reverse TCP Music Mode)"]
        HA["Home Assistant (REST / WS)"]
        PREV["PreviewSession (Virtual 5-Light)"]
    end

    subgraph UI_Net["UI, Storage & Companion"]
        TVUI["Compose for TV UI (15 Hz Telemetry)"]
        HTTP["Unified Companion & Control Server (:8787)"]
        STORE["Local Config & Keystore Storage"]
    end

    MP --> SC
    APC --> AC
    BR --> Service

    SC --> CE
    AC --> CE
    CE <--> DRM
    CE --> DISP

    DISP --> HUE
    DISP --> WLED
    DISP --> LIFX
    DISP --> NANO
    DISP --> WIZ
    DISP --> GOV
    DISP --> YEE
    DISP --> HA
    DISP --> PREV

    TVUI <--> Service
    HTTP <--> Service
    STORE <--> Service
    STORE <--> TVUI
    STORE <--> HTTP
```

---

## 2. Gradle & Package Module Structure

Splitting the codebase into focused Gradle modules enforces clean boundaries and fast JVM tests:

```
open-ambilight/
├── app/                   # Android TV UI (Compose for TV), SyncService, CaptureActivity, BootReceiver
├── core/
│   ├── model/             # Pure Kotlin immutable models: Light, Room, Placement, Profile, ColorRgb, FrameGrid
│   ├── capture/           # Android MediaProjection, VirtualDisplay, ImageReader, AudioRecord, DeviceProfile
│   ├── dsp/               # Pure JVM: 64x36 downsampler, letterbox cropper, ColorEngine, IIR Audio DSP, DRM FSM
│   ├── lights/            # LightAdapter/LightSession, CompositeRoomSession, DiscoveryManager, 8 protocol clients
│   ├── server/            # Embedded LAN HTTP server (:8787), mDNS advertiser, bundled companion HTML/JS
│   └── storage/           # Versioned JSON config store, crash-safe restore snapshot store, Keystore secret vault
```

### Dependency Rules
- `core:model` has **zero** dependencies (Kotlin stdlib only).
- `core:dsp` depends only on `core:model` and `kotlinx-coroutines` — **no Android SDK imports**, enabling fast deterministic JVM tests.
- `core:lights` depends on `core:model` (+ BouncyCastle `bctls` for Hue DTLS 1.2 PSK); packet encoders are pure JVM functions.
- `core:capture`, `core:server`, `core:storage` depend on `core:model` (+ Android/platform APIs).
- `app` wires all modules together via manual dependency container or Hilt.

---

## 3. Capture & Processing Pipeline Internals

### 3.1 Screen Capture (`core:capture`)
1. **Permission Trampoline (`CaptureActivity`):** Translucent activity excluded from recents; launches `MediaProjectionManager.createScreenCaptureIntent()` and passes the result token to `SyncService`.
2. **VirtualDisplay & ImageReader:**
   - Dedicated `HandlerThread("ScreenCapture")` handles `ImageReader.OnImageAvailableListener`.
   - `ImageReader.newInstance(captureW, captureH, PixelFormat.RGBA_8888, 2)` (max 2 images to avoid buffer queue lag).
   - **Device-Tier Pacing (`DeviceProfile`):** Inspects `Build.MANUFACTURER`, `Build.MODEL`, and `PackageManager` system features (`amazon.hardware.fire_tv`, `leanback`, Shield/Streamer) to set minimum frame interval: `33 ms` (~30 FPS) for high-tier devices, `50 ms` (~20 FPS) for sticks.
3. **Zero-Allocation Downsampling:**
   - Immediately samples the `ByteBuffer` directly into a pre-allocated `FloatArray(64 * 36 * 3)` inside a double-buffered `FrameGrid` (`64 × 36` pixels, `6,912` floats normalized `[0f, 1f]`).
   - Computes mean Rec. 709 luminance (`0.2126 R + 0.7152 G + 0.0722 B`) and tracks `lastNonBlackTimestampMs`.
   - Closes `Image` immediately in a `finally` block so SurfaceFlinger never stalls.

### 3.2 Color Engine (`core:dsp`)
1. **Letterbox & Pillarbox Cropping:**
   - Scans up to 9 rows (`25%`) from top/bottom and up to 16 columns (`25%`) from left/right.
   - Any edge row/column whose average luminance is `< 0.035` is marked as black bar.
   - **Hysteresis:** Requires `N` consecutive frames (e.g., 10 frames) to expand crop bounds and immediate snap-back when pixels exceed threshold, preventing jitter on dark scenes.
2. **Spatial Zone Sampling:**
   - Point lights `(x, y, z)` in `[-1, 1]` map to a weighted bounding box inside the cropped `64 × 36` grid.
   - Strip lights `[(x1, y1), (x2, y2)]` with `ledCount` (or zone count) interpolate `K` sample points along the segment (supporting edge/corner wrapping and `cw` direction).
3. **Color Shaping & Per-Light Calibration:**
   - **Saturation:** Scales chroma relative to Rec. 709 luminance.
   - **Brightness & Dark Floor:** Applies profile brightness gain (`[0.0, 1.5]`) and adds a warm dark floor so dark scenes remain subtly lit.
   - **Per-Light Calibration (QoL):** Applies each light's `brightnessMultiplier`, `gamma`, and `(rGain, gGain, bGain)` white-balance trim.
4. **Temporal EMA Smoothing:**
   - `alpha = 1.0 - exp(-dt / tau)` where `tau = 0.3 s` (Cinema/Video), `tau = 0.1 s` (Game), or custom profile `tau`.
5. **Photosensitivity Slew-Rate Limiter:**
   - Hard-caps per-frame luminance and channel change by `maxDelta = maxRate * dt` (`maxRate <= 3.0 / s`), ensuring full-range transitions never exceed the 3 Hz photosensitive flash threshold.

### 3.3 DRM / Protected Content State Machine (`core:dsp`)

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> BlackSuspected : "meanLuma < 0.012"
    BlackSuspected --> Normal : "meanLuma >= 0.012"
    BlackSuspected --> ProtectedActive : "blackDuration > 3.0 s"
    ProtectedActive --> Normal : "meanLuma >= 0.012 (2.5 s crossfade)"
```

When `ProtectedActive` is entered, `DrmFallbackEngine` crossfades over `2.5 s` into the selected fallback:
- `AMBIENT`: 60-second cosine wave across a curated warm/teal/violet palette.
- `HOLD_LAST`: Holds last non-black zone colors with an 8-second breathing modulation (`0.925 ± 0.075`).
- `DIM`: Fades smoothly to the dark floor.
- `AUTO_AUDIO`: Activates `AudioCapturePipeline` (if `AudioPlaybackCapture` produces non-silent frames) and routes audio-reactive colors until video pixels return.

### 3.4 Music / Audio DSP (`core:dsp` & `core:capture`)
- **Capture:** `AudioPlaybackCaptureConfiguration` matching `USAGE_MEDIA`, `USAGE_GAME`, `USAGE_UNKNOWN` at **48 kHz, mono, `ENCODING_PCM_16BIT`** (`bufferSize = max(minBuf, 7680)`).
- **3-Band IIR Crossover (Zero-FFT):**
  - Low-pass filter 1 (`alpha_bass = exp(-0.019635)`, ~150 Hz) extracts **Bass**.
  - Low-pass filter 2 (`alpha_mid = exp(-0.327249)`, ~2,500 Hz) separates **Mids** (`lp2 - lp1`) and **Highs** (`input - lp2`).
- **Beat & Energy Tracking:**
  - Adaptive RMS envelope with `1.45×` / `1.05×` onset thresholds and a **`334 ms` refractory period** (max ~3 beats/sec).
  - 5-second silence detector gently fades lights to idle floor when audio stops.
  - **Pulse** (beat-driven brightness + hue jump) and **Flow** (continuous energy-driven color drift), both routed through the 3 Hz slew-rate limiter.

---

## 4. Unified Multi-Backend Light Layer (`core:lights`)

### 4.1 Core Abstractions & Mixed-Brand Orchestration

```kotlin
interface LightSession {
    val sessionId: String
    val zone: ZoneLayout
    val targetHz: Int
    suspend fun snapshotState(): LightSnapshot
    fun submitFrame(colors: Map<String, ColorRgb>)
    suspend fun identifyLight(lightId: String)
    suspend fun restoreState(snapshot: LightSnapshot)
    suspend fun close()
}
```

- **`CompositeRoomSession` (QoL Mixed-Brand Coordinator):**  
  Wraps `List<LightSession>` for a room that may span multiple protocols (e.g., WLED + Hue + WiZ).
  - `submitFrame()` updates a `StateFlow` / `Channel(CONFLATED)` for each child session.
  - Each child session runs its **own independent pacing coroutine** on `Dispatchers.IO` at `min(activeCaptureHz, child.targetHz)`.
  - Result: A 10 Hz WiZ or Home Assistant adapter never blocks or throttles a 50 Hz WLED DDP or Hue DTLS stream.

### 4.2 Protocol Specifications

| Adapter | Discovery | Transport & Port | Rate | Wire / Framing Details |
|---|---|---|---|---|
| **Hue DTLS** | `NsdManager` (`_hue._tcp`) + optional `discovery.meethue.com` | DTLS 1.2 PSK over UDP `2100` (BouncyCastle `DTLSTransport`) | 50 Hz | `HueStream` v2 binary header + up to 20 channels/pkt; on stop, sends 50 hand-back fade frames (20 ms apart) before `PUT /entertainment_configuration/{id}` stop. |
| **Hue REST** | Same | HTTPS CLIP v2 `PUT` | ≤ 10 req/s | Fallback when Entertainment Area unavailable; skips updates with RGB delta `< 0.02`. |
| **WLED** | `NsdManager` (`_wled._tcp`) + manual IP | UDP DDP `4048` + HTTP `/json/info`, `/json/state` | 50 Hz | 10-byte DDP header; chunks payloads at `1,440` bytes (480 RGB LEDs/packet). |
| **LIFX** | UDP broadcast `255.255.255.255:56700` | LAN UDP `56700` (36-byte LIFX binary header) | 20 Hz | RGB→HSBK conversion; `SetColor` (102) for bulbs, `SetExtendedColorZones` (510) for 16-zone strips. |
| **Nanoleaf** | `NsdManager` / SSDP + pairing button | HTTP `16021` + ExtControl v2 UDP `60222` | 20 Hz | Enables `extControlVersion: "v2"`, streams per-panel-ID big-endian RGBW frames over UDP. |
| **WiZ** | UDP broadcast `38899` (`getPilot`) | UDP JSON `38899` (`setPilot`) | 10 Hz | Sends `r, g, b, dimming`; skips frames when max channel delta `< 0.02`. |
| **Govee** | Multicast `239.255.255.250:4001` (recv `4002`) | UDP JSON `4003` (`colorwc` + `brightness`) | 10 Hz | Requires LAN Control enabled; delta-thresholded updates. |
| **Yeelight** | SSDP `239.255.255.250:1982` + TCP `55443` | Reverse TCP Music Mode (`ServerSocket` on TV) | 10 Hz | TV opens ephemeral `ServerSocket`, sends `set_music` so bulb connects back, bypassing 60 cmd/min limit; streams `set_rgb` + `set_bright` with `"smooth"`. |
| **Home Assistant** | Companion Web App (URL + Bearer Token) | HTTP REST `/api/states` & `/api/services/light/turn_on` | 5–10 Hz | Computes RGB delta per entity, **sorts descending by delta**, dispatches top batch per tick to stay responsive. |
| **Preview** | Built-in | In-memory | 30 Hz | 5 virtual zones (`left`, `top-left`, `top`, `top-right`, `right`) feeding TV UI preview ring. |

### 4.3 Snapshot & Guaranteed Restore Lifecycle

```mermaid
sequenceDiagram
    participant User as User / TV OS
    participant Svc as SyncService
    participant Store as SnapshotStore
    participant Room as CompositeRoomSession
    participant Lights as Light Backends

    User->>Svc: Start Sync
    Svc->>Room: snapshotState()
    Room->>Lights: Query current power/color/brightness
    Lights-->>Room: Pre-sync states
    Room-->>Store: Persist snapshot to disk (crash recovery)
    Svc->>Room: Stream frames @ per-adapter Hz
    User->>Svc: Stop Sync OR SCREEN_OFF
    Svc->>Svc: Acquire WakeLock (20s) + WifiLock
    Svc->>Room: restoreState(snapshot)
    Room->>Lights: Hand-back / restore original state
    Svc->>Store: Clear active snapshot
    Svc->>Svc: Release locks & stopForeground
```

---

## 5. Threading, Coroutines & Android Lifecycle

### Dispatcher Separation
- **`HandlerThread("ScreenCapture")`:** Exclusively drains `ImageReader` and populates the double-buffered `64 × 36` `FloatArray`.
- **`Thread("AudioCapture", MAX_PRIORITY)`:** Reads blocking `AudioRecord.read()` buffers and updates atomic/lock-free IIR band energy state.
- **`Dispatchers.Default`:** Runs `ColorEngine` (crop, zone sample, EMA, 3 Hz slew limit, DRM state machine) at the active capture cadence.
- **`Dispatchers.IO`:** Dedicated per-adapter coroutine loops reading from `Channel.CONFLATED` so slow sockets never back-pressure capture or other adapters.
- **`Dispatchers.Main`:** Compose TV UI state collection, throttled to **15 Hz** for live ambient ring/HUD previews.

### Background Start & Permissions
- `SyncService` declares `foregroundServiceType="mediaProjection|connectedDevice|microphone"`.
- `BootReceiver` listens for `ACTION_BOOT_COMPLETED` when `startWithTv` is enabled.
- On Android 10+, background activity launches require `SYSTEM_ALERT_WINDOW` (`Settings.canDrawOverlays`); the UI explains this clearly before linking to system settings.
- Power users who configure `adb shell appops set <pkg> PROJECT_MEDIA allow` bypass the system dialog automatically because `MediaProjectionManager` grants the token without user interaction when `OP_PROJECT_MEDIA` is allowed.

---

## 6. Unified Companion & Local Control Server (`core:server`)

A single embedded HTTP server binds to the TV's local LAN IP on **port `8787`** and advertises `_open-ambilight._tcp` via `NsdManager` (and displays a QR code on the TV).

### Route Table

| Method & Path | Category | Purpose |
|---|---|---|
| `GET /` | Companion UI | Serves bundled single-file HTML/CSS/JS mobile web app (drag-and-drop room map, setup forms, backup UI). |
| `GET /api/placement` | Companion UI | Returns active room lights, coordinates `(x, y, z)`, strip segments, and calibration settings. |
| `POST /api/placement` | Companion UI | Updates coordinates, strip endpoints, edge/corner snaps, `cw` direction, and per-light calibration. |
| `POST /api/lights/identify` | Companion UI | Blinks a specific light (`lightId`) so the user can identify it physically while placing. |
| `POST /api/setup/ha` | Companion UI | Saves Home Assistant URL + Long-Lived Access Token and tests `/api/states`. |
| `POST /api/setup/manual` | Companion UI | Adds a light by brand + IP address. |
| `GET /api/status` | Local Control API | Returns sync state (`idle`/`screen`/`music`), active room, active profile, FPS, and DRM state. |
| `POST /api/sync/start` | Local Control API | Starts sync (with optional `mode` and `roomId`; requires granted/cached projection or `AUTO_AUDIO`). |
| `POST /api/sync/stop` | Local Control API | Stops sync and triggers light restoration. |
| `POST /api/profile` | Local Control API | Switches active tuning profile (`Cinema`, `Game`, etc.) or updates brightness. |
| `GET /api/config/backup` | Backup / Restore | Exports versioned JSON of rooms, placements, profiles, and calibration (excludes raw secrets by default unless opted in). |
| `POST /api/config/backup` | Backup / Restore | Validates and imports a configuration JSON bundle. |

### Security Boundaries
- Binds strictly to private LAN interfaces (rejects non-LAN/public routing).
- Local Control API mutations (`POST /api/sync/*`, `POST /api/profile`) can be gated by an optional user-configured pairing PIN/Bearer token (`X-Ambilight-Token`).

---

## 7. Persistence & State Schema (`core:storage`)

- **Configuration Store (`ambilight_config_v1.json`):** Written atomically (temp file + rename) via `Dispatchers.IO`. Stores:
  - `schemaVersion: Int`
  - `rooms: List<RoomConfig>` (each containing mixed-brand `PlacedLight` entries with `id`, `backendType`, `x, y, z`, optional strip `x2, y2`, `calibration`)
  - `profiles: List<SyncProfile>` (built-in + custom)
  - `preferences: AppPreferences` (`healthAccepted`, `startWithTv`, `drmFallback`, `apiEnabled`, `activeRoomId`, `activeProfileId`)
- **Crash-Safe Snapshot Store (`active_snapshot.json`):** Persists pre-sync light states while syncing; cleared only after `restoreState()` completes. On app startup, any leftover snapshot triggers a prompt or automatic restore.
- **Secret Vault (`EncryptedSharedPreferences` backed by Android Keystore):** Stores Hue `username` + `clientkey`, Home Assistant Bearer token, and Nanoleaf auth tokens.

---

## 8. TV UI Architecture (`app`)

- **Framework:** Jetpack Compose for TV (`androidx.tv:tv-material`), single-activity navigation (`MainActivity`) with a persistent compact left `NavigationRail`.
- **State Management:** Unidirectional Data Flow (`StateFlow<UiState>`) backed by `SyncStateHolder` and `ConfigRepository`.
- **15 Hz UI Telemetry Throttle:** `SyncService` publishes live zone colors and diagnostics (`fps`, `cropBounds`, `drmState`, `perAdapterStats`) into a conflated flow sampled at 15 Hz by the UI so Compose recomposition never competes with the 30–50 Hz light pipeline.
- **D-Pad Focus Graph:** Every interactive element uses explicit focus modifiers (`focusProperties`, `focusRequester`) to prevent focus loss when lists update during live discovery scans.

---

## 9. Testing & Verification Strategy

1. **Pure JVM Unit Tests (`core:dsp`, `core:lights`):**
   - `DownsamplerTest`: verifies `RGBA_8888` stride/padding handling into `64 × 36` floats and Rec. 709 luma accuracy.
   - `LetterboxCropperTest`: tests 21:9 cinema bars, 4:3 pillarboxes, and hysteresis on dark frames.
   - `SlewLimiterTest`: asserts luminance/channel transitions never exceed `3.0 / s` under step-function white/black flashes.
   - `DrmStateMachineTest`: verifies `3.0 s` black threshold, `2.5 s` crossfade, and recovery on non-black frames.
   - `AudioDspTest`: feeds synthetic 60 Hz, 1 kHz, and 8 kHz sine waves to verify 3-band IIR separation and `334 ms` beat refractory cap.
   - `ProtocolEncoderTest`: asserts exact byte layouts for `HueStream` v2, WLED DDP chunking (`<= 1440 B`), LIFX HSBK, Nanoleaf UDP, and HA delta-priority sorting.
2. **Local Integration Tests (`core:lights`, `core:server`):**
   - Spin up local `DatagramSocket` / `ServerSocket` / mock HTTP servers on `127.0.0.1` to verify `CompositeRoomSession` mixed-Hz pacing, Yeelight reverse TCP Music Mode handshake, snapshot/restore round-trips, and `:8787` API validation.
3. **On-Device Benchmark Checklist:**
   - Measure capture-to-UDP latency, GC allocation rate (Android Studio Profiler), CPU %, and `SCREEN_OFF` restore reliability on **NVIDIA Shield TV**, **Chromecast with Google TV (HD/4K)**, and **Amazon Fire TV Stick**.
