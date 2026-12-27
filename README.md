# OptiStream v2.4.3 (OVDS v2 Hyper)

**OptiStream v2.4.3** is an open-source optical/visual data and audio transmission system (**OVDS v2 Hyper**) designed to beam files and real-time audio from standard LCD displays to smartphone cameras — with optional screen-to-screen Two-Way ACK acceleration — with no Wi-Fi, Bluetooth, cellular, or cables required.

On a standard laptop LCD paired with an Android CameraX receiver, OptiStream achieves a real-world baseline of **~15 KB/s** (and up to **47–70 KB/s** gross dual-pane throughput at 10–15 Hz/pane under ideal optical conditions), with strong forward error correction, optical distortion resilience, crash-safe resume, and thermal/optical stability for long streams.

> **Open-Source Release (v2.4.3):** Open-sourced by **Brant von Goble** under the MIT License so others can inspect, test, fork, and build on the full protocol specification, Python reference codec & optical simulator, desktop Go/Web sender, and Android CameraX receiver/sender.

---

## Release Highlights (v2.0 → v2.4.3)

- **OVDS v2 Hyper Core:** Dual-pane staggered ping-pong optical physical layer (`BW-96`, `YUV-96`, `YUV-128`, `BW-128`), two-stage Reed-Solomon inner FEC, `(12,6)` border tags, 4-corner finder tracking, and projective homography decoding.
- **v2.2 — Mode 2 Safe File Transfer:** **GF(256) Random Linear Network Coding (RLNC)** over 32-block generations, deterministic SplitMix32 coefficients, per-generation CRC-32 + full-file SHA-256 verification, and persistent **`OV2P` disk checkpoint resume** across interruptions or app restarts.
- **v2.3 — Mode 3 Safe Audio (Never-Skip Streaming):** Systematic **`(4,4)` GF(256) Cauchy MDS**, cross-pane time-diversity interleaving, **8.0 s rolling repair carousel** at 1.0× pacing, **8.0 s pre-roll + 400 ms soft-stall** on Android, and gapless **Auto-Save WAV** recording.
- **v2.4 — Two-Way ACK-Accelerated File Transfer:** Dedicated **2-Way** tab enabling screen-to-screen back-channel ACKs via **`ACK-48`** optical panes protected by **`RS(130,98)`** (up to 16 byte errors), orientation & front-camera mirror resilience, and deficit-targeted RLNC scheduling (`SafeFileAckScheduler` / `SafeFileAckResponder`).
- **v2.4.1 — Long-Stream Thermal & Optical Stability:** Continuous focus lock (`AF LOCKED`), persistent ROI tracking, **Cool Mode** (OLED-black UI to minimize display heat and battery draw), and screen wake lock.
- **v2.4.2 — Cool Mode OLED Alignment Guide:** Minimal-power directional reticle overlay (`CoolAlignmentView` + `CoolAlignmentTracker`) with gentle haptic nudges to keep the phone aligned while in Cool Mode.
- **v2.4.3 — Clean End-of-Stream Drain & Complete WAVs:**
  - **Windows Sender:** 8.5-second post-track **EOS flush tail** in Safe Audio mode (`Finishing stream (EOS tail Xs)...`) so the final 8 seconds of carousel repairs finish cleanly before stopping or looping, and **Loop** defaults to unchecked so a single song does not accidentally start a short second recording.
  - **Android Receiver:** Clean **`EOS_DONE`** drain that plays every remaining buffered chunk to the final frame without stalling or padding trailing silence; full-buffer WAV drain on finish, loop, reset, pause, or manual **Save WAV**; and active scan wake lock (including in Cool Mode) to prevent mid-song screen-timeout cutoffs.

---

## Transmission Modes

| Mode | ID | Purpose | Key Architecture |
| --- | --- | --- | --- |
| **Legacy LT File** | `0` | Fast file transfer | Systematic source blocks + Luby Transform (LT) fountain rateless repair |
| **Legacy Audio** | `1` | Real-time audio stream | IMA-ADPCM (`AM 6 kHz`, `CLEAR 11.025 kHz`, `FM 22.05 kHz`) + `(4,2)` MDS + 2.5 s carousel |
| **Safe Transmit File** | `2` | High-reliability, resumable file transfer | **GF(256) RLNC** over 32-block generations, per-gen CRC-32 + full SHA-256, **`OV2P` checkpoint resume**, optional **v2.4 Two-Way `ACK-48`** acceleration |
| **Safe Audio (Never-Skip)** | `3` | Click-free, skip-free audio streaming | **`(4,4)` Cauchy MDS** over GF(256), time-diversity interleaving, **8.0 s carousel + 8.5 s EOS flush tail**, **8.0 s pre-roll**, clean **`EOS_DONE` drain**, and **full-buffer Auto-Save WAV** |

---

## Repository Layout

