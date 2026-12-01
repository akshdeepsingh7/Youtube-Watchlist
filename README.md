<div align="center">

# Watchlist

**A fast, distraction-free YouTube watchlist that lives in a single HTML file.**  
Save videos, organize with tags & notes, schedule watch dates, and preview in-app—100% client-side with zero backend or build step.

[![Live Demo](https://img.shields.io/badge/demo-youtube--watchlist.pages.dev-1c1917?style=for-the-badge&logo=cloudflarepages&logoColor=white)](https://youtube-watchlist.pages.dev/)
[![GitHub](https://img.shields.io/badge/github-Youtube--Watchlist-1c1917?style=for-the-badge&logo=github&logoColor=white)](https://github.com/akshdeepsingh7/Youtube-Watchlist)
[![Single File](https://img.shields.io/badge/architecture-single--file_HTML-57534e?style=for-the-badge)](index.html)
[![Zero Backend](https://img.shields.io/badge/storage-localStorage-57534e?style=for-the-badge)](#privacy--storage)

</div>

---

## Why Watchlist?

- **No account required** — Your queue stays in your browser (`localStorage`), not on someone else's server.
- **Instant & portable** — The entire app is [`index.html`](index.html). Open it locally or use the [hosted version](https://youtube-watchlist.pages.dev/).
- **Built for actually watching** — Schedule videos for *Today*, *Tomorrow*, or the *Weekend*, track overdue items, and keep notes on why you saved them.

---

## Features

### Capture & Preview
- **Universal YouTube Parsing** — Paste standard `watch?v=`, `youtu.be/`, `/shorts/`, `/live/`, `/embed/`, `/v/` URLs, or raw 11-character video IDs.
- **Batch Add** — Paste multiple links or IDs separated by spaces, newlines, commas, or semicolons; duplicates are automatically skipped.
- **Auto Metadata** — Fetches title, channel name, and thumbnail via `noembed.com` with automatic `i.ytimg.com` and SVG fallbacks.
- **In-App Preview Modal** — Watch videos without leaving your queue, with configurable autoplay and a direct link to YouTube.

### Organize & Prioritize
- **Watch-By Scheduling** — Pick a date or use quick presets (**Today**, **Tomorrow**, **Weekend**). Cards surface **Overdue**, **Today**, and **Tomorrow** badges, and the header tracks your overdue count.
- **Tags & Notes** — Edit titles, add `#tags` (clickable on cards and in the tag bar), and write personal notes.
- **Instant Search & Filters** — Filter by **All**, **Unwatched**, **Watched**, **Scheduled**, **Starred**, or `#tag`, while searching across titles, channels, tags, and notes.
- **Flexible Sorting** — Sort by **Newest**, **Oldest**, **Title**, **Due date**, **Recently watched**, or **Starred first**.

### Views & Bulk Actions
- **Grid & List Layouts** — Toggle between card grid and compact list views.
- **3 Container Sizes** — Switch between **S**, **M**, and **L** card densities.
- **Light & Dark Themes** — Automatically follows your system theme on first visit, with a manual toggle.
- **Select Mode & Undo** — Batch-select videos to mark watched/unwatched, star, or remove, with an **Undo** toast for accidental deletions.

### Data Portability
- **Export** — Download your watchlist as `watchlist-YYYY-MM-DD.json` or copy the JSON directly to your clipboard.
- **Import** — Drag and drop a `.json` file, pick a file, or paste JSON / YouTube URLs in **Merge** (skip duplicates) or **Replace** mode.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :---: | :--- |
| `/` | Focus search bar |
| `n` | Focus new video input |
| `t` | Toggle light / dark theme |
| `g` | Toggle grid / list layout |
| `s` | Toggle select mode |
| `a` | Select or deselect all *(in select mode)* |
| `Esc` | Close active modal or exit select mode |
| `?` | Open keyboard shortcuts reference |

---

## Getting Started

### Option 1: Use Online
Open **[youtube-watchlist.pages.dev](https://youtube-watchlist.pages.dev/)** in any modern browser.

### Option 2: Run Locally
```bash
git clone https://github.com/akshdeepsingh7/Youtube-Watchlist.git
cd Youtube-Watchlist
```
Then open [`index.html`](index.html) directly in your browser, or serve it locally:
```bash
npx serve .
# or
python -m http.server 8080
```

---

## Privacy & Storage

- All watchlist entries and UI preferences are stored locally in your browser under `ytWatchlist.v3.videos` and `ytWatchlist.v3.prefs` (with automatic migration from legacy `v2` keys).
- External requests are only made to load fonts (`fonts.googleapis.com`), Tailwind CSS (`cdn.tailwindcss.com`), video metadata (`noembed.com`), thumbnails (`i.ytimg.com`), and the YouTube embed player (`youtube.com/embed/`) when previewing.

<details>
<summary>Exported JSON format</summary>

```json
[
  {
    "originalUrl": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
    "title": "Video Title",
    "channel": "Channel Name",
    "thumbnail": "https://i.ytimg.com/vi/dQw4w9WgXcQ/hqdefault.jpg",
    "watched": false,
    "scheduledDate": "2026-12-05",
    "notes": "Why I saved this video",
    "tags": ["learning", "tech"],
    "starred": true,
    "addedAt": 1733059200000,
    "watchedAt": null
  }
]
```

</details>

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Structure & Logic** | HTML5, Vanilla JavaScript (ES6+) |
| **Styling** | Tailwind CSS (CDN), Custom CSS transitions |
| **Typography** | Geist & Inter (Google Fonts) |
| **Metadata API** | `noembed.com` |
| **Hosting** | Cloudflare Pages |
