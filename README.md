# KRIPAK Fitness
An independent, responsive web adaptation of an earlier workout journal concept. The previously built React Native project was partially recovered from its original development history (11 source/configuration files), but its original project folder was deleted. This repository contains a newly implemented web version, **not an exact restoration of the former app**.

## Run locally
No dependencies or build step. Serve this folder with Python if already installed:

    python -m http.server 8000

Open http://localhost:8000 in your browser.

## Features
- A mobile-friendly training journal and focused brand landing.
- Log exercises, sets, repetitions and weight; example groups provide editable entries, not a workout program.
- Session totals and seven-day volume visualization derived exclusively from saved logs.
- View and delete sessions, export the journal as JSON.
- Browser localStorage only. No accounts, trackers, backend, cloud sync or external network requests.

The site starts empty. No actual personal data or old chat records are included. Your journal lives in your browser on your device; clearing browser storage deletes its data. Export manually if you want a portable backup. The entries, figures and formulas are illustrative journal features, not medical advice, health claims or training prescriptions.

Original concept and retained mechanics: workout sessions, sets/reps/weight and the arithmetic for exercise volume. All web source and artwork here were newly written for this public adaptation. No third-party imagery, fonts, original private project files, or external packages are bundled.


## Validation
Tested in an isolated Brave browser at desktop 1440×900 and mobile widths 375px and 768px: template selection, editing entries, volume arithmetic, saving, reload persistence, analytics, exporting JSON, and deleting a session. No script errors or external requests were observed in the desktop flow; no horizontal overflow was detected at the tested sizes. This is a portfolio journal, not a native app package.
