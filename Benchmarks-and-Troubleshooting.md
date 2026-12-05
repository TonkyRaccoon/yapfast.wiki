# Benchmarks & Troubleshooting

---

## Performance & Memory Benchmarks

### Comparison vs. Electron Clients (Vesktop)
Measured on Arch Linux (30 s sample windows, idle Discord session with ~20 servers, 1744×1050 window):

| Workload | Yap Energy / Yapfast | Vesktop (Electron) | Notes |
| --- | --- | --- | --- |
| **Idle Private RAM** (`tiny-skia` software) | **30 MB** | 724 MB | **24× reduction** |
| **Idle Private RAM** (`wgpu` GPU) | **268 MB** | 724 MB | **2.7× reduction** |
| **Voice Call RAM** (`tiny-skia`) | **138 MB** | 946 MB | **6.9× reduction** |
| **Idle CPU** | **0.0%** | 0.9% | Zero polling timers at rest |
| **Voice Call CPU** | **2.2%** | 3.5% | Native WebRTC AEC3 + DeepFilterNet + Opus |
| **Go Live Watch CPU (1080p30)** | **~0.07 core** (AV1 `dav1d`) / **~0.10 core** (HEVC x86-64 asm) | Higher browser decode overhead | Scales before RGBA conversion |
| **Cold Startup** | **0.22 s** | 8 s | **36× faster** to interactive chat |

### Internal Engineering Targets (`docs/measurements/README.md`)
* **Idle client ceiling**: `< 250 MiB`
* **10-person active voice call ceiling**: `< 400 MiB`
* **Measure your own local build on Linux**:
  ```sh
  # Build dedicated measure binary
  nix develop path:./nix --command cargo build --locked --profile measure
  # Launch (or use scripts/ui-session which writes .local/ui-session/yapfast.pid), wait >=15s idle:
  scripts/measure-process <PID> --seconds 30
  ```
  Outputs JSON covering mean/peak RSS, mean PSS, CPU usage relative to one core, and GPU engine counters (where exposed via `/proc/<PID>/fdinfo`).

---

## Diagnostic Logging (`YAPFAST_LOG`)

> [!IMPORTANT]
> Yap Energy **ignores `RUST_LOG`** on purpose. Third-party library debug output can accidentally print OAuth/Discord tokens or chat message contents.

Enable safe, event-classified debug logs with **`YAPFAST_LOG`**:
```sh
# All Yap Energy debug logs
YAPFAST_LOG=debug yapfast

# Targeted subsystem debugging
YAPFAST_LOG=yapfast_discord::voice_presence,yapfast_core::audio_io yapfast
```
* **Where logs go on Windows**: When launched without a console (double-clicked from Explorer or Start Menu), logs automatically save to:
  `%LOCALAPPDATA%\Yapfast\Yapfast\data\yapfast.log`
* **What debug voice/Go Live logs show**: Every `5 s` while sharing or watching a stream, debug logs output `stream sent` / `stream received` metrics (`round_trip_ms`, `target_kbps`, `sending_kbps`, `received_kbps`, packet loss out of 256, `send_buffer_drops` on Windows WSAENOBUFS 10055, and NACK recoveries) without logging encryption keys or typed messages.

---

## Common Issues & Fixes

### 1. Window Crashes or Shows Artifacts on GPU
* Launch temporarily with software rendering:
  ```sh
  yapfast --renderer software
  ```
* If `wgpu` fails during startup initialization, Yap Energy automatically restarts itself using `tiny-skia` (`YAPFAST_GPU_FALLBACK_REASON`). You can toggle the default permanently in **Settings → Advanced**.

### 2. Microphone Doesn't Pick Up Audio or Sounds Cut Off on Windows
* Run `yapfast --audio-devices` (`.\yapfast.exe --audio-devices | Out-Host` in PowerShell) to inspect exact detected endpoints.
* Toggle **Default** (`eConsole`) vs. **Default Communication** (`eCommunications`) or pick your explicit microphone device under **Settings → Voice & Video**.
* Keep **Windows Microphone Effects** enabled (on by default) unless troubleshooting an exotic virtual audio driver.
* Test in-app with the **Mic Test** loopback meter to adjust Voice Activity dB sensitivity vs. DeepFilterNet 3 suppression strength.

### 3. Linux Audio Priority Error (`YAPFAST_VOICE_NO_PRIORITY`)
* If your compositor, container, or sandbox forbids PipeWire/PulseAudio priority elevation:
  ```sh
  YAPFAST_VOICE_NO_PRIORITY=1 yapfast
  ```

### 4. Broken or Too-Heavy Custom Theme
* Press **`Ctrl+Shift+T`** immediately in-app to bypass custom styling for the active session, or launch with:
  ```sh
  yapfast --default-theme
  ```
* Set Performance Mode to **Balanced** or **Light**, enable **Reduce motion**, or turn off **Draw text glow** in **Settings → Appearance** for minimal GPU/CPU load on software rendering.

### 5. Blocked Regions / ISP Throttling on Discord
* Configure an **`http://`**, **`socks5://`**, or **`socks5h://`** proxy under **Settings → Advanced → Network** (applies to HTTPS API calls, WebSocket gateway connections, AND the local `127.0.0.1` hCaptcha challenge relay).
* Configure pre-call UDP probe packets (Discord-Drover-style hex packets & delay) in the same Network section if UDP voice handshakes are blocked.

### 6. Opening `discord://` Links
* If `discord://` links still open another app or you want to revert after uninstalling portable builds:
  ```sh
  yapfast --release-discord-links
  ```
