# Schedule Builder

Standalone, installable PWA of the schedule builder (v1.5.18). This repository holds **only the app shell** — HTML, CSS, JavaScript, icons, manifest, and service worker. It does not contain resident or student lists, emails, pager numbers, tokens, or a data sheet ID.

## Live site

After GitHub Pages is enabled, the app is at:

https://lhomer.github.io/schedule-builder/

## How data is stored

- On first visit the app starts with an empty roster (default sites and service names only).
- Anything you add is saved in **this device’s browser** (`localStorage`).
- Use **Save JSON** / **Load JSON** to copy a schedule between devices, or to bring in a file exported from the existing Apps Script app.
- The service worker caches the shell only, never schedule data.

Drive auto-sync is not turned on in this build. Wiring it needs a Google Cloud OAuth client (authorized JavaScript origin = this site’s HTTPS URL) created in the Google account that owns the data sheet. Until then, move data with Save JSON / Load JSON. The Apps Script web app remains the Drive-synced fallback.

## Install on a Galaxy Z TriFold (Android Chrome)

1. Open the live URL in **Chrome**.
2. Menu (⋮) → **Install app** or **Add to Home screen**. Confirm.
3. The “Schedules” icon opens full-screen (no address bar).
4. Optional: **Load JSON** and pick a file you saved from the Apps Script app so this device has the current schedule.

To update later, republish this folder; the service worker cache name changes with the app version.

## Layouts

The UI is built for the Galaxy Z TriFold’s viewports (cover ~411×960, partly unfolded ~720×792, unfolded portrait 792×1080, unfolded landscape 1080×792), as well as a regular desktop window. The cell picker is a bottom sheet on the cover screen and a side panel on wide layouts. Students already assigned that day are struck through in the picker, same as residents.

## Files

| File | Role |
| --- | --- |
| `index.html` | App shell (UI + logic) |
| `manifest.json` | PWA manifest (`start_url` and `scope` are `./`, valid on the `/schedule-builder/` Pages path) |
| `sw.js` | Service worker; caches the shell |
| `icons/` | 192, 512, and Apple touch icons |
