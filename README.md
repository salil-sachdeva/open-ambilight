# open-ambilight

**Open-source, zero-telemetry ambient light sync for Android TV, Google TV, and Fire TV.**

`open-ambilight` turns existing smart lights on your home Wi-Fi into a low-latency, responsive extension of your TV screen or music—running directly on your TV or streaming stick using standard Android APIs (`MediaProjection` and `AudioPlaybackCapture`).

**No HDMI capture box. No root. No cloud account. No subscription.**

---

## Key Features & Quality-of-Life Upgrades

- **On-Device Screen Sync:** Captures the TV display via `MediaProjection` into a fast `64 × 36` RGB float grid with zero per-frame heap allocations, dynamic letterbox/pillarbox black-bar cropping, `Video` / `Game` smoothing modes, and a mandatory `<= 3 Hz` photosensitivity slew-rate limiter.
- **Music Sync (Zero-FFT):** Captures internal TV audio via `AudioPlaybackCapture` (48 kHz PCM) with a lightweight 3-band IIR crossover (`<150 Hz` bass, `150–2500 Hz` mids, `>2500 Hz` highs), adaptive RMS + beat onset detection, and `Pulse` / `Flow` styles.
- **Smart DRM Handling:** Automatically detects sustained black frames from Widevine/`FLAG_SECURE` apps (Netflix, Prime Video, Disney+) and crossfades into `Ambient Glow`, `Hold Last Colors`, `Dim`, or **`Auto-Switch to Audio Sync`**.
- **Mixed-Brand Unified Rooms:** Combine lights from different ecosystems (e.g., a WLED TV strip + Philips Hue floor lamps + a WiZ bias bulb) in a single room, each paced independently at its native refresh rate, with per-light brightness, gamma, and white-balance calibration.
- **Guaranteed State Restore:** Snapshots every light's power, brightness, and color before syncing and restores them cleanly on stop, room switch, or TV sleep (`SCREEN_OFF`), with crash-recovery persistence.
- **Unified Phone Companion & Local Control API (`:8787`):** Single-port mobile web app (via QR code / mDNS) for drag-and-drop placement, "Blink to Identify", Home Assistant setup, JSON backup/restore, and LAN HTTP endpoints for Home Assistant automations.

---

## Supported Light Ecosystems

| System | Transport | Target Rate | Notes |
|---|---|---|---|
| **Philips Hue (Entertainment)** | DTLS 1.2 PSK (UDP `2100`) | **50 Hz** | Native 3D Entertainment Areas + 50-frame smooth hand-back on stop |
| **Philips Hue (REST fallback)** | HTTPS CLIP v2 | ≤ 10 req/s | Fallback when Entertainment Area is unavailable |
| **WLED** | UDP DDP (`4048`) | **50 Hz** | Zone interpolation + chunked DDP (`<= 480` RGB LEDs/packet) |
| **LIFX** | LAN UDP (`56700`) | **20 Hz** | Single bulbs and 16-zone multizone strips |
| **Nanoleaf** | OpenAPI (`16021`) + ExtControl v2 UDP (`60222`) | **20 Hz** | Per-panel ID streaming |
| **WiZ** | UDP JSON (`38899`) | **10 Hz** | Delta-thresholded `setPilot` updates |
| **Govee** | Multicast/UDP JSON (`4001`–`4003`) | **10 Hz** | LAN Control mode |
| **Yeelight** | SSDP + Reverse TCP Music Mode | **10 Hz** | Bypasses 60 cmd/min limit via local `ServerSocket` |
| **Home Assistant** | REST API (Bearer token) | 5–10 Hz | Largest-RGB-delta-first prioritization per tick |
| **Preview Room** | In-memory virtual 5-light room | **30 Hz** | Hardware-free testing and UI demo |

---

## Project Documentation

- **[PRD.md](./PRD.md)** — Full product requirements, 10-foot Compose for TV UX spec, QoL improvements, and phased roadmap.
- **[architecture.md](./architecture.md)** — Modular Kotlin/Gradle architecture (`core:model`, `core:capture`, `core:dsp`, `core:lights`, `core:server`, `core:storage`, `app`), pipeline internals, protocol framing, and verification strategy.

---

## Status & Roadmap

`open-ambilight` is currently at the **specification and architecture** stage:
- **Phase 1:** Core `MediaProjection` + `64 × 36` sampler, letterbox cropper, 3 Hz slew limiter, DRM fallback, Hue DTLS + WLED DDP + Preview, and Compose for TV Home/Placement/Tuning UI.
- **Phase 2:** Remaining 6 light protocols, `AudioPlaybackCapture` 3-band IIR Music Sync, `CompositeRoomSession` mixed-brand rooms, and unified `:8787` Companion Web App.
- **Phase 3:** Per-light calibration, `Auto-Switch to Audio` DRM fallback, Local Control API, TV calibration pattern, Diagnostics HUD, and JSON backup/restore.

---

## License

Licensed under the [MIT License](./LICENSE).