```text
optistream-v2.4.3-opensource/
├── PROTOCOL_V2.md          # Complete OVDS v2 Hyper protocol specification (Sections 1–15)
├── LICENSE                 # MIT License
├── README.md               # This file
├── reference/              # Python reference codecs, optical simulator & JSON test vectors
│   ├── ovds2.py            # Core framing, profiles, Reed-Solomon, LT fountain
│   ├── adpcm2.py           # IMA-ADPCM audio codec & (4,2) legacy MDS
│   ├── safe_file2.py       # Mode 2 GF(256) RLNC encoder/decoder & OV2P checkpoints
│   ├── safe_audio2.py      # Mode 3 (4,4) Cauchy MDS & rolling repair carousel
│   ├── two_way_ack2.py     # v2.4 ACK-48 RS(130,98) optical back-channel & scheduler
│   ├── vision2.py          # Optical renderer, YUV420 pipeline, finder & homography decoder
│   ├── test_*.py           # Stress, Safe File, Safe Audio, and Two-Way verification suites
│   ├── test_vectors_*.json # Cross-language bit-exact test vectors (Python / Go / JS / Kotlin)
│   └── requirements.txt    # numpy, pillow
├── windows/                # Desktop sender (Go HTTP server + embedded Web UI)
│   ├── main.go             # Single-binary Go server + optional CLI video export
│   ├── go.mod
│   ├── ovds2/              # Bit-exact Go implementation + unit/vector tests
│   ├── web/                # Browser Canvas UI, JS codecs, WebCam ACK vision & vector tests
│   ├── cmd/                # Go-to-Python optical crosscheck frame generators
│   └── crosscheck_decode_*.py
└── android/                # Android CameraX receiver & optical sender (Kotlin / Gradle)
    ├── build.gradle.kts
    ├── settings.gradle.kts
    ├── gradle.properties
    └── app/
        ├── build.gradle.kts
        └── src/
            ├── main/       # CameraX scanner, AF/ROI/Cool alignment, codecs, audio/WAV, 2-Way UI
            └── test/       # JUnit 4 cross-language vector, audio, alignment & 2-Way tests
```

---

## Quick Start: Build & Test

All four language implementations (**Python**, **Go**, **JavaScript**, and **Kotlin**) are verified bit-for-bit against the shared JSON test vectors in `reference/`.

### 1. Python Reference Implementation

Requires Python 3.10+ with `numpy` and `pillow`:

```bash
cd reference
pip install -r requirements.txt

python3 test_safe_file2.py
python3 test_safe_audio2.py
python3 test_two_way2.py
python3 test_stress2.py
```

### 2. Desktop Sender (Go + Web UI)

Requires Go 1.22+ and Node.js 18+ (for JS vector & smoke tests):

```bash
cd windows

# Run Go unit & cross-language vector tests
go test -count=1 ./...

# Verify JavaScript codec & Two-Way ACK vision against shared JSON test vectors
node web/verify_vectors_v2.js
node web/smoke_sha256_safe.js

# Run locally (Windows / macOS / Linux)
go run .

# Cross-compile standalone Windows amd64 executable
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 go build -ldflags="-s -w" -o release/optistream-v2-windows.exe .
```

Optional Go-to-Python optical crosscheck (generates 1080p dual-pane PNGs from Go and decodes them with `reference/vision2.py`):

```bash
cd windows
go run ./cmd/crosscheck/ && python3 crosscheck_decode_v2.py
go run ./cmd/crosscheck_safe/ && python3 crosscheck_decode_safe_v2.py
```

### 3. Android App (Kotlin / Gradle)

Requires JDK 17 and the Android SDK (API 34, `ANDROID_HOME` set or `android/local.properties` with `sdk.dir=...`). Open `android/` in **Android Studio** or build from the command line with Gradle 8.7+ (or generate a Gradle wrapper via `gradle wrapper --gradle-version 8.7`):

```bash
cd android

# Run JVM unit & cross-language vector tests (no keystore required)
./gradlew testDebugUnitTest    # or: gradle testDebugUnitTest

# Build debug APK (no keystore required)
./gradlew assembleDebug        # or: gradle assembleDebug
```

#### Configuring Release Signing (Optional)

No private signing keys or passwords are included in this repository. To build a signed release APK with your own keystore, supply the following environment variables (or equivalent entries in `~/.gradle/gradle.properties`):

```bash
export OPTISTREAM_KEYSTORE_PATH="/path/to/your-release.jks"
export OPTISTREAM_KEYSTORE_PASSWORD="your-store-password"
export OPTISTREAM_KEY_ALIAS="your-key-alias"
export OPTISTREAM_KEY_PASSWORD="your-key-password"

./gradlew assembleRelease      # or: gradle assembleRelease
```

If those variables are not set, `assembleDebug` and `testDebugUnitTest` work out of the box without any keystore.

---

## Contributing

Issues, forks, and pull requests are welcome. Licensed under the [MIT License](LICENSE).
