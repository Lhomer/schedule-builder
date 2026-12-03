# Schedule Builder

Standalone, installable PWA of the schedule builder (v1.5.20). This repository holds **only the app shell** — HTML, CSS, JavaScript, icons, manifest, and service worker. It does not contain resident or student lists, emails, pager numbers, tokens, or a data sheet ID.

## Live site

https://lhomer.github.io/schedule-builder/

## How data is stored

- On first visit the app starts with an empty roster (default sites and service names only).
- After you paste the access token once (Data tab), the app loads and live-syncs the same Drive copy used by the Apps Script website. The token stays on this device only.
- **Refresh auto-fill** reads staff call, fly-ins and approved leave through that same private channel (read-only Calendar and Gmail). It does not overwrite values you typed yourself.
- **Save PDF to Drive** / **Save FINAL to Block Schedules** files a new PDF when you click (never overwrites). Finals go to Block Schedules › PGY3 › Block N, same as the other website.
- Use **Save JSON** / **Load JSON** as an extra file copy if you want one.

Edits in this app, in the Apps Script app, or from the usual automation all go to the same schedule, with the same revision checks.

## Install on a Galaxy Z TriFold (Android Chrome)

1. Open the live URL in **Chrome**.
2. Menu (⋮) → **Install app** or **Add to Home screen**. Confirm.
3. The “Schedules” icon opens full-screen (no address bar).
4. Open the **Data & sources** tab, paste the access token once, and tap **Connect**. Your existing blocks, call, rotations, leave and roster will load. If you already connected on this device, you do not need to paste the token again.

To update the shell later, republish these files; the service worker cache name changes with the app version. After an update, refresh or reopen the installed app.

## Files

| File | Role |
| --- | --- |
| `index.html` | App shell (UI + logic) |
| `manifest.json` | PWA manifest (`start_url` and `scope` are `./`) |
| `sw.js` | Service worker; caches the shell only, never schedule data |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icons |
