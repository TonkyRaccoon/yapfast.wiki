# Privacy, Security & Accounts

Yap Energy minimizes credential exposure, encrypts persisted Discord cache at rest, strips tracking metadata from image uploads, and never bundles WebView telemetry or Electron tracking scripts.

---

## Account Linking & Multi-Account Support

### QR Remote Auth (`crates/yapfast-discord/src/remote_auth.rs`)
1. Yap Energy generates a fresh **2048-bit RSA** keypair in memory for the current login attempt only.
2. Connects to `wss://remote-auth-gateway.discord.gg/?v=2` and renders a Discord remote-auth QR code (`https://discord.com/ra/{fingerprint}`).
3. Decrypts the nonce challenge (`RSA-OAEP` SHA-256), scans confirmation (`Confirm on your phone`), and trades the one-time ticket via `POST /users/@me/remote-auth/login`.
4. Appears as a distinct login session in Discord's Authorized Devices list (`qr` origin). Logging out of a QR-linked account calls `POST /auth/logout` cleanly.

### Token Sign-In
* Users may alternatively sign in with an account token (`pasted` origin). Logging out forgets the local token without calling `POST /auth/logout`, leaving the browser/app session it came from active.

### Browser hCaptcha Challenge & Proxy Relay
* If Discord challenges remote-auth, invite joins, friend requests, or API writes with `captcha_key` / `captcha_rqdata`, Yap Energy opens a single-use HTTP listener on `127.0.0.1` at a random path and launches your default system browser (`captcha.rs`).
* Supports Discord's `X-Captcha-Key`, `X-Captcha-Rqtoken`, and `X-Captcha-Session-Id` headers across up to three attempts, then closes the local listener immediately.
* When **Settings → Advanced → Network** specifies an HTTP/SOCKS5 proxy, the `127.0.0.1` captcha server relays all 5 hCaptcha endpoints (`js`, `newassets`, `api`, `imgs`, `accounts`) through your configured proxy so your browser never hits external servers directly.

### Managing Multiple Accounts
* Stored as separate entries in the OS keyring (`discord-account-<id>` indexed by `discord-accounts`) so tokens never hit Windows credential entry size ceilings.
* Only **one active account** is connected at a time. Switching via **Account Card → Switch Accounts** or **Manage Accounts** shuts down the active session cleanly, clears cached session state for the prior account, and connects the target account immediately.

---

## Credential Storage & Encrypted Cache

| Asset | Protection Mechanism |
| --- | --- |
| **Discord Tokens & Matrix Passwords/Sessions** | OS Credential Store (**Windows Credential Manager** on Windows; **Secret Service / GNOME Keyring / KWallet** on Linux) — never plaintext JSON and never synced between networks |
| **Discord Snapshot Disk Cache** | Encrypted at rest with **XChaCha20-Poly1305** (`crates/yapfast-discord/src/cache/sealed.rs`) using keyring-backed key material |
| **Persistent Cookies** | `discord-cookies.json` written with user-only permissions for consistent Discord/Cloudflare device posture across restarts |
| **Upload Filenames & Metadata** | Optional random filename scrubbing + lossless/re-encoded **EXIF/XMP/ICC stripping** for PNG, JPEG, and WebP (**Settings → Messages**) |
| **Logs (`YAPFAST_LOG`)** | `RUST_LOG` is intentionally ignored. Third-party SDK logs are suppressed; typed text, message payloads, auth tokens, and DAVE keys are omitted |

---

## Matrix Sessions & CLI Management

For builds compiled with Matrix support:
```sh
yapfast session login --homeserver URL --user USER --password-stdin [--data-dir PATH]
yapfast session recover --key-stdin [--data-dir PATH]
yapfast session status [--data-dir PATH]
yapfast session logout [--data-dir PATH]
```
Secrets are always read from `stdin` or interactive masked inputs and cleared immediately after submission.

---

## Voice Encryption & Account Safety

* **Voice & Go Live E2EE**: All voice channels, DM calls, camera video, and Go Live streams negotiate **DAVE (Discord Audio & Video Encryption)** over MLS (`davey`) before transmitting media once supported by session peers.
* **Client Behavior & Rate Limits**:
  * Respects `X-RateLimit-Bucket` partitioned by major ID (channel/guild/webhook) and global `429 retry_after`.
  * Caps gateway outgoing commands at **110/min** (under Discord's `120/min` 4008 limit) so heartbeats never stall.
  * Caps automated Gateway `IDENTIFY` retries at **10/hour** with randomized 50–100% jittered backoff (`2–60 s`) and `op 6` session resume (`resume_gateway_url`) to avoid client flagging.
  * Never sends unsolicited polling requests or attempts requests for hidden/denied channels.

> [!WARNING]
> Using third-party desktop clients with personal Discord accounts violates Discord's Terms of Service. Linking your account is opt-in and shown with a clear notice before first login.
