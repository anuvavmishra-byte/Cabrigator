# Cabrigator (standalone PWA)

Standalone Cabrigator that opens directly — no Muse login. Custom taxi icon,
installable to the home screen (standalone/full-screen), one link that you
control and can update.

## Files
- `index.html` — the whole app (UI + fare engine + local auth)
- `manifest.webmanifest` — PWA manifest (name, icons, standalone display)
- `sw.js` — service worker (offline shell, network-first updates)
- `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`,
  `apple-touch-icon.png` — taxi icons
- `.nojekyll` — lets GitHub Pages serve files as-is

## Features
- Pickup/destination type-ahead via Photon (photon.komoot.io), no API key
- Leaflet + OpenStreetMap map with pickup/drop pins and OSRM road route
  (router.project-osrm.org), straight-line fallback if routing is down
- Fare estimates segregated Bike / Auto / Cabs (Economy / Premium / XL)
  for Ola, Uber, Rapido, Namma Yatri, inDrive
- Normal / Peak / Rain / Late-night scenarios, fare breakup, cheapest verdict
- Deep links (Uber prefilled with route; others open provider site/app)
- Guest mode + local sign-up/login (localStorage, hashed password — demo only,
  no sync, no password reset; use a real auth backend for public launch)
- Saved places, history, feedback — all stored on-device

Fares are estimates from typical rate cards. Providers don't publish live
fare APIs; always confirm the live price in the provider app.

## Deploy (pick one — all free, HTTPS included, required for install)

### Netlify (easiest)
1. Go to app.netlify.com → "Add new site" → "Deploy manually"
2. Drag this whole folder in. Done — you get a `*.netlify.app` link.
3. To update: drag the folder again (same site → Deploys), same link.

### Vercel
1. vercel.com → Add New Project → import a Git repo containing this folder,
   or use the CLI: `npx vercel deploy --prod` inside this folder.
2. Framework preset: Other. No build command, output = this folder.

### GitHub Pages
1. Create a repo, push these files to the root (or a `/docs` folder).
2. Repo Settings → Pages → deploy from branch.
3. Link: `https://<username>.github.io/<repo>/`

## Install on phone
- iPhone: open link in Safari → Share → Add to Home Screen → Add.
  Opens full-screen with the taxi icon.
- Android: open link in Chrome → Install app prompt / ⋮ → Install app.

## Updating / version control
Keep this folder in a Git repo. Every improvement = commit + redeploy;
the same link always serves the latest version, and the service worker
fetches fresh HTML first so installed apps pick updates up on next open.
Bump `CACHE` in `sw.js` (cabrigator-v2, …) when icons/shell change.

## Local test
`python3 -m http.server 8000` in this folder, open http://localhost:8000
(Service workers/install need localhost or HTTPS — opening the file
directly still runs the app but won't install.)
