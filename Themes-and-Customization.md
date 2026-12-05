# Themes & Customization

Yap Energy gives you full control over colors, chat layouts, fonts, frosted glass window transparency, custom icons, and custom UI/call sound sets — without injecting insecure CSS into a browser engine.

---

## 21 Built-In Themes (`crates/yapfast-core/src/theme.rs`)

Filter by **All**, **Dark**, or **Light** in **Settings → Appearance**:

| Family / Theme | Variants & Notes |
| --- | --- |
| **Yap** | Default dark theme, pinned first |
| **Yapfast / Classic Palette** | `Bonfire`, `Graphite`, `Lavender`, `Sakura`, `Void` |
| **Catppuccin** | `Catppuccin Frappé`, `Catppuccin Latte` (Light), `Catppuccin Macchiato`, `Catppuccin Mocha` |
| **Classic Editor Themes** | `Dracula`, `Gruvbox Dark`, `Gruvbox Light`, `Nord`, `One Dark`, `One Light`, `Rosé Pine Dawn`, `Solarized Dark`, `Solarized Light`, `Tokyo Day`, `Tokyo Night` |

---

## Custom Themes, Editor & Marketplace

### Built-In Color Editor
* Open **Settings → Appearance → New theme** (or click the pencil icon on any custom theme).
* **Start from** clones any built-in or installed theme.
* Live `ColourPad` swatches preview every color change immediately and validate input ("Not a colour" on malformed hex).
* **Import / Export** themes as JSON files or directly via the system clipboard.

### Theme Marketplace & Package Authoring
* **Theme Marketplace**: Browse verified community theme packages (`yapfast/themes` `catalog.json`) or install via URL (`Add from URL`).
* **30-Second Trial Mode**: Test any Marketplace theme before installing; safely auto-reverts unless confirmed.
* **Emergency Escape Hatch**: Press **`Ctrl+Shift+T`** at any time (or pass `--default-theme` on launch) to disable any custom/broken theme immediately without losing your selection.

### Rich Theme Capabilities (`docs/themes.md`)
Theme packages are pure folders (`theme.json` + local assets, zero arbitrary JavaScript execution):
* **5 Layout Modes & Visual Extras**: Bubble, Tree, IRC, Card, Flat/Stock variants; custom message card tilt/tape edges; ransom-note typography; procedural CRT scanlines, LCD grids, film grain, vignettes, ambient & reaction particles; animated sprite sheets; mechanical composer button art (`art.keys`).
* **Pre-baked Fake Glass**: Window wallpaper blur sampled per floating pane (`gap`, rim highlights, corner-aware clipping) with negligible idle cost.
* **Performance & Motion Controls**: Performance tiers (**Full** 60 Hz, **Balanced** 30 Hz, **Light** static gradients) + automatic OS **Reduce motion** detection and a **Draw text glow** toggle to drop expensive 16-pass glyph glow layers while preserving shadows/outlines.

### Theme Creator CLI
```sh
yapfast theme new NAME [--light] [--from THEME] [--author NAME] [--id ID] [--dir FOLDER]
yapfast --theme-dev FOLDER          # Hot-reloads on save (~2x/sec)
yapfast theme check FOLDER [--marketplace]   # Validates package & computes catalog SHA-256
yapfast theme install FOLDER [--data-dir PATH]
yapfast theme export CUSTOM-THEME FOLDER [--author NAME]
```
*(On Windows PowerShell, append `| Out-Host` to inspect CLI output in your terminal.)*

---

## Window, Typography, Icons & Sounds

### Custom Fonts (`Settings → Appearance → Font`)
* Load any `.ttf`, `.otf`, `.ttc`, or `.woff` files (`ui_font_files` in `layout.json`) to restyle the entire interface cleanly (or **Reset to default** back to **DM Sans**; **Atkinson Hyperlegible Next** also ships bundled).
* **Font Smoothing**: Switch between `None`, `Grayscale` (default), and `Subpixel` (horizontal RGB anti-aliasing on CPU & dual-source-blend GPUs; restarts to apply).

### See-Through Windows (`window` layer)
* Adjust desktop translucency (**0%–90%**), mode (**Clear**, **Blurred**, or **Frosted**), frost intensity (**0–100**), edge highlights, grain texture, and per-pane frosted cutaways — per-user or inherited from your active theme.

### App & Tray Icon Customization
* Choose presets matching any built-in theme color, or import custom **PNG, ICO, JPEG, or WebP** art (up to 8 MiB / 4096×4096 px, automatically centered & padded to 256×256 PNG).
* Toggle **Use the application icon in the tray** off to give the system tray a separate custom badge/icon.

### Synthesized & Custom Sound Sets (`Settings → Sounds`)
* Bundled sound sets: **New Kalimba**, **Felt**, **Marimba**, **Rhodes**, **Glow**, **Flute**.
* Independent **Event volume** and per-sound level sliders + audition buttons.
* **Custom Sound Set**: Assign `.wav`, `.ogg`, `.opus`, or `.mp3` clips (≤ 1 MiB, ≤ 4 s for events / ≤ 6 s for call tones) per sound event or incoming/outgoing DM ringtone; theme packages can also provide custom notification & UI interaction cues.
