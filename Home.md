# Yap Energy Wiki

**Yap Energy** is a lightweight, native desktop chat and voice client built in Rust (`TonkyRaccoon/yapfast`, forked from [Yapfast](https://github.com/yapfast/yapfast)) using the [`iced`](https://iced.rs) GUI toolkit and WebRTC.

Instead of bundling Chromium/Electron like standard Discord desktop clients or Vesktop, Yap Energy compiles to a native binary with low idle memory usage, near-instant startup, privacy-first attachment handling, full Discord and optional Matrix compatibility, hardware-accelerated screen sharing, and an integrated Rust/C audio DSP pipeline.

---

## Quick Highlights (vs. Vesktop)

Measured on Arch Linux with an idle Discord account (~20 servers, 1744×1050 window, 30 s averages):

| Metric | Yap Energy / Yapfast | Vesktop (Electron) | Advantage |
| --- | --- | --- | --- |
| **Idle Private RAM** | **30 MB** (CPU renderer) / **268 MB** (GPU default) | 724 MB | **24×** (CPU) / **2.7×** (GPU) less |
| **Voice Call RAM** | **138 MB** (CPU renderer) | 946 MB | **6.9×** less |
| **Idle CPU** | **0.0%** | 0.9% | Minimal wakeups |
| **Voice Call CPU** | **2.2%** | 3.5% | **1.6×** lower |
| **Startup to Chat** | **0.22 s** | 8 s | **36×** faster |
| **Package Size** | **~113 MB** AppImage / **55 MB** installer | 336 MB | **3×** smaller |

> [!NOTE]
> See [Benchmarks & Troubleshooting](Benchmarks-and-Troubleshooting) for full measurement methodology, memory targets, and profiling commands (`scripts/measure-process`).

---

## Navigation Map

### For Users
* **[Installation & Updates](Installation-and-Updates)** — Windows portable ZIP & installer (beta), Linux AppImage (`x86_64` / `aarch64`), Nix flake, Arch Linux PKGBUILD, protocol links, data directories, and updates.
* **[Features & Fork Upgrades](Features-and-Yap-Energy-Upgrades)** — Complete Discord feature matrix, Matrix support, and **Yap Energy** fork additions (attachment privacy scrubbing, auto-compression, split disk cache, fast profile/avatar loading, full server folder CRUD, Alt-Peek, Favorites).
* **[Voice, Audio & Noise Suppression](Voice-Audio-and-Noise-Suppression)** — WASAPI / PipeWire / PulseAudio device routing, AEC3 echo cancellation, AGC2 auto-gain, DeepFilterNet 3 / RNNoise suppression, WPE dereverb, declicker, voice gate, Push-to-Talk, Voice Modules, soundboards, and DAVE E2EE.
* **[Video, Cameras & Go Live](Video-Cameras-and-Go-Live)** — DirectShow / V4L2 cameras, `stream-worker` shared-memory screen capture, NVENC / AMF / VA-API GPU encoding and x264 fallback, Windows Process Loopback per-app audio capture, multi-stream watching.
* **[Themes & Customization](Themes-and-Customization)** — 21 built-in themes, custom JSON themes, Theme Marketplace, 30 s Trial mode, `Ctrl+Shift+T` escape hatch, custom fonts, see-through frosted windows, custom icon & sound sets.
* **[Keybinds & Shortcuts](Keybinds-and-Shortcuts)** — Built-in navigation/editing shortcuts (`Ctrl+K`, `Ctrl+F`, `Ctrl+Shift+M/D`) and global/local custom keybinds (`layout.json`, Windows `WH_KEYBOARD_LL`, Wayland GlobalShortcuts portal, XInput2).
* **[Privacy, Security & Accounts](Privacy-Security-and-Accounts)** — QR remote auth, hCaptcha local relay, multi-account OS keyring (`discord-account-<id>`), XChaCha20-Poly1305 encrypted cache, zero telemetry/redacted logs, Matrix E2EE, and Discord ToS disclaimer.

### For Developers & Contributors
* **[Architecture & Codebase](Architecture-and-Codebase)** — Workspace crates (`yapfast`, `yapfast-core`, `yapfast-discord`, `yapfast-iced`, `yapfast-iced-kit`), unidirectional Elm-style UI loop, `vendor/` patches, and memory discipline.
* **[Building, Testing & Packaging](Building-Testing-and-Packaging)** — Native Windows MSVC + `clang-cl` + NASM setup, Linux Nix shells, `--preview` / `fake_discord.ts` / Docker Matrix+LiveKit stack, `scripts/check`, CI workflows, and Inno Setup / AppImage packaging.
* **[Benchmarks & Troubleshooting](Benchmarks-and-Troubleshooting)** — CLI reference, `YAPFAST_LOG` safe logging, renderer fallback (`wgpu` -> `tiny-skia`), audio debugging (`YAPFAST_VOICE_NO_PRIORITY`), and common fixes.

---

## Disclaimer

Discord's Terms of Service prohibit third-party clients for personal accounts. While bans are uncommon, connecting an account is strictly opt-in and carries inherent risk. Yap Energy mimics official client rate limits, gateway backoff, headers, and cookie behavior to stay conservative. See [Privacy, Security & Accounts](Privacy-Security-and-Accounts) for full details.
