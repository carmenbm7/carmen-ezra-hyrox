# Carmen & Ezra | HYROX Journey — v7

A mobile-friendly workout tracker and movement-coaching library for two athletes.

## What's fixed in v7
- **Fixed broken Coach images.** Both thruster illustrations are embedded directly in `index.html`, so they appear even when you open the HTML file alone or without the `assets/` folder.
- Refreshed the service-worker cache to v7 so the updated page can replace the prior version.
- The original image assets are still included in the ZIP for reference, but are no longer required by the HTML or offline shell.

## Features retained from v6
- **Coach:** Anatomical-style thruster sequence and muscles-worked reference from our original design illustration.
- **CrossFit's nine foundational movements** plus widely used gymnastics, weightlifting, HYROX and gym strength exercises.
- **Scaling cards:** Easier movement options, reasons, practice targets and buttons to add a scaled exercise to the Logbook.
- **Strict pull-up pathway:** Four milestones with suggestions for two short weekly practice sessions. Carmen and Ezra each have their own progress and practice ticks.
- Useful text guidance and links to official CrossFit movement demonstrations; no misleading stick figures.
- All existing dashboard, 12-week workout plan, editable sets, body metrics, CSV preview/import and JSON exports stay intact.

## Uploading to GitHub Pages
Upload the **contents** of this folder to the ROOT of your existing GitHub Pages repository (index.html at the top level) and commit. Replace existing files with matching names. Keep the `icons/` folder intact. The `assets/` folder is optional in v7 because both images are now inside `index.html`. GitHub Pages should remain configured to deploy from main branch / (root).

**Back up first:** Export a JSON backup from the app before replacing the site files. Workout data and pull-up milestones stay in your local browser; hosting does not sync data across devices.

## Training note
The Coach contains general guidance, not a movement assessment. The anatomy-style artwork is illustrative and cannot establish correct form for any individual. Always use an appropriate load; seek live coaching for unfamiliar technical lifts and gymnastics.

## Privacy
Do **not** upload your workout CSV, Samsung Health export, local-storage backup or other personal metrics to a public GitHub repository. The website itself contains no personal data. GitHub Pages hosting is public even though browser-stored workouts remain local.

## If the old page persists
After committing new files, reopen your GitHub Pages link and refresh (or close and reopen the installed app). On some phones, the installed PWA may need its site data/cache refreshed; first export a JSON backup because clearing site data can erase locally stored workouts.
