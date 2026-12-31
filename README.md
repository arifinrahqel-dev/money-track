# MoneyTrack v1.6 — PWA package

This package contains the MoneyTrack v1.6 single-page application plus the minimum files needed to make it installable as a Progressive Web App (PWA) when hosted over HTTPS.

## Files
- `index.html` — MoneyTrack v1.6 application
- `manifest.webmanifest` — app name, icon, scope, and standalone display settings
- `sw.js` — basic app-shell caching for repeat/offline launch after the first successful visit
- `icons/` — 192px and 512px app icons

## Publish with GitHub Pages
1. Create a new GitHub repository, for example `moneytrack`.
2. Upload every file and folder in this package to the repository root (not the ZIP itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait until GitHub Pages displays the public site URL. Open that URL on the phone.

## Install on a phone
- Android: open the public HTTPS URL in Chrome, then use the browser menu's **Install app** or **Add to Home screen** option when offered.
- iPhone: open the public HTTPS URL in Safari, tap **Share**, then **Add to Home Screen**.

## Important data notes
- This is still a local-first prototype. Transactions are stored in the browser's LocalStorage on each device/browser profile.
- Data does not sync between laptop and phone. A hosted URL does not add accounts or cloud storage.
- A deployment on a new HTTPS origin has a separate LocalStorage area from the local HTML file. Export/backup important data before switching.
- The service worker caches the app shell for repeat/offline launch. It does not implement server push notifications or background transaction sync.
- Daily reminders in the current app require the page to remain open. Push notifications while the app is closed need a push server and subscription handling, which are not included here.

## Update
Replace `index.html` and related assets in the repository with the newer release. Change the `CACHE_NAME` in `sw.js` when releasing a new app-shell version so existing clients fetch the new files.
