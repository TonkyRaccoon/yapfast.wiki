# Features & Yap Energy Upgrades

Yap Energy (`TonkyRaccoon/yapfast`) builds on upstream [Yapfast](https://github.com/yapfast/yapfast) with faster profile/avatar delivery, privacy-hardened media uploads, automatic image compression, split disk caching, and full server folder management on top of Yapfast's native Rust Discord & Matrix core.

---

## Yap Energy Fork Additions

### 1. Privacy-First Media Uploads (`crates/yapfast-core/src/upload_media.rs`)
Configurable in **Settings → Messages**:
* **Randomize upload filenames**: Replaces outgoing attachment filenames with randomized strings while keeping sanitized extensions (stripping consecutive dot sequences) so screenshots and camera filenames do not reveal local dates or paths.
* **Strip EXIF & image metadata**: Removes EXIF, XMP, ICC, and extra metadata chunks from **PNG, JPEG, and WebP** uploads before leaving your machine (GPS location, camera model, software tags, timestamps).
* **Automatic oversized image compression**: Images up to **50 MiB** (`MAX_COMPRESSIBLE_IMAGE`) that exceed the server's attachment size limit are automatically stepped down across dimension caps (`2560 → 1920 → 1440 → 1080 → 800 → 600` px) and JPEG quality levels (`85 → 72 → 58 → 45`) until they fit cleanly.

### 2. Full Server Folder CRUD
Unlike read-only folder rendering, Yap Energy lets you manage Discord server folders directly via `PreloadedUserSettings`:
* **Create folders** and group servers together.
* **Move servers** into, out of, or between folders.
* **Rename & recolor** folders cleanly.
* **Dissolve folders** back to standalone server tiles.

### 3. Split Disk Cache & Configurable Budget
Configurable in **Settings → Advanced → Disk Cache**:
* **Dedicated avatar bucket**: User avatars sit in a separate bucket from stickers, banners, and profile effects so heavy sticker channels never evict avatar caches.
* **Configurable cache limit (`picture_cache_mb`)**: Adjustable between **16 MB and 512 MB** per bucket (default **64 MB**).
* **Clear cache**: Frees disk-cached media cleanly (skipped automatically in `--preview` mode).

### 4. Profile & Avatar Loading Prioritization
* Prioritizes visible chat/member avatars and open profile cards over background guild icons.
* Adds transient HTTP/2 CDN retry handling (`crates/yapfast-discord`), keeping scrolling smooth even on unstable networks.

### 5. Rebranded Native Assets & Twemoji Integration
* Custom Yap Energy branding, tray/launcher icon variants, and aligned `TWEMOJI` OpenType GSUB table naming so multi-codepoint emoji sequences (flags, skin tones, ZWJ) render reliably via bundled CC-BY 4.0 Twemoji artwork rather than falling back to mismatched OS fonts.

---

## Discord Feature Matrix

| Area | Implemented Capabilities |
| --- | --- |
| **Accounts & Linking** | QR Remote Auth (`wss://remote-auth-gateway.discord.gg/?v=2`), token login, local `127.0.0.1` hCaptcha challenge relay + proxy support, Switch Accounts popover & Manage Accounts dialog |
| **Channels & Messages** | Paginated history (50 msgs/page), live gateway updates, replies, edits, deletions, forwarding, pins, search (`Ctrl+F`), custom/Twemoji reactions, stickers, spoilers, code blocks, embeds, slash commands, context-menu apps, bot buttons/dropdowns/modals/checkboxes/file uploads |
| **Navigation & Productivity** | `Ctrl+K` Quick Switcher (`@` people, `#` text, `!` voice, `*` servers, recent channels & mentions), **Alt-Peek** channel preview (shows last 6 messages without marking read!), channel/DM pinning, **Favorites** pseudo-guild sync |
| **Servers & Moderation** | Folder CRUD, channel & category creation/editing, permissions & roles, Boost Perks & Engagement, Emoji/Stickers/Soundboard management, Audit Log, Bans, Invites, Onboarding & Membership Verification, Threads & Forums, Scheduled Events, 2FA verification |
| **DMs, Friends & Profiles** | Friends list & requests, DM/group DM management, message requests/spam, profile modal with badges, Rich Presence buttons, server tags, main & server profile editing, Activity panel toggle, custom status, `15 s` idle away detection, Spotify rich presence, ignore & block/unblock |
| **Voice, Calls & Go Live** | Server voice channels, DM & group DM ringing/calls, **DAVE End-to-End Encryption**, per-user volume sliders (`(slider/100)^2.8`), drag-and-drop member moving, call duration counters, Soundboard + entrance sounds, Mic Test loop, **Go Live** multi-stream watch & GPU/x264 share with app audio |
| **Blocked Network Workarounds** | **Settings → Advanced → Network**: HTTPS/WebSocket/captcha proxy (`http://`, `socks5://`, `socks5h://`) and Discord-Drover-style pre-call UDP packet injection |

---

## Matrix & Hybrid Support

When built with the `matrix` Cargo feature (enabled in default dev builds):
* Password sign-in (`yapfast session login`), cross-signing recovery (`--key-stdin`), Spaces mapped to server icons, lazy-loaded member lists grouped by power level (`ADMINS` ≥ 100, `MODERATORS` ≥ 50), and MatrixRTC / LiveKit encrypted calls.
* Completely isolated from Discord: no Discord UI, assets, or network calls occur unless a Discord account is explicitly linked.

---

## Known Open / Deferred Items

* Mirroring Discord messages directly into Matrix rooms is planned and not started.
* Drag-to-reorder Favorites categories and less-common Server Settings subtabs are deferred.
* Viewing a list of ignored users and changing an account's Discord username in-app are deferred (ignoring/unignoring works from user profiles).
* Matrix SSO / OAuth browser login is pending (password + recovery key supported).
