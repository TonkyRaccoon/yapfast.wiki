# Architecture & Codebase

Yap Energy is structured as a multi-crate Rust workspace designed around strict crate isolation, unidirectional UI state updates, out-of-process screen streaming, and strict memory ceilings.

---

## Workspace Crates

```mermaid
flowchart TB
    BIN["yapfast (root binary + CLI + --stream-worker)"] --> ICED["crates/yapfast-iced (iced window, modals, settings, renderers)"]
    ICED --> KIT["crates/yapfast-iced-kit (theming primitives, virtual lists, widgets)"]
    BIN --> CORE["crates/yapfast-core (App state, chat actor, audio/video/DSP engine)"]
    ICED --> CORE
    CORE --> DISCORD["crates/yapfast-discord (REST, Gateway, Voice UDP/RTP, DAVE, Go Live, Cache)"]
    HOSTS["testing/hosts (in-process integration & visual/service harness)"] --> ICED
    HOSTS --> CORE
    HOSTS --> DISCORD
```

| Crate / Path | Responsibilities |
| --- | --- |
| **`yapfast`** (`src/`) | Entrypoint, CLI subcommands (`theme`, `session`, `--preview`, `--smoke-test`, `--audio-devices`), `--stream-worker` supervisor/child launch, Windows GUI console attachment, GPU->software renderer auto-fallback |
| **`crates/yapfast-core`** | Core application state (`AppState`), chat actor, Matrix SDK + MatrixRTC integration (behind `matrix` feature), OS audio I/O (`audio_io/wasapi.rs`, `audio_io/pulse.rs`), DSP pipeline (`discord_audio.rs`, `noise.rs`, `declick.rs`, `dereverb.rs`, `leveling.rs`), sound synth (`sounds.rs`), privacy upload scrubber (`upload_media.rs`), themes engine |
| **`crates/yapfast-discord`** | Isolated Discord protocol crate (`discord` feature): HTTP/2 REST client + per-bucket rate limiter, WebSocket Gateway + zlib-stream + resume, QR Remote Auth, hCaptcha server, XChaCha20-Poly1305 sealed snapshot cache, Discord Voice UDP/RTP + DAVE MLS (`dave.rs`), Go Live sender/viewer + congestion control |
| **`crates/yapfast-iced`** | Native desktop UI built on `iced 0.14.0`: virtualized timelines, channel tree, Favorites rail, Settings modals, Voice & Call cards, Profile popouts, Keybinds hooks, System Tray & OS toasts |
| **`crates/yapfast-iced-kit`** | Custom UI component kit, theme color resolution, 9-slice list/surface art, fake pre-blurred glass panes, procedural overlays, custom emoji OpenType font table generator (`emoji_font_tables.rs`) |
| **`testing/hosts`** | Deterministic automated testing harness for Discord services, UI flows, and voice tests |

---

## Unidirectional Data Flow & Concurrency

1. **UI Thread (`yapfast-iced`)** owns only display layout, focus state, active scroll positions, image/animation frame caches (capped with strict memory budgets), and renders strictly via `tiny-skia` or `wgpu`.
2. **UI Actions → Core**: User events emit typed commands/requests to `yapfast-core` over bounded async channels. UI views never touch network sockets or SQLite databases directly.
3. **Core / Network Actors → Snapshot Diffs**: Chat actors (`crates/yapfast-core/src/chat.rs`) and backend drivers maintain normalized state (`Arc`-shared snapshots where read across threads) and notify the window only when relevant slices change.
4. **Audio Threads**: Dedicated real-time/high-priority threads own ring buffers (`ring.rs`), `LastingInput` / `LastingOutput`, AEC3 render-to-capture timing, and DeepFilterNet / Opus processing without ever blocking on UI frames or async locks.
5. **Stream Workers (`yapfast --stream-worker`)**: Heavy screen capture, `libyuv` scaling, NVENC/AMF/VA-API/x264 encoding, and viewer decoding run in isolated child processes sharing `mmap` triple-buffered RGBA frames with the main window.

---

## Vendored Patches (`vendor/`)

Yap Energy / Yapfast pins **Rust `1.100.1`** and patches specific upstream crates in `vendor/`:

* **`vendor/iced_*` (`iced 0.14.0`) & `vendor/cosmic-text`**: Upstream `iced` customizations for dual-source subpixel glyph blending, crisp scroll-anchor stability when loading older chat pages above visible messages, custom surface clipping, and idle memory reduction. *(Edits here recompile `iced` and window crates.)*
* **`vendor/davey`**: DAVE protocol patch retaining key packages across `set_channel_id` transitions for Discord Go Live MLS groups.
* **`vendor/ffmpeg-src`**: Provides HEVC (H.265) decoding + hardware encoder shims (`nvenc`, `amf`, `vaapi`) with x86-64 assembly where `libwebrtc` omits them.

---

## Memory Discipline

Memory efficiency is enforced as a first-class engineering invariant across the codebase (`AGENTS.md`, `docs/measurements/README.md`):
* Share read-mostly structures via `Arc` or borrows rather than cloning guild/message buffers per frame.
* Idle UI rendering does zero work when no visual transition or animation is active (`0.0%` CPU measured at idle).
* Explicit OS memory trimming (`malloc_trim` on Linux, `HeapCompact` + `SetProcessWorkingSetSize` on Windows) runs on tray minimization / background transitions.
* Unseen Go Live previews stop generating frames after `0.25 s` untaken.
* Image and animated emoji/sticker decoders enforce hard decode caches and pause idle animations when away (`15 s`) or unfocused.
