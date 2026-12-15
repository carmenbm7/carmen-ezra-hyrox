# Carmen & Ezra | HYROX Journey - v10

## New: Mobility tab

- 7 guided routines: leg-day warm-up, upper-body warm-up, HYROX warm-up, knee support, posture and upper back, flexibility and recovery, hip and ankle mobility.
- 23 documented mobility exercises, with technique tips, starter doses and easier options. Search and filter by area (knees, posture, flexibility, hips, ankles, shoulders).
- Tick exercises when completed, optionally customize a routine, and save actual minutes and notes separately for Carmen and Ezra.
- Dashboard shows weekly and monthly mobility activity. Mobility is optional and is not counted toward the three core gym sessions.
- Saved mobility sessions are included in JSON backup and merge, and can be deleted individually.
- All older features retained, including the thruster image and movement coach.

## Publishing

Upload all files from this archive into the **root** of your existing `carmen-ezra-hyrox` repository, replacing files with matching names. Keep `index.html`, `sw.js`, `manifest.webmanifest`, `.nojekyll`, and the `icons` directory. This is v10 of your existing project, not a new repository.

**Before updating:** export a JSON backup from the app. Published static files do not contain or sync your personal data; workouts and measurements remain in each browser.

## Safety

This is general educational exercise content, not individualized rehabilitation for knee problems. Stop painful movements. Seek professional assessment for ongoing knee pain, swelling, locking, instability or recent injury. Perform active movements before workouts, and use gentle stretches and slower holds in recovery routines.

## Sources informing the written routines

- American Academy of Orthopaedic Surgeons: https://orthoinfo.aaos.org/en/recovery/knee-conditioning-program/
- NHS gentle flexibility: https://www.nhs.uk/live-well/exercise/flexibility-exercises/
- American Heart Association: https://www.heart.org/en/healthy-living/exercise-and-physical-activity/staying-motivated/stretches-for-exercise-and-flexibility/

## Privacy

Do not commit Samsung Health CSVs, workout exports, backup JSON or other personal body metrics to GitHub. GitHub Pages serves a public website; data is kept in local browser storage until a secure shared backend is added.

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
\n\n## Version 9 — live strength recommendations and usability\n\n- **Dynamic** training targets by athlete, exercise and week. The website replays logged workouts from the chosen Week 1 start date, with per-person reps, weight and effort. Nothing increases without a successful completed session. After two misses it offers a small reset. Version 10 removes mandatory lighter weeks; see details below.\n- Logbook stores independently edited and ticked sets and now auto-saves a partially entered workout locally; previously entered data is preserved under the same `tandem-training-v1` key.\n- Last performance appears in each exercise card, alongside an optional 60/90/120-second rest timer.\n- Dashboard has this week's review and a personal records summary.\n- **Limitations:** Recommendations use simple, conservative rules, not a medical assessment or an AI coach. The programme is still 12 weeks; the beginner running targets and HYROX station load progression remain planned rather than self-adjusting. Auto-save and all workout data remain specific to the browser/device; GitHub Pages does not sync.\n- Back up your JSON before upgrading. No private health data is bundled with this release.\n

## Version 10 - flexible weeks without mandatory deloads

- Weeks 4, 8 and 12 are **no longer automatic recovery weeks**, across strength, running and HYROX planning. Running and HYROX targets are revised to continue the gradual build. All training targets remain optional and editable.
- Under Schedule, select **Carmen - easier week** or **Ezra - easier week**, separately. The selected athlete gets strength guidance about 10% lighter and one fewer set. Every workout that week still counts in workout history, but that week's training results are excluded from future strength recommendations. The next normal week resumes from the last qualifying session.
- In Logbook, mark an individual workout as **Flexible / low-energy session**; it will be recorded normally but not used to increase, hold or reduce the following strength goal. Use **Apply lighter strength options** if you want to reduce the still-unchecked strength sets.
- Every completed set from a flexible session carries `exclude_from_progression=true`, preserved in JSON backup and workout CSV export/import. Flexible-week preferences are stored per athlete in the same local dataset and merged from JSON backup files.
- Important: A flexible week (including previously saved sessions that fall within it) is ignored by the strength recommendation engine while the week remains marked flexible. Toggling it off permits any normal sessions in that week to count again, except sessions individually marked flexible.
- No automatic adjustment is based on symptoms or injury. Persistent fatigue and pain warrant extra rest and appropriate professional advice.
- Continue to export a JSON backup before updating the GitHub Pages files. No personal data is bundled with the website.
