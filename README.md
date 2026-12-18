# HB Code Studio

Offline-ready Biometric Pulse Identity web app (PWA) with a standalone Admin Console and shared public database file.

## Structure
- `index.html` — Generator, Scanner & My Codes (`You`) + White/Black ink toggle + high-contrast eZ Cash modal
- `admin.html` — Standalone Admin Console (SHA-256 PIN + rate limit + JSON export/import)
- `data/hb_database.json` — Shared public database file read by laptop & mobile scanners
- `manifest.json` & `sw.js` — PWA offline caching & install support
- `.github/workflows/pages.yml` — Automated GitHub Pages deployment

## Cross-Device Scanning (Laptop → Phone)
1. Export `hb_database.json` from `admin.html` (or merge your records).
2. Commit it to `data/hb_database.json` and push to `main`.
3. Both laptop and phone scanners automatically fetch `./data/hb_database.json` in addition to `localStorage`.
