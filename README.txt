STILLROOM V4 — PYQ PRACTICE ROOM

Files:
- index.html: the Stillroom app
- manifest.webmanifest, sw.js, icon.svg, icon-192.png, icon-512.png: installable PWA support

NEW IN V4:
- PYQ Practice Room for SSC CGL, SSC CHSL and SSC CPO
- Metadata fields for 2011–2025, exam, tier/paper, subject, topic, shift/source
- Add individual MCQs with four options, correct answer and explanation
- Import a JSON question bank (use the in-app sample template)
- Filter saved questions, run practice sessions, see score and accuracy
- Question bank and attempt history are included in Stillroom backup/restore
- Links to external PYQ archives are included in the app

IMPORTANT:
The app does not bundle a complete 15-year question corpus. It links to external archives and provides an import/practice system for question sets you have the right to use. Archive coverage and answer-key verification vary by year and exam. Check each source's status before treating an answer as official.

INSTALL:
For PWA installation and offline shell caching, host the extracted folder on HTTPS (or localhost). Opening index.html directly as a file will still run the basic app, but service worker installation/offline caching will not work.

DATA:
Planner data is stored locally in the browser on that device. Export a backup regularly before clearing browser data or changing devices.
