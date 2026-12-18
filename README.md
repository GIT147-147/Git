# HB Code Studio

Offline-ready Biometric Pulse Identity web app (PWA) with a standalone Admin Console.

## Structure
- `index.html` — Generator, Scanner & My Codes (`You`)
- `admin.html` — Standalone Admin Console (SHA-256 PIN + rate limit + JSON export/import)
- `manifest.json` & `sw.js` — PWA offline caching & install support
- `.github/workflows/pages.yml` — Automated GitHub Pages deployment

## Deploy to GitHub Pages
1. Push this repository to `main`.
2. In GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. Change `ADMIN_PIN_HASH` in `admin.html` to your own SHA-256 hash before going public.
