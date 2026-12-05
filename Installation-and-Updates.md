# Installation & Updates

Yap Energy provides native builds for **Linux** (`x86_64` and `aarch64`) and **Windows** (`x86_64`, beta). Releases are built automatically via [`.github/workflows/release.yml`](https://github.com/TonkyRaccoon/yapfast/blob/main/.github/workflows/release.yml) on version tags (`v*`) and manual workflow dispatches.

---

## Linux

### 1. AppImage (Universal Package)
* Built for **x86_64** and **aarch64** targeting `glibc 2.39` or newer (Ubuntu 24.04+, Arch Linux, Fedora 40+, etc.).
* Make executable and launch:
  ```sh
  chmod +x YapEnergy-*-x86_64.AppImage
  ./YapEnergy-*-x86_64.AppImage
  ```
* Releases ship `.zsync` files alongside `.AppImage` binaries for incremental updates.
* **Built-in updates**: Settings → About lets you inspect new GitHub Releases and verify downloaded updates.

### 2. Nix Flake
With Nix flakes enabled, install or build directly:
```sh
nix profile add github:yapfast/yapfast#yapfast
```
Or from a local clone of `TonkyRaccoon/yapfast`:
```sh
nix build
./result/bin/yapfast
```

### 3. Arch Linux (`PKGBUILD`)
Arch Linux packaging definitions live in `packaging/arch/` for native `makepkg` builds.

### 4. Linux Desktop Integration
* **System Tray & Autostart**: Supports StatusNotifierItem / libappindicator trays and XDG autostart entries.
* **Protocol Handler (`discord://` & `yapfast://`)**: Settings → Advanced → **Open Discord links in Yapfast** handles `discord://` server, channel, message, profile, and invite links. Run `yapfast --release-discord-links` to hand links back to the previous app.
* **Wayland Portals**: Screen sharing uses `xdg-desktop-portal`; global keybinds use the GlobalShortcuts portal when supported (or X11 XInput2).

---

## Windows (Beta)

Download either the **Inno Setup Installer** (`Setup.exe`) or the **Portable ZIP** from [GitHub Releases](https://github.com/TonkyRaccoon/yapfast/releases).

### Installer vs. Portable ZIP
| Package | Behavior | Notes |
| --- | --- | --- |
| **Installer (`Setup.exe`)** | Installs the application, Start Menu shortcuts, Toast notification AppUserModelID (`io.github.yapfast.Yapfast`), optional autostart & `discord://` links | Built with Inno Setup (`packaging/windows/`) |
| **Portable ZIP** | Extract anywhere and run `yapfast.exe` | Logs GUI runs without an attached console to `%LOCALAPPDATA%\Yapfast\Yapfast\data\yapfast.log` |

> [!TIP]
> `yapfast.exe` is compiled as a Windows GUI subsystem binary (`windows_subsystem = "windows"`), so CLI commands in PowerShell return the prompt immediately unless you pipe stdout:
> ```powershell
> .\yapfast.exe --audio-devices | Out-Host
> .\yapfast.exe --version | Out-Host
> ```

### Windows Runtime Notes
* **OS**: Windows 10 (version 2004+ required for WASAPI process loopback audio capture in Go Live) or Windows 11.
* **Hardware Encoding**: NVIDIA NVENC and AMD AMF are used automatically when **Encode streams with the GPU** is enabled; Intel GPUs and software fallback use x264.
* **No build dependencies required**: End-user ZIP/installer builds include everything needed to run.

---

## Data Directories & Single-Instance Behavior

| Platform | Default Data Directory |
| --- | --- |
| **Linux** | `$XDG_DATA_HOME/yapfast` (typically `~/.local/share/yapfast`) |
| **Windows** | `%LOCALAPPDATA%\Yapfast\Yapfast\data` |

Override the data directory at any time to isolate multiple profiles or test configurations:
```sh
yapfast --data-dir /path/to/profile
```

### Files Stored in the Data Directory
* `layout.json` — UI state, active theme, custom fonts (`ui_font_files`), keybinds, last visited channel per server, network proxy/Drover config (`network`), and window placement.
* `devices.json` — Chosen microphone/speaker device IDs, input mode (Voice Activity vs. Push-to-Talk), noise suppression engine & strength, Go Live quality/audio settings, and per-user volume overrides.
* `discord-cookies.json` — Persistent Discord device & Cloudflare rate-limit/bot cookies (written with user-only permissions).
* Encrypted Discord disk cache & SQLite stores — Guild/message snapshot cache sealed with `XChaCha20-Poly1305` and split picture cache buckets (`picture_cache_mb`).
* `yapfast.log` — Written automatically on Windows when launched without a console/pipe.

### Single-Instance Lock & Deep Links
Running `yapfast <LINK>` while an instance already owns the data directory forwards the link over `instance.socket` (Linux) or Windows single-instance IPC, focusing the running window and opening the destination without starting a second client.

---

## Command-Line Flags Summary

| Flag | Description |
| --- | --- |
| `--preview` | Launch with sample local servers and DMs without connecting to Matrix or writing cache commands |
| `--data-dir PATH` | Isolate config, logs, encrypted cache, and session scope |
| `--renderer gpu\|software` | Select `wgpu` (GPU) or `tiny-skia` (software) for this run; falls back to `tiny-skia` if GPU init fails |
| `--background` | Start minimized in the system tray using saved sessions |
| `--default-theme` | Launch with the built-in Yap theme for this session without overwriting your saved choice |
| `--theme-dev FOLDER` | Watch a custom theme directory and hot-reload on every file save |
| `--audio-devices` | List native capture/playback audio devices and cameras without recording |
| `--smoke-test` | Verify linked Tokio, LiveKit, Matrix/Discord voice libraries without signing in or opening audio |
| `--release-discord-links` | Release `discord://` URL association back to its previous handler |
| `--version` / `-V` | Print build version, release type (stable/nightly/development), and Git commit |
| `--help` / `-h` | Print complete CLI usage (`theme`, `session`, `--call-experiment`, `--voice-demo`) |
