<p align="center"><img src="docs/assets/app-icon.png" width="128" alt="EasyMail"></p>

<h1 align="center">EasyMail · 轻邮</h1>

<p align="center">A local-first, multi-account email client and archiver · Rust + <a href="https://www.gpui.rs/">GPUI</a> · native macOS</p>

<p align="center">
  <a href="https://github.com/davidzhanghui/easymail/releases/latest"><img src="https://img.shields.io/github/v/release/davidzhanghui/easymail?label=download" alt="Release"></a>
  <a href="https://github.com/davidzhanghui/easymail/actions/workflows/ci.yml"><img src="https://github.com/davidzhanghui/easymail/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/macOS-12%2B-black" alt="macOS 12+">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT"></a>
</p>

<p align="center">English · <a href="README_ZH.md">简体中文</a> · <a href="https://davidzhanghui.github.io/easymail/">Landing Page</a></p>

![Main window](docs/screenshots/02-reader.png)

> The desktop UI is currently in Simplified Chinese by default (with an English dictionary at `locales/en.tsv`, switchable in Settings → Language).

## Why EasyMail

Most modern email clients treat your mailbox as a remote web view or route messages through third-party cloud servers. **EasyMail · 轻邮** is built natively in Rust + GPUI for macOS so your envelopes, message bodies, attachments, and search index live locally on your Mac first—fast offline, quiet by design, and easy to inspect or export at any time.

## Screenshots & Demo

