# ProjectTracker — 我的苗圃

A self-hosted, single-file task tracker with cloud sync via GitHub API.

## Features

- **Projects & Tasks** with subtasks, priorities, 4 status states (todo/doing/done/failed), recurring tasks, date ranges, tags
- **Multiple Views**: Focus (sticky notes), Collections (link accumulator with AI conversation badges), Task list (today/week/calendar), Project overview, Stats (daily diff, week chart, garden visualization)
- **Cloud Sync** via GitHub Personal Access Token — data stored in a `db` branch of your own repo
- **Multi-device** support with device list, conflict detection
- **Dark Mode** with one-click toggle
- **Mobile-friendly** with swipe navigation, safe-area support, PWA installable
- **Recycle Bin** for safe deletion and recovery
- **Password Protection** (client-side SHA-256)

## Quick Start

1. **Fork or clone** this repo to your own GitHub account
2. Open `index.html` and edit the config near the top:
   ```js
   const PT_REPO = "YOUR-USERNAME/ProjectTracker";  // your GitHub user/repo
   ```
3. **Deploy** via GitHub Pages, or open `index.html` locally in a browser
4. On first load, you'll be prompted to set up cloud sync with a GitHub Personal Access Token (optional — works offline too)

## Default Password

The default password is `password`. You can change it from inside the app (🔑 button, top-right).

## Tech Stack

Single `index.html` file. React 18 + Babel (loaded from CDN). No build step. Data persisted in `localStorage` + optional GitHub API sync.

## License

MIT
