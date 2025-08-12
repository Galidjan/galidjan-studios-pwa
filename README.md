# Galidjan Studios — PWA (Installable)

This is a minimal, ready-to-deploy Progressive Web App for Galidjan Studios.

## How to run locally
Open `index.html` with a static server (service workers require http:// or https:// even locally).
- Python: `python3 -m http.server 8080`
- Node: `npx http-server -p 8080`

Then open http://localhost:8080 and check:
- Manifest detected (Chrome devtools > Application)
- Service Worker registered
- "Install App" button appears (on Android/desktop Chrome when eligible)

## Deploy (pick one)
**Netlify (easiest)**
1. Drag-and-drop the folder into Netlify "Sites".
2. Ensure the site is served over HTTPS (default).

**Vercel**
1. `vercel` in this folder (or import via UI).
2. Use the included `vercel.json`.

**Firebase Hosting**
1. `firebase init hosting` (select this folder).
2. `firebase deploy`.

## iOS Install (Safari)
Share icon → "Add to Home Screen".

## Android Install (Chrome)
You should see "Add to Home screen" or use the Install button if shown.
