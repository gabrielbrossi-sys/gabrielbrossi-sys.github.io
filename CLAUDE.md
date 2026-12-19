# gabrielbrossi-sys.github.io — personal projects site

This repository is the owner's GitHub Pages user site: https://gabrielbrossi-sys.github.io/
Each project lives in its own folder and is served at https://gabrielbrossi-sys.github.io/<folder>/.
- `index.html` (root): home page listing the projects. Add a card for every new project folder.
- `.nojekyll`: serve files as-is (no Jekyll build).
- Pages deploys from the `main` branch, root folder. Pushing to `main` redeploys in 1–2 minutes.
- To retire a project, delete its folder and its card. Never delete the repository: that takes down every project.
- New projects: small, dependency-free static web apps (HTML/CSS/JS) that work well on iPhone, installable via
  Safari → Share → Add to Home Screen. Use relative paths so they work inside a subfolder.

---

# Project: dashboard/

A personal dashboard (weather, stocks, news) built as a Progressive Web App (PWA).
The owner uses it on an iPhone via Safari → Share → Add to Home Screen.

## Hosting
- Live at https://gabrielbrossi-sys.github.io/dashboard/ (files in the `dashboard/` folder).
- No build step: plain static files, no dependencies, no framework.

## Files (in `dashboard/`)
- `index.html`: the entire app (HTML + CSS + JS inline). Sections: header/greeting, weather card, stock watchlist, news with category tabs, settings bottom-sheet.
- `manifest.json`: PWA name, colors and icons.
- `sw.js`: service worker. Network-first for the app's own files (offline fallback); API calls are never cached. Bump `CACHE` (e.g. `dash-v2`) if the list of cached files changes.
- `icon-180.png` (apple-touch-icon), `icon-512.png`: generated with Python/PIL.

## Data sources (all called directly from the browser)
- Weather: Open-Meteo `api.open-meteo.com/v1/forecast` and `geocoding-api.open-meteo.com` (no key).
- Reverse geocoding for the city name: `api.bigdatacloud.net/data/reverse-geocode-client` (no key).
- Stocks: Finnhub `/api/v1/quote`. News: Finnhub `/api/v1/news?category=general|forex|crypto|merger`.
  Free Finnhub API key is entered by the user in Settings and kept only in the phone's localStorage. Never commit a key.
  The free tier allows about 60 calls/min; each refresh makes one call per ticker plus one for news.

## User settings
Stored in `localStorage["dash"]`: `apiKey`, `tickers` (default AAPL, MSFT, NVDA, GOOGL, AMZN, SPY), `city` (blank = GPS),
`units` (`imperial`/`metric`), `name` (greeting), `newsCat`.

## Behavior
- Refreshes on open, when returning to the foreground (if more than 2 min since the last refresh), and every 5 min while visible.
- Follows the iPhone's dark/light mode; respects safe-area insets for the notch/home bar.
- The market open/closed label uses NYSE hours in America/New_York and ignores holidays.

## Working on it
- Test locally: `python3 -m http.server` in the repository root, then open /dashboard/, then load it in a mobile-sized browser (e.g. Playwright's `devices['iPhone 15 Pro']`).
  The owner tests on a real iPhone after pushing.
- Keep the app a single dependency-free `index.html` unless there's a strong reason not to.
- The owner works mostly from their iPhone. GitHub settings (Pages, visibility, app access) must be changed in Safari with
  "Request Desktop Website", not in the GitHub mobile app. Give step-by-step phone instructions.
