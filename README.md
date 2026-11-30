# mdm

**Mister Download Manager (MDM)** — a fast, native download manager for Windows, rebuilt
around the **Tahoe** design language: warm neutral surfaces in light, deep layered neutrals
in dark, and one restrained blue accent that means exactly one thing.

![Tahoe light](docs/images/shots/main-light.png)

<p align="center">
  <a href="#tahoe-the-redesign">Tahoe redesign</a> ·
  <a href="#features">Features</a> ·
  <a href="#build">Build</a> ·
  <a href="#themes">Themes</a> ·
  <a href="#license">License</a>
</p>

---

## What MDM does

MDM takes over downloads from your browser and gives them a real engine: multi-part
downloading, a queue with a scheduler, link grabbing, video downloads, BitTorrent support,
and everything the classic Windows download managers had — rebuilt as one small, quick,
native Rust application.

| | |
|---|---|
| **Engine** | Multi-part HTTP/HTTPS/FTP downloads, resume, mirrors |
| **Browser** | Chromium, Firefox and Edge hand their downloads over |
| **Video** | YouTube and 1000+ sites, picked qualities, playlists |
| **Torrents** | Full BitTorrent client with seeding and share ratios |
| **Queues** | Unlimited queues, a scheduler that runs them when you want |
| **Grabber** | Crawl a page or a whole site, filter by type and mask |
| **Remote** | Android app and Web UI over HTTPS |
| **Privacy** | Adblocker and tracker filtering built in |

## Tahoe: the redesign

The signature look of this fork is **Tahoe**, a premium theme after the Mac's design
language (macOS Sequoia and Tahoe). It is a first-class theme inside MDM's theme
architecture — every one of the 28 screens picks it up through the shared palette, and the
classic look stays available for those who prefer it (**View → Theme**).

The design's thesis is *a quiet, native-feeling utility*:

- **Warm neutrals, layered.** Light mode is one warm paper family (`#f5f5f7` window,
  `#ffffff` surfaces, `#e8e8ed` sidebar). Dark mode is its own palette, not an inversion:
  the sidebar sits a step *below* the window (`#17171a`), surfaces a step *above*
  (`#28282e`), and separators hold 1:1 readability bands instead of lines.
- **One colour, one meaning.** A single blue accent (`#0a67d8` light / `#5aa9f8` dark)
  means *selection* and the *go* actions — nothing else. Every text pair is verified
  ≥ 4.5:1 WCAG AA, by script and by the repo's own contrast test.
- **A real sidebar.** Categories fill the pane's width, the selected row is filled, icons
  are MDM's own one-colour SF-style outline set — 54 icons drawn for this theme.
- **Quiet structure.** Hairlines instead of etched grooves, flat buttons, a thin progress
  line, overlay scroll bars, a centred title bar with graphite capsule buttons. No
  gradients, no glass over content, no glow: the craft is the spacing, the type sizes
  and the separators.

**The dialogs and menus follow the same language:**

| Add URL (light) | Add URL (dark) |
|---|---|
| ![Add URL light](docs/images/shots/addurl-light.png) | ![Add URL dark](docs/images/shots/addurl-dark.png) |

**Dark mode is a first-class citizen, not an afterthought:**

| Light | Dark |
|---|---|
| ![Main light](docs/images/shots/main-light.png) | ![Main dark](docs/images/shots/main-dark.png) |

**Every theme stays one menu away — including Tahoe:**

![Theme menu](docs/images/shots/theme-menu-dark.png)

> The screenshots above are design mockups rendered from the theme's real token values
> and its real icon set (`crates/app/assets/themes/tahoe.toml`), so the colours are exact.
> For the running application, build and open **View → Theme → Tahoe**, light and dark.

## Features

- **Multi-part downloads** — splits files across connections, resumes broken transfers,
  and balances mirrors; a download's progress window shows every part as its own segment.
- **Queue with a scheduler** — as many queues as you like, each with its own speed limit,
  start time or dial-up-hours rules; the toolbar's queue buttons start and stop them.
- **Link grabber** — paste a page and it lists every file, filtered by type, mask and
  size; Hugging Face and GitHub release folders are understood natively.
- **Video downloads** — YouTube and over a thousand sites through yt-dlp, qualities and
  audio tracks picked in one window, playlists listed one by one.
- **BitTorrent** — magnets and .torrent files, per-file picking, seeding with share
  ratios and a piece map in the details.
- **Site login and authorization** — saved logins, cookies and passwords per site, with
  the system keyring where there is one.
- **Adblocker** — hosts-list filtering of banners and trackers inside every download.
- **Android app and Web UI** — the phone lists, adds and steers downloads; a browser
  reaches the same over HTTPS.
- **Every screen themable** — nine built-in themes from Classic to Tahoe, theme files
  (TOML/JSON), Base16 and pywal colour schemes, plus the system's own colours.

## Build

MDM builds with Rust (MSRV in `Cargo.toml`) on Windows for the desktop app; the Android
app builds with the Android SDK and NDK through cargo-apk/xbuild.

```bash
# the desktop app
cargo run -p mdm-app

# everything: engine, CLI, tests
cargo build --workspace
cargo test  --workspace
```

The workspace is organised by crate: `crates/app` (the GUI), `crates/engine` (the
downloader), `crates/aria2`, `crates/adblock`, `crates/android`, `crates/cli` and more —
see each crate's README for its own part.

## Themes

| | | |
|---|---|---|
| **Tahoe** | **Aqua** | **Aero** |
| the Mac's design language, light and dark | Mac OS X | Windows 7's glass |
| **Luna** | **Metro** | **Adwaita** |
| Windows XP | Windows 8's flat look | GNOME |
| **Breeze** | **Emerald** | **High contrast** |
| KDE Plasma | a white canvas, emerald fills | black and white, strong edges |

Pick one under **View → Theme**, drop a `.toml` or `.json` theme file into the themes
folder (**View → Theme → Add a theme file…**), or follow your wallpaper with pywal.
The format is documented in `docs/` and `crates/app/assets/themes/` holds all nine.

## License

MDM is free software; see `LICENSE` for the permissions and the notices you must keep.
The Tahoe icon set is licensed in
`crates/app/assets/themes/tahoe/icons/LICENSE`.
