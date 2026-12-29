# Training HQ — MVP

A responsive, installable progressive web app for tracking strength sessions, BFT attendance, check-ins and rest timers.

## Run locally
Because service workers require localhost or HTTPS, serve this folder with any static web server. For example:
`python -m http.server 8000`
Then visit `http://localhost:8000`.

## Install on iPhone
1. Deploy the folder to GitHub Pages (workflow included).
2. Open the deployed URL in Safari.
3. Tap Share → Add to Home Screen.

## Current MVP features
- Responsive light editorial interface.
- Weekly training ledger with planned/completed/modified/rest/skipped states.
- Workout builder with editable exercise, sets, reps and load.
- Rest timer with 60/90/120-second presets, pause/resume/reset.
- Workout and daily check-in history.
- Setup fields and JSON export backup.
- Service worker cache for offline app shell.

## Important limitations
- Data is stored in browser localStorage on this device/browser. It is not cloud-synced and may be lost if browser storage is cleared.
- Timer works while the app is open; background/lock-screen alarms are not guaranteed.
- BFT schedule is not integrated. Enter actual sessions manually.
- This is a training log and planning MVP, not medical advice or a validated injury-management tool.
