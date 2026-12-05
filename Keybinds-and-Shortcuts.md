# Keybinds & Shortcuts

Yap Energy supports built-in client shortcuts alongside customizable **global/in-app Keybinds** (`Settings → Keybinds`) across **Linux (Wayland & X11)** and **Windows**.

---

## Built-In Shortcuts

| Shortcut | Action | Notes |
| --- | --- | --- |
| `Ctrl+K` | Open **Quick Switcher** ("Where would you like to go?") | Search servers (`*`), text channels (`#`), voice (`!`), people (`@`), recent channels, and unread mentions; keyboard layout independent (physical `K` position) |
| `Ctrl+F` | Focus **Conversation Search** | Pre-fills `in:#channel ` inside server channels; `Ctrl+Shift+F` (or DM `Ctrl+F`) keeps current query |
| `Ctrl+Shift+M` | Toggle **Microphone Mute** | Works anywhere while focused (or globally if mapped in Custom Keybinds) |
| `Ctrl+Shift+D` | Toggle **Deafen** | Mutes playback & microphone together |
| `Ctrl+/` | Open **Keyboard Shortcuts** overlay | Shows full cheat-sheet of active bindings (`assets/keybinds/default.json`) |
| `Ctrl+Shift+T` | **Emergency Disable Theme** | Immediately disables custom/dev theme styling for the current session |
| `Alt` (hold over channel/DM row) | **Alt-Peek Channel** | Requires *Settings → Messages → Peek at channels* enabled; displays the newest 6 messages beside the row **without marking the channel as read** |
| `Escape` | Close modal / popout / clear search | Inside an empty search box, returns focus cleanly |

---

## Custom Keybinds (`Settings → Keybinds`)

Assign arbitrary key and mouse combinations (including modifier combos and extra mouse side buttons) to voice & client actions:

* **Push-to-Talk** (key/mouse button hold with release delay)
* **Push-to-Mute**
* **Toggle Mute**
* **Toggle Deafen**
* **Toggle Voice Activity / PTT Mode**

### Persistence (`layout.json`)
Keybinds are stored using physical **scancodes** alongside display labels inside `layout.json`, ensuring bindings survive non-Latin keyboard layout switches seamlessly.

---

## Platform Mechanics

| Platform / Display Server | Global Hotkey Backend | Notes |
| --- | --- | --- |
| **Windows** | Low-level hooks (`WH_KEYBOARD_LL` + `WH_MOUSE_LL`) with `RIDEV_REMOVE` safety fix | Works across full-screen games without requiring administrator elevation unless the target game itself runs elevated |
| **Linux (Wayland)** | `xdg-desktop-portal` **GlobalShortcuts** portal | Uses the compositor's native Wayland global shortcut permission flow cleanly |
| **Linux (X11)** | **XInput2** event listener | Low-overhead global key and mouse button detection |
| **Headless / Unsupported** | In-window fallback | Automatically informs you in Settings → Keybinds when global capture is unavailable |
