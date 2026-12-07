HANDA FIT PRO — VERSION 2.1.0

This package updates the existing Handa Fit Pro GitHub Pages app while keeping its current app identity, local-storage key, workout log, plans, timers, GPS tracker, weather, Spotify player, and PWA files.

NEW IN VERSION 2.1.0
- Exercise Academy in More > Academy:
  - Step-by-step exercise demonstrations and form cues for push-ups, sit-ups, squats, planks, and running drills.
  - Common technique mistakes and easier/harder variations.
  - 8-minute warm-up and 5-minute cool-down guides.
  - Injury-prevention and stop-training safety reminders.
- Running Performance Tracker in the Run tab:
  - 1 km, 2 km, 3 km, and 3.2 km benchmark targets.
  - Target pace calculator with 400 m and kilometre splits and projected 3.2 km time.
  - Manual running-record entry and a recent-record history.
  - GPS runs saved to the existing training log also appear in running records.
- Service-worker cache version increased so installed PWAs can detect the new app files.

UPLOAD TO GITHUB PAGES
1. Download and extract this ZIP.
2. Open https://github.com/supremexeno19/dream
3. Upload the files from this package to the repository root.
4. Replace the existing index.html and sw.js when GitHub asks.
5. Keep the manifest and icon files in the root too. Do not delete unrelated repository files.
6. Commit to the main branch and wait for GitHub Pages to publish.
7. Open https://supremexeno19.github.io/dream/ online once so the installed app can check for the update.

DATA NOTES
- The existing localStorage key is retained to preserve training data on the same browser and device.
- Manual running records are saved into the existing training log as Run entries. GPS runs saved to the log also appear in the running record history.
- Local browser data is not cloud-synced. Export a backup before clearing browser data or changing phones.
- Spotify full-length playback remains subject to Spotify account, track, and device availability. Use Open in Spotify when the embedded player only offers a preview.

SAFETY
Exercise information is general education, not a diagnosis or individualized medical advice. Follow the exact fitness-test technique and standards supplied by the recruiting agency. Stop for sharp/worsening pain, chest pain, fainting, or unusual severe breathlessness and seek appropriate medical help.