- **Interactive Landing Page & 1080p Promo Video**: [https://davidzhanghui.github.io/easymail/](https://davidzhanghui.github.io/easymail/)

| Composer | Dark Theme (Night Reading) |
| --- | --- |
| ![Composer](docs/screenshots/03-compose.png) | ![Dark](docs/screenshots/05-dark.png) |
| **Color Themes (11 Built-in)** | **Account Management** |
| ![Themes](docs/screenshots/04-theme.png) | ![Accounts](docs/screenshots/06-accounts.png) |

## Features

- **Multiple accounts** — Gmail, Outlook / Microsoft 365, iCloud, Yahoo, Fastmail, NetEase 163 / 126 / Enterprise, QQ / Tencent Exmail, Aliyun Mail, 139, Sina, Sohu, AgentMail, and any IMAP / SMTP server, with a unified inbox
- **OAuth sign-in** — Outlook / Microsoft 365 via browser authorization (XOAUTH2), no app password needed; Gmail OAuth supported with your own Google Client ID. Custom servers can be auto-configured by domain (Thunderbird ISPDB)
- **Local-first storage & offline queue** — envelopes and bodies are cached in SQLite + `.eml` files, readable and searchable offline. Deletes / moves / flags made offline are persisted in `pending_ops` and delivered when back online
- **Undo & unsend** — moves / deletes can be undone within seconds (⌘Z); outgoing mail passes through an outbox with a 5-second unsend window by default, scheduled sending, and exponential backoff on network errors
- **Real-time sync** — IMAP IDLE / NOTIFY; per-folder watching when the server lacks NOTIFY (45 s polling fallback), menu-bar tray, Dock badge, and system notifications
- **Full-text search** — substring search for CJK and Latin text (FTS5 trigram + CJK bigram index) supporting `from:` `to:` `subject:` `filename:` `in:` `is:unread` `is:starred` `has:attachment` `before:` `after:` `larger:` `smaller:` and `-exclude`; save frequent searches to the sidebar
- **Conversation view** — threads messages by `References` / `In-Reply-To`, one row per conversation with timeline expansion
- **Organizing tools** — local rules (auto move / mark / archive), snooze, per-sender view (bulk read / unsubscribe / delete), one-click unsubscribe (RFC 8058), PDF invoice aggregation, reply templates, calendar RSVP cards, contacts, and a ⌘K command palette
- **Privacy & safety** — WKWebView with JavaScript disabled (`allowsContentJavaScript = false`) and a non-persistent data store; CSP blocks remote images by default (allow per message or sender); displays blocked tracking pixels and privacy report; warnings on SPF / DKIM / DMARC failures or mismatched phishing links; strips `utm_*` and tracking parameters when opening links
- **Reading helpers** — automatic verification code detection (one-click copy) and flight / train / hotel itinerary cards
- **Rich-text composer in its own window** — reply / reply all / forward, signatures, attachments, inline images; drafts autosave and sync to the server's Drafts folder
- **Eleven color themes** — eight light (`Light`, 墨绿, 酒红, 藏蓝, 赭石, 紫檀, 松烟, 孔雀) and three dark (夜读, 暮蓝, 深林), with automatic system appearance following
- **Import / export / backup** — import `.eml` / `.mbox` into a local archive; export `mbox`, `CSV`, or standard `maildir`; verified full backups (optional password-encrypted `.embak` archive), one-click in-app restore, scheduled incremental export, resumable IMAP folder transfer between accounts, and safe cache slimming
- **CLI & read-only AI access** — `easymail-cli` searches, reads, and exports the local library, and serves a read-only stdio MCP server plus an optional localhost HTTP bridge (`127.0.0.1:47321`). Off by default; enable under Tools → Local access with per-account and per-folder ACLs
- **Proxies & diagnostics** — per-account SOCKS5 / HTTP proxy (with auth), auto-detection of common local proxy ports on launch, and step-by-step connection diagnostics (`proxy → DNS → port → TLS → login`)

## Architecture

```mermaid
flowchart TB
  UI["GPUI Native UI (src/ui/*)<br/>11 Palettes · Composer Window · ⌘K Palette"] --> Engine["Sync Engine (src/core/engine.rs)<br/>Per-Account Tokio Worker · IDLE Watcher · Fast Reader"]
  UI --> WebView["Sandboxed WKWebView (src/webview.rs)<br/>JS Disabled · CSP Blocks Remote Trackers"]
  Engine --> Pending["Persistent Queue (src/core/pending.rs)<br/>Offline Moves / Deletes / Flags"]
  Engine --> IMAP["IMAP / SMTP / OAuth2 (src/core/{imap,smtp,oauth}.rs)<br/>SOCKS5 / HTTP Proxy Support"]
  Engine --> Store["Local Store (src/core/db.rs)<br/>SQLite WAL + FTS5 Trigram / CJK Bigram + .eml Cache"]
  CLI["easymail-cli & Read-Only MCP (src/bin/easymail-cli.rs · src/core/mcp.rs)<br/>6 Read-Only Tools · mcp-audit.log · 127.0.0.1:47321"] --> Store
```

## Install (`v1.2.1`)

Download `EasyMail-<version>.dmg` (e.g. `EasyMail-1.2.1.dmg`) from [Releases](https://github.com/davidzhanghui/easymail/releases/latest) (universal binary for Apple Silicon and Intel, macOS 12+) and drag `轻邮.app` into `/Applications`.

The app is not notarized with Apple yet. If macOS reports it is "damaged", run once in Terminal:

```bash
xattr -cr /Applications/轻邮.app
```

## Build & Run

Requires macOS and Rust (version pinned by `rust-toolchain.toml`; `rustup` installs it automatically).

```bash
cargo run                     # Run in development
scripts/restart.sh            # Quit running instance → incremental debug build → launch as .app (-n: skip build, -f: foreground logs)
scripts/check.sh              # Quality gates: fmt → clippy → unit tests → GreenMail E2E → UI E2E
scripts/check.sh --no-ui      # Skip UI tests that require a graphical session
scripts/build.sh              # Package dist/轻邮.app and DMG (arm64 + x86_64 universal binary)
scripts/screenshots.sh        # Regenerate docs/screenshots/ from demo seed data
scripts/bench.sh [count]      # Large-library benchmark (100k synthetic messages by default, temp dir)
scripts/push-tag.sh           # Tag the Cargo.toml version and push to trigger Release CI
```

End-to-end tests run against a local [GreenMail](https://greenmail-mail-test.github.io/greenmail/) instance (Java 11+, no Docker) for real IMAP / SMTP. The jar is not committed; `scripts/fetch-greenmail.sh` downloads a pinned checksummed release into `tools/` (called automatically by `scripts/check.sh`).

Parser fuzz targets live in `fuzz/` (`cargo +nightly fuzz run parse_message`, requires `cargo install cargo-fuzz`); on stable Rust, `cargo test` also runs a randomized mutation test.

### Performance Reference

`scripts/bench.sh` on Apple Silicon with 100,000 messages (median):

| Scenario | Median Time |
| --- | --- |
| Inbox first page, 60 rows (with count) | ~1 ms |
| Next page | ~2 ms |
| Full-text search (CJK / Latin / combined) | 22–28 ms |
| Conversation view first page | ~160 ms |
| Top 200 senders summary | ~95 ms |

## CLI & Read-Only MCP

The packaged `轻邮.app/Contents/MacOS/easymail-cli` reads the local library directly (read-only; the desktop app does not need to be running):

```bash
easymail-cli search "from:bob invoice after:2025-01" --limit 20
easymail-cli show 1234
easymail-cli attachments 1234
easymail-cli attachment 1234 0
easymail-cli export mbox ~/out.mbox "is:starred"
easymail-cli backup ~/Backups
easymail-cli mcp          # Run the read-only MCP server over stdio
```

Reading mail via CLI / MCP / local HTTP is **off by default**. Enable the master switch under **Tools → Local access** inside EasyMail, and optionally restrict access to chosen accounts and folders. Export and full backup do not require this switch.

MCP client configuration (read-only tools: `search_mail`, `read_mail`, `list_attachments`, `get_attachment`, `list_folders`, `mail_stats` — sending or deleting mail is impossible; message bodies and attachments are prefixed as untrusted content):

```json
{
  "mcpServers": {
    "easymail": {
      "command": "/Applications/轻邮.app/Contents/MacOS/easymail-cli",
      "args": ["mcp"]
    }
  }
}
```

Every tool invocation is appended to `mcp-audit.log` in the data directory (viewable and clearable inside **Tools → Local access**). The same read-only tools are also exposed over localhost HTTP on `127.0.0.1:47321` (off by default, Bearer token required, master switch must be enabled).

## Data Directory

Defaults to `~/Library/Application Support/EasyMail/data`; override with `EASYMAIL_DATA_DIR`.

| File / Folder | Contents |
| --- | --- |
| `easymail.db` | SQLite database (WAL mode) |
| `eml/<account>/<message>.eml` | Raw `.eml` message cache |
| `uploads/` | Attachments staged while composing (cleaned after sending) |
| `master.key` | Master key for encrypting mailbox passwords (0600). **Keep safe when backing up** |
| `easymail.log` | Runtime log (rotated at 5 MB; set `EASYMAIL_LOG=debug` for verbose output) |
| `panic.log` | Crash diagnostics (reported on next launch) |
| `mcp-audit.log` | Audit log for MCP / CLI tool calls |

## Project Structure

```text
easymail/
├── Cargo.toml                  # Crate manifest (v1.2.1) & dependencies
├── README.md                   # English documentation
├── README_ZH.md                # Simplified Chinese documentation
├── wrangler.toml               # Cloudflare Workers static assets config (./docs)
├── assets/                     # App icons, logo.svg, AppIcon.icns, UI SVG icons
├── docs/                       # GitHub Pages landing page, screenshots, promo video & covers
│   ├── index.html              # Bilingual interactive landing page
│   ├── screenshots/            # Real macOS screenshots (01-main.png ~ 09-blocked.png)
│   └── assets/                 # app-icon.{svg,png}, easymail-promo.mp4, promo-poster.png, covers/
├── examples/                   # Demo seed generator (seed_demo.rs)
├── fuzz/                       # LibFuzzer message parser targets
├── locales/                    # UI localization dictionary (en.tsv)
├── scripts/                    # build.sh, check.sh, restart.sh, bench.sh, screenshots.sh
├── src/
│   ├── main.rs                 # Desktop GUI entry point
│   ├── bin/easymail-cli.rs     # CLI & stdio MCP entry point
│   ├── core/                   # Sync engine, IMAP/SMTP, OAuth2, SQLite/FTS5, MCP, backup, crypto
│   ├── ui/                     # GPUI views, 11 palettes, composer & reader windows
│   └── webview.rs              # Sandboxed WKWebView host with CSP tracker blocking
├── tests/                      # Unit, GreenMail E2E, and UI integration tests
└── vendor/                     # Vendored GPUI 0.2.2 with CJK text & screenshot patches
```

## Security & Privacy

- **Zero telemetry**. The app only connects to:
  - your configured mail servers (and proxy);
  - remote images only when you click "Show images" or whitelist a sender;
  - update check: at most once every 24 hours against the public GitHub Releases API with no device identifier (configurable or disableable in Settings);
  - explicit user actions: OAuth sign-in (Microsoft / Google), server auto-configuration (domain autoconfig & Thunderbird ISPDB), and one-click unsubscribe (sender's unsubscribe endpoint).
- Mailbox passwords and OAuth tokens are encrypted with AES-256-GCM using `master.key` (`0600`). Unencrypted full backups include `master.key`; password-protected `.embak` backups encrypt `master.key` with PBKDF2-HMAC-SHA256 (600,000 rounds) + chunked AES-256-GCM.
- Message bodies (`.eml` and SQLite) rely on macOS FileVault full-disk encryption at rest.
- Update packages are verified against the embedded Ed25519 public key and SHA-256 checksum before installing.
- Report security issues privately per [SECURITY.md](SECURITY.md).

### Outlook / Microsoft 365 OAuth

The built-in Client ID is registered in Azure as a "Mobile and desktop application" with redirect URI `http://localhost`, supporting both organizational and personal Microsoft accounts. Organizations requiring custom registrations can enter their own Client ID in Settings (`IMAP.AccessAsUser.All`, `SMTP.Send`, `offline_access`). Gmail OAuth requires your own Google Cloud "Desktop app" credentials (otherwise use an App Password).

### Known Limitations

- The default desktop interface is Simplified Chinese (with an English translation file at `locales/en.tsv`).
- GPUI custom rendering currently has limited VoiceOver / accessibility tree support.
- The macOS bundle is not Apple-notarized yet, and `master.key` resides in the data directory rather than macOS Keychain.

## Easy Series · [轻系列家族](https://easy-series.zkf15138.workers.dev/)

| Product | Chinese | Positioning | Repository |
| --- | --- | --- | --- |
| **EasyLib** | 轻阅 | Zero-dependency native iOS/iPadOS e-book reader, RSS/AIHOT & AI companion | [davidzhanghui/easylib](https://github.com/davidzhanghui/easylib) |
| **EasyBook** | 轻书 | 42 classics, 777 question-driven deep book teardowns (static HTML) | [davidzhanghui/easybook](https://github.com/davidzhanghui/easybook) |
| **EasyGame** | 轻游 | 31 zero-dependency classic mini-games (Web & Tauri v2 desktop) | [davidzhanghui/easygame](https://github.com/davidzhanghui/easygame) |
| **EasyMail** | **轻邮** | **Local-first multi-account macOS email client & archiver** | [davidzhanghui/easymail](https://github.com/davidzhanghui/easymail) |
| **EasyBar** | 轻吧 | macOS selection toolbar & 12-in-1 desktop Deck (Pure Swift) | [davidzhanghui/easybar](https://github.com/davidzhanghui/easybar) |
| **EasyLark** | 轻雀 | Local-first block editor with boards, sketches, sheets & databases | [davidzhanghui/easylark](https://github.com/davidzhanghui/easylark) |

## Contributing & Docs

Issues and PRs are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [CHANGELOG.md](CHANGELOG.md).

- [Provider quirks](PROVIDER_QUIRKS.md) (Chinese)
- [vendor/gpui patches](vendor/PATCHES.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)

## License

[MIT](LICENSE). `vendor/gpui` is licensed under Apache-2.0 — see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
