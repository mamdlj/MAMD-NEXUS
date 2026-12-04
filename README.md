# MAMD NEXUS

**Personal Command Center** — a Persian-first, mobile-friendly workspace for study, development, gaming, cloud projects, and personal productivity.

## Live preview

After GitHub Pages is enabled, open:  
https://mamdlj.github.io/MAMD-NEXUS/

If Pages is not enabled yet: **Settings → Pages → Deploy from a branch → Branch: main → Folder: /(root) → Save**.

## Features

- Persian RTL dashboard with responsive mobile navigation
- Study workspace with a 25-minute focus timer
- Personal task list with completion progress
- Project manager: add projects, save links, update status, and remove entries
- Notes saved automatically in the current browser
- JSON backup and restore for tasks, notes, and projects
- Installable PWA support on compatible browsers
- Offline app shell through a service worker
- Custom app icon and manifest
- Quick links to selected MAMD GitHub projects
- No build tools, framework, or server required

## Run locally

Open `index.html` in a browser. PWA installation and offline caching require HTTPS or localhost; GitHub Pages provides HTTPS.

## Data and privacy

Tasks, notes, and projects are stored in the browser's `localStorage`. They are not uploaded to a server and do not automatically sync between devices. Use **Projects → Backup and restore** to export a JSON backup before changing devices or clearing browser data.

## Main files

- `index.html` — app interface and client-side features
- `manifest.json` — installable app metadata
- `sw.js` — offline cache
- `icon.svg` — app icon

---
Made with curiosity by **MAMD**.
