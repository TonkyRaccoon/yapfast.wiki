# Building, Testing & Packaging

---

## 1. Building on Windows (Native)

Nix is **not** required on Windows. Build natively with Cargo in **Developer PowerShell for VS**.

### Prerequisites
* **Rust toolchain**: Pinned to **Rust 1.100.1** (MSVC target `x86_64-pc-windows-msvc`).
* **Visual Studio C++ Build Tools** + **Windows SDK**.
* **LLVM / Clang**: `clang-cl.exe`, `libclang.dll`, and `lld-link.exe` (needed by `bindgen`/`thorvg-sys`, `vendor/ffmpeg-src`, and camera capture C shims).
* **NASM**: Available on `PATH` (for FFmpeg x86-64 assembly).

### Environment Setup & Commands
Run inside **Developer PowerShell for VS**:
```powershell
$env:Path = "C:\Program Files\LLVM\bin;$env:Path"
$env:LIBCLANG_PATH = 'C:\Program Files\LLVM\bin'

# Build with the fast incremental profile
cargo build --locked --profile fast

# Run local offline UI preview (no login required)
cargo run --locked --profile fast -- --preview

# Run targeted crate unit tests
cargo test --locked --profile fast -p yapfast-core history
```
> [!NOTE]
> Network access is required on the first build to fetch the prebuilt `libwebrtc` Windows archive. Running `CC`/`CXX` unset automatically lets `vendor/ffmpeg-src` and `yapfast-core/build.rs` select `clang-cl` on MSVC.

---

## 2. Building on Linux (Nix Dev Shell)

On Linux (`x86_64` and `aarch64`), run all Cargo commands inside the pinned Nix dev shell so system libraries, `bun`, and `libwebrtc` (`webrtc-51ef663` / `webrtc-sys-build 0.3.18`) match cleanly:

```sh
# Incremental fast build
nix develop path:./nix --command cargo build --locked --profile fast

# Launch offline sample UI preview
nix develop path:./nix --command cargo run --locked --profile fast -- --preview

# Full verification suite (default build + Discord-only build sequentially)
scripts/check --fast
# Include Matrix shared builds as well:
scripts/check --fast --matrix
```

### Other Linux Shells
* **Private virtual display (`scripts/ui-session`)**: `nix-shell --impure testing/display/shell.nix` adds Weston, PulseAudio, ALSA plugins, and FFmpeg for headless screenshots & input testing.
* **Windows Cross-Compilation from Linux (`x86_64`)**:
  * `nix develop path:./nix#windows` (x64 MSVC cross-build)
  * `nix develop path:./nix#windows-arm64` (ARM64 MSVC cross-build)
* **Git Worktree Acceleration**: In a fresh Linux worktree, run `scripts/warm-worktree` before compiling to seed target artifacts from the main checkout (~3.5 min first workspace build instead of a cold full rebuild).

---

## 3. Cargo Profiles & Feature Flags

| Profile | Purpose |
| --- | --- |
| **`fast`** | Everyday development & incremental tests (fast link + reasonable optimization) |
| **`measure`** | Separate build target directory for reproducible memory/CPU benchmarks |
| **`release`** | Shipping optimized binaries for AppImage, Nix package, and Windows packages |

### Cargo Features (`Cargo.toml`)
* **`default`** / **`desktop`**: Native `iced` GUI window + audio + screen capture.
* **`discord`**: Enables `crates/yapfast-discord`.
* **`matrix`**: Enables Matrix SDK + LiveKit / MatrixRTC support (Linux release package builds Discord-only unless specified; dev builds include Matrix unless overridden).
* Passing `--no-default-features` compiles the headless core CLI build (`--smoke-test`, `session`, `--call-experiment`).

---

## 4. Local Test Stacks & Service Suites

Never test experimental Discord protocol code against production servers without isolated verification:

### Fake Discord Server (`testing/fake_discord.ts` via Bun)
```sh
# Run the full fake Discord integration suite (~30s on Linux)
scripts/test-fake-discord

# Or filter by area (calls_in_dms, forum, channel_favorites, go_live...)
scripts/test-fake-discord forum
```
* Supports `YAPFAST_DISCORD_TEST_SERVER` and `YAPFAST_DISCORD_TEST_UNLINKED` env vars, fake audio/video Go Live round-trips, settings inspection (`/_control/settings`), and simulated rejections/captchas.

### Local Matrix + LiveKit Stack (Docker)
```sh
scripts/test-stack up
# Synapse on 18008, lk-jwt-service on 16080, LiveKit SFU on 17880
yapfast --call-experiment
yapfast --voice-demo
```

### Windows Loopback Audio Self-Test (Manual)
With speakers connected in a desktop Windows session:
```powershell
cargo test -p yapfast-core --features discord captures_and_encodes_selected_application_audio_on_windows -- --ignored --nocapture --test-threads=1
```

---

## 5. CI & Release Packaging

* **CI Workflows (`.github/workflows/`)**: Runs formatting, compilation checks, `cargo test`, `cargo audit` / `cargo machete` (for dependency edits), Linux AppImage smoke tests, and automated multi-platform release builds (`.github/workflows/release.yml`).
* **`scripts/release_package.py`**: Collects `THIRD-PARTY.json`, font/icon/Twemoji CC-BY 4.0 attributions, licenses (`licenses/`), and assembles Linux **AppDir / AppImage + `.zsync`**, **Windows Portable ZIP**, and **Inno Setup** installers.
* **Branch & Commit Policy (`CONTRIBUTING.md`, `AGENTS.md`)**: Branch from `origin/main` after `git fetch`, use Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`, `test:`), keep docs synchronized with behavior changes, and verify `cargo audit` & `cargo machete` whenever modifying `Cargo.toml` / `Cargo.lock`.
