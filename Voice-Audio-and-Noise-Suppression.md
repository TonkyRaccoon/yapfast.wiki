# Voice, Audio & Noise Suppression

Yap Energy implements a native low-latency voice engine over UDP/RTP, Opus (`libopus`), and **DAVE End-to-End Encryption** (`davey`), with a dedicated OS-native audio backend (`audio_io.rs`) and WebRTC/deep-learning microphone DSP pipeline.

---

## Audio Backends & Device Routing

### Windows (WASAPI)
* Uses Windows **WASAPI** (`crates/yapfast-core/src/audio_io/wasapi.rs`) with distinct roles:
  * **`Default - ...`** (`eConsole` / `DEFAULT`): Follows Windows' default communication/multimedia console device dynamically.
  * **`Default Communication - ...`** (`eCommunications` / `default-comm` / `NAMED_COMM`): Tracks Windows' Communications default independently.
  * **Named device IDs**: Selects specific hardware capture/playback endpoints directly.
* **Audio Category & Initialization**: Capture streams open with `AudioCategory_Communications` (with raw fallback and zero-duration `Initialize` retry if a driver rejects buffered sizing), avoiding silent capture failures on Bluetooth headsets, USB DACs, or Windows Voice Effects endpoints.
* **Windows Microphone Effects (`windows_microphone_effects`)**: Enabled (`true`) by default in Settings → Voice & Video so Windows APO / driver effects and AEC routing stay active reliably; disabling it reopens capture in raw mode if desired.
* **Low-latency playback**: Starts WASAPI render streams cleanly on initial buffered frames and hints MMCSS + `timeBeginPeriod(1)` during active calls.

### Linux (PipeWire / PulseAudio)
* Native PulseAudio async API (`libpulse`, compatible with PipeWire's `pipewire-pulse`).
* **Real-time scheduling hint**: Requests low-latency client priority by default (disable with `YAPFAST_VOICE_NO_PRIORITY=1` if a system policy rejects it).

---

## Microphone DSP Pipeline

Every microphone capture frame is processed at **48 kHz mono** in **10 ms (480-sample)** blocks before being packetized into **20 ms** Opus frames:

```mermaid
flowchart LR
    MIC["Mic Capture (WASAPI / Pulse)"] --> CLICK["Declicker (Impulse Removal)"]
    CLICK --> AEC["WebRTC AEC3 (10 ms Render Reference + Stream Delay)"]
    AEC --> AGC["WebRTC AGC2 (Adaptive Gain Control)"]
    AGC --> WPE["WPE Dereverb (Optional Room Echo Removal)"]
    WPE --> DNS["Denoiser: DeepFilterNet 3 / RNNoise / Off"]
    DNS --> GATE["Voice Activity Gate + Hold / Push-to-Talk"]
    GATE --> OPUS["libopus (DTX / FEC / Configured Bitrate)"]
```

### Stage Breakdown
1. **Declicker**: Removes sudden hardware/ADC electrical clicks and pops without dulling transients.
2. **Echo Cancellation (`AEC3`)**:
   * Runs WebRTC AEC3 driven by **10 ms playback chunks** fed from `Output` (`Processing::played`), synchronized with exact output ring padding (`set_stream_delay_ms`) per capture block.
   * Ensures speakers never feed back into your microphone even on open laptop speakers.
3. **Automatic Gain Control (`AGC2`)**:
   * Runs **before** dereverb and denoising (`discord_audio.rs`), normalizing quiet microphones cleanly into the sweet spot of neural denoisers without boosting background hiss afterward.
4. **Room Dereverberation (`Remove room echo`)**:
   * Weighted Prediction Error (**WPE**) dereverb filter reduces boxy/bathroom room reflections independently of background noise suppression.
5. **Noise Suppression (`DeepFilterNet 3` / `RNNoise` / `Off`)**:
   * **DeepFilterNet 3**: High-quality neural speech enhancement with configurable suppression strength and post-filter; cleanly passes quiet speech (`SPEECH_SNR` threshold `2.0 dB`, `NOISE_ONLY` floor `-14.0 dB`) without chopping word beginnings.
   * **RNNoise**: Ultra-lightweight recurrent denoiser for lower CPU budgets.
   * **Off**: Bypasses denoising while preserving optional Echo Cancellation / AGC / Voice Gate (or toggle **Voice Modules → Raw** to send unprocessed audio).
6. **Voice Gate & Hold / Push-to-Talk**:
   * Configurable dB sensitivity slider (**Voice Activity**) or dedicated **Push-to-Talk** with configurable release delay (`0–2000 ms`).
   * **Clean gate-close drain**: When closing the voice gate or stopping capture, pending whole 20 ms Opus frames in the buffer finish cleanly without clipping words, while dropping stale partial residue on teardown.
   * **Input Leveler**: Prevents digital hard-clipping before encoding.

---

## Voice Modules (Power-User Mic Options)

Under **Settings → Voice & Video**, **Voice Modules** expose studio/music and high-dynamic-range modes:
* **Raw Input Mode**: Bypasses client-side AGC/denoising/echo processing for external interfaces, DAWs, or clean music playback.
* **Stereo Transmission**: Encodes stereo audio instead of downmixing to mono.
* **Custom Opus Bitrate & Boost**: Adjust target bitrate and clean pre-Opus boost, paired with automatic **Mic Test** loopback monitoring (with automatic fallback + transient retries if a device is busy).

---

## Call Features, Per-User Mixing & Soundboard

* **DAVE End-to-End Encryption (`davey`)**: Full Discord Audio & Video Encryption (MLS key exchange, commit/welcome handling, verified epoch transitions) across voice channels, DM calls, and Go Live streams.
* **Per-User Volume Curve**: Slider `0%–200%` follows Discord's `(slider / 100)^2.8` perceptual curve; stored per remote user in `devices.json`.
* **Call Timers & Who's Talking**: Live voice channel cards show joined participants, speaking rings, mute/deafen icons, server mutes/deafens, and call elapsed timers.
* **Drag-and-Drop Moving**: Drag users or right-click to move them across server voice channels (with Discord permission checks).
* **Soundboard & Entrance Sounds**: Trigger guild/default soundboard clips directly in voice calls and manage personalized entrance sounds.
* **Connection Details & Ping Graph**: Click the voice connection status bar to inspect RTC region RTT, live packet loss, and ping history.
* **RTC Region & Voice Server Move Grace**: Probes RTC regions by RTT and gracefully bridges voice server handoffs (`5 s` grace).

---

## Troubleshooting Microphone & Noise Reduction

1. **List available hardware devices** without opening a window:
   ```sh
   yapfast --audio-devices
   ```
   *(On Windows PowerShell: `.\yapfast.exe --audio-devices | Out-Host`.)*
2. **Default vs. Default Communication device on Windows**: If games go to headphones and Discord calls go to a headset, check whether Settings → Voice & Video selects `Default` (`eConsole`) or `Default Communication` (`eCommunications`).
3. **Robotic / chopped quiet speech with DeepFilterNet**: Lower DeepFilterNet strength slightly or verify **Windows Microphone Effects** (`windows_microphone_effects`) matches your driver APO behavior.
4. **Linux real-time priority warning**: Launch with `YAPFAST_VOICE_NO_PRIORITY=1 yapfast` if your desktop rejects PulseAudio/RT priority elevation.
5. **Debug voice & connection logs**:
   ```sh
   YAPFAST_LOG=debug yapfast
   ```
   *(Yap Energy intentionally ignores `RUST_LOG` so dependency libraries cannot log tokens or chat text.)*
