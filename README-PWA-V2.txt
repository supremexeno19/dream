HANDA FIT PRO V2 — PWA UPGRADE

This package is based on your uploaded dream-main.zip source. It preserves the
existing fitness plans, GPS run tracker, workout timers, training log, stats,
badges, weather advice, Spotify player, and local backup.

V2 improvements:
- Update-aware service worker with an in-app "Update available" prompt.
- Update is applied only when the user taps "Update now".
- Automatic service-worker update checks when the app opens and returns to the foreground.
- Manual light / dark / system theme preference.
- Install button when the browser supports the install prompt.
- Training-log CSV export alongside the existing JSON backup / restore.
- Existing localStorage data key is retained ("handa-fit-pro") so same-origin
  saved training data remains available after updating.

PUBLISH TO GITHUB PAGES
1. Extract this ZIP.
2. Open https://github.com/supremexeno19/dream
3. Upload/replace the files in the repository root:
   index.html
   sw.js
   manifest.webmanifest
   icon-192.png
   icon-512.png
   apple-touch-icon.png
4. Keep the repository's existing README or other unrelated files if desired.
5. Commit to the main branch and wait for GitHub Pages to deploy.
6. Open https://supremexeno19.github.io/dream/ while online.

IMPORTANT
- Replace BOTH index.html and sw.js. Replacing only one will not enable all V2
  features.
- Keep the app under the same GitHub Pages URL (/dream/). The saved data is
  stored in this browser on this device; the update does not migrate it to a
  different browser/device.
- The update prompt appears after the new service worker is downloaded and
  installed. It may take a reload or reopening the app for the browser to
  discover the deployment. The user can tap "Update now" to activate it.
- Offline access is limited to cached app-shell files. Live weather, GPS map/
  location services, Google Fonts and Spotify require internet and/or browser
  permissions.
- The app does not send background push notifications. The update prompt is
  shown while the app is open or reopened and online.
- Confirm current recruitment fitness standards with the relevant agency;
  in-app standards are labelled as reported guidance, not guaranteed official
  requirements.
