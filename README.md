# Watchlist

A clean, fast, single-file YouTube watchlist web app for saving, tagging, scheduling, and previewing videos—stored entirely in your browser with zero backend or build step.

**Live Demo:** [youtube-watchlist.pages.dev](https://youtube-watchlist.pages.dev/)

---

## Features

- **Flexible Video Input** — Paste any YouTube URL (`watch?v=`, `youtu.be/`, `/shorts/`, `/live/`, `/embed/`) or an 11-character video ID. Supports batch-pasting multiple links at once with automatic duplicate detection.
- **Automatic Metadata** — Fetches video title, channel name, and thumbnail automatically via `noembed.com`, with graceful thumbnail fallbacks.
- **In-App Video Preview** — Watch videos directly in a clean modal player with configurable autoplay and a quick link to open on YouTube.
- **Tags, Notes & Details** — Edit video titles, organize with `#tags`, attach personal notes, and copy video URLs.
- **Watch-By Scheduling** — Set target watch dates with one-click presets (**Today**, **Tomorrow**, **Weekend**) or a custom date, with **Overdue**, **Today**, and **Tomorrow** status badges.
- **Search, Filter & Sort** — Filter by **All**, **Unwatched**, **Watched**, **Scheduled**, **Starred**, or by `#tag`. Search across titles, channels, tags, and notes, and sort by newest, oldest, title, due date, recently watched, or starred first.
- **Customizable Layout** — Switch between **Grid** and **List** views, choose **S / M / L** container sizes, and toggle **Light / Dark** themes (defaults to your system preference).
- **Bulk Select Mode** — Select multiple videos to mark watched/unwatched, star, or remove in one action, with **Undo** support on deletions.
- **Import & Export** — Back up or transfer your watchlist as JSON (file download or clipboard), or import via drag-and-drop `.json` / pasted URLs using **Merge** or **Replace** mode.
- **100% Client-Side** — Everything persists locally in `localStorage` (`ytWatchlist.v3.videos` and `ytWatchlist.v3.prefs`), keeping your watchlist private.

---

## Keyboard Shortcuts

| Key | Action |
| --- | --- |
| `/` | Focus search |
| `n` | Focus new video input |
| `t` | Toggle light/dark theme |
| `g` | Toggle grid/list layout |
| `s` | Toggle select mode |
| `a` | Select / deselect all (in select mode) |
| `Esc` | Close open modal or exit select mode |
| `?` | Show keyboard shortcuts |

---

## Getting Started

Because the entire app lives in [`index.html`](index.html), no installation or build tools are required.

1. **Use the hosted version:** Visit [youtube-watchlist.pages.dev](https://youtube-watchlist.pages.dev/).
2. **Or run locally:**
   ```bash
   git clone https://github.com/akshdeepsingh7/Youtube-Watchlist.git
   cd Youtube-Watchlist
   ```
   Open `index.html` directly in your browser or serve it with any static file server (e.g., `npx serve .` or `python -m http.server`).

---

## Tech Stack

- **HTML5 & Vanilla JavaScript** — Zero-dependency single-file architecture
- **Tailwind CSS** (CDN) — Responsive UI and dark mode styling
- **Geist & Inter** (Google Fonts) — Typography
- **noembed.com** — Client-side YouTube metadata lookup
- **Cloudflare Pages** — Static hosting
