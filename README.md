# Health

A private, mobile-first health log: labs, scans and reports, blood pressure, and fitness. **Your data stays on your device** (browser IndexedDB). Nothing is uploaded, and this repository contains the app code only — no health data.

**Live app:** https://danneghi.github.io/health/

## Add to your iPhone Home Screen

1. Open the live app in Safari.
2. Tap Share, then **Add to Home Screen**, then **Add**.

## Features

- **Labs** — enter results by hand with unit, reference range, date and source; low/high flags; trend chart per test; attach the PDF report
- **Scans & reports** — type, date, key result (e.g. calcium score), notes, attached PDF or image
- **Blood pressure** — manual entry, CSV import (forgiving column matching), trend chart, 7- and 30-day averages, AHA category colors
- **Fitness & vitals** — import Health Auto Export JSON/CSV (steps, active energy, resting heart rate, weight, workouts, blood pressure)
- **Dashboard** with alerts for Stage 2 / crisis blood pressure and out-of-range labs
- **Backup & restore** — one JSON file including attached files
- Optional passcode: a *privacy screen*, not encryption

## Privacy rules for this repo

Never commit health data, lab files, scan reports, or backup files. Backups are named `health-backup-*.json` and are git-ignored.

Static site, no build step, no service-worker caching of data (the service worker caches only the app shell).
