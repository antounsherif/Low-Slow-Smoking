# Antoun's Smokehouse

Low & slow planner for the Oklahoma Joe's Longhorn Reverse Flow offset smoker. Pick the cook, weight and when you want to eat; it counts back to when to light the fire, with rub amounts, fuel, and illustrated step cards with timers. Installable on iPhone as a home screen app.

## Install on iPhone
1. Open the GitHub Pages link in **Safari**.
2. Tap **Share → Add to Home Screen → Add**.
3. Open it once while online so it's cached for offline use.

## Updating
1. Bump `APP_VERSION` in `index.html` and `VERSION` in `sw.js` to the next version (e.g. `1.0` → `1.1`, and `v1.0` → `v1.1` in sw.js).
2. Add release notes at the top of `RELEASES` in `index.html`. They show once as a "What's new" screen.
3. Open the app while online: tap "New version ready", then see the release notes.

See `CLAUDE.md` for the full checklist.

## Files
- `index.html`: the whole app
- `manifest.webmanifest`: app name, icon, full-screen mode
- `sw.js`: offline cache and update check
- `CLAUDE.md`: release checklist and design rules
- `icons/`: smoker logo icons
