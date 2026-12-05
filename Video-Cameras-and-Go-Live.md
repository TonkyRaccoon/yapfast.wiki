# Video, Cameras & Go Live

Yap Energy supports 1-on-1 DM/group video calls, voice channel camera feeds, hardware-accelerated Go Live screen/application sharing, and multi-stream watching — all protected by **DAVE End-to-End Encryption**.

---

## Camera Video (`VideoCapture`)

* **Capture backends**:
  * **Windows**: DirectShow camera capture (`crates/yapfast-core`).
  * **Linux**: V4L2 camera capture (`/dev/video*`).
* **List detected cameras**: Run `yapfast --audio-devices` to enumerate all visible cameras alongside audio devices.
* **Orientation awareness**: Applies mobile sender RTP video orientation headers cleanly before rendering.

---

## Go Live Architecture (`yapfast --stream-worker`)

Screen capture, audio loopback mixing, video encoding/decoding, and Go Live networking run out-of-process in dedicated **`yapfast --stream-worker`** processes communicating via memory-mapped shared triple-buffered frames (`mmap`):

```mermaid
flowchart LR
    SRC["Screen / Window / App Audio"] --> WORKER["yapfast --stream-worker"]
    WORKER -->|"libyuv I420 Scale + Crop"| ENC["NVENC / AMF / VA-API / x264"]
    ENC -->|"RTP + Extensions (twcc, playout, stream-id=100) + DAVE"| DISCORD["Discord Stream Server"]
    WORKER -->|"mmap RGBA triple-buffer (720p30 cap unless Enhanced)"| UI["Main Window Preview"]
```

### Sharing Capabilities
* **Video Sources**: Pick any monitor, application window, or camera directly from the share menu.
* **Resolutions & Frame Rates**: `480p`, `720p`, `1080p`, `1440p`, or `Source` (up to **4K**) at **15**, **30**, or **60 fps** (saved per choice in `devices.json`; never upscales past native monitor height).
* **Smart Resource Pacing**:
  * Preview defaults to `720p @ 30 fps` (or lifts up to stream native via **Settings → Advanced → Enhanced live preview quality**).
  * Automatically pauses local preview generation when the tile scrolls out of view or the Yap Energy window is unfocused ("Your stream is still running!" / Discord `pauseSelfStreamPreviewWhenUnfocused` behavior).
  * Uploads Go Live still thumbnails (`512×288` JPEG quality 92) on connect and every 5 minutes (`POST /streams/{key}/preview`).

---

## Hardware & Software Encoders

| Setting | Windows | Linux | Behavior |
| --- | --- | --- | --- |
| **Encode streams with the GPU** (default ON) | **NVIDIA NVENC**, **AMD AMF** (`native/hwenc.c`) | **VA-API** (AMD & Intel) | Falls back cleanly to **x264** if hardware init fails or GPU lacks an encoder (e.g. Intel iGPUs on Windows currently use x264) |
| **Higher quality** checkbox | Available for both GPU & x264 | Available for both GPU & x264 | Selects x264 `faster` (vs. `superfast` default) or higher quality hardware preset |

* **Why x264 over OpenH264**: x264 encodes in Discord's Main profile (`4d0033`) with zero-latency tuning, 4-thread slices, adaptive quantization disabled, and a tight `0.5 s` VBV buffer so keyframes never spike router queues or hit Discord's `3.5 Mbit/s` (≤720p) / `9 Mbit/s` (>720p) limits.

### Congestion Control & NACK Recovery
* Starts at `2.5 Mbit/s` (or lower if resolution cap is lower) and ramps `+8%` per clean receiver report (`<= 2%` loss and RTT within `25 ms` of baseline) up to server REMB / cap, backed off dynamically on router bufferbloat (`> 60 ms` RTT delta for 2 reports or `> 10%` loss).
* Keeps the last **2048 RTP packets** (≤ 2 s) for **RFC 4588 RTX** NACK retransmission with pacing (`rtp::Resends`), avoiding uplink flooding.

---

## Screen Share Audio Capture

Configure audio per Go Live session (and update live without restarting video):

| Option | Windows | Linux | Notes |
| --- | --- | --- | --- |
| **No audio** | Silent | Silent | Releases capture cleanly immediately |
| **All applications** | WASAPI Process Loopback (Win 10 2004+), excluding Yap Energy's own process tree | PipeWire/PulseAudio per-app monitors (`pa_stream_set_monitor_stream`), excluding Yap Energy & other Discord clients (Discord, Vesktop, Equibop, WebCord, Legcord, ArmCord) | Echo-free system audio mixed every 20 ms & Opus-encoded at 64 kbit/s |
| **Specific application** (Windows) | Captures selected window's **process + child process tree** (`include process-tree` WASAPI mode) | Uses All applications / No audio | Remembers program executable name (e.g., `game.exe`) across restarts; shows *Unavailable application* if closed mid-stream |

---

## Watching Streams (Multi-Stream)

* Watch **multiple concurrent Go Live streams** simultaneously inside a voice call (clicking a friend's `LIVE` badge in another channel offers to join that channel first).
* **Supported Codecs**: **AV1** (`dav1d` — ~0.07 core for 1080p30), **H265 / HEVC** (`vendor/ffmpeg-src` with x86-64 assembly on Windows & Linux x86-64), **H264** (`libwebrtc` FFmpeg decoder), and **VP8** (`libvpx`).
* Frames are decoded and scaled directly in the worker before writing RGBA to shared memory (`Frames::want`), keeping window CPU usage low.
* Dedicated **stream audio playout** (`stream_audio::Player`, 60–100 ms jitter buffer, max 200 ms ceiling, Opus FEC/PLC concealment, respects deafen).
