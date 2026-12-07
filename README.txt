HANDA FIT PRO — PWA FILES

Your current index.html already includes:
- <link rel="manifest" href="manifest.webmanifest">
- icon-192.png and apple-touch-icon.png references
- service worker registration for sw.js

This package supplies the missing PWA files. Upload ALL files in this folder
into the ROOT of the existing GitHub repository:
https://github.com/supremexeno19/dream

Keep the existing index.html. Do not replace it.

After committing to the main branch, wait for GitHub Pages to redeploy, then
open https://supremexeno19.github.io/dream/ in Chrome. Reload once or twice.
For Android Chrome, use the browser menu > Install app (or Add to Home screen).

Offline note: the app shell and same-origin files are cached. Spotify embeds,
Google Fonts and live weather/network-powered features still require internet.
The first visit must be online so the service worker can install and cache files.
