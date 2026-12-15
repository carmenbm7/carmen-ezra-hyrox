# Carmen & Ezra | HYROX Journey — v11

Publish these extracted files at the **root** of your existing GitHub Pages repository `carmen-ezra-hyrox`. Do not upload the ZIP itself.

## What's new

- **Training calendar**: reschedule the three workouts to different days within the same plan week. Changes are shared within the current browser profile and preserved in JSON backup files. Strength and running progression are still based on logged results, not dates alone.
- **Adaptive running stages**: Carmen and Ezra each get personal run/walk stages. A stage advances only after both an upper-day run and lower-day run in a training week have sufficiently long logged durations and are marked **comfortable**. Flexible sessions and weeks never advance the stage.
- **Training insights**: load trends, running-distance trends, weekly consistency, and per-person personal records. These are descriptive statistics over completed sets, not predictions.
- **Workout logbook**: optional easy-running feedback, draft autosave, previous performance, set checklists, automatic record notifications, optional rest timer (already available in v10).
- **Weekly check-in**: current and prior week's sessions, running distance, mobility and next-week squat target.
- **Mobility suggestions** based on next incomplete scheduled workout.
- **All prior v10 features preserved**, including flexible workouts/weeks, CSV import, Body Metrics, Coach, and your v7 thruster illustration.

## Important constraints

- Data remains in your device's localStorage. Publishing on GitHub Pages **does not sync data** across phones or provide user accounts.
- A secure shared database and login (e.g. Supabase with RLS) still require creating an external project, access rules, and user accounts. No health data or credentials should be committed to a public repository.
- Body metrics are not protected by a login on a shared device; the profile switch is only a display filter.
- Before each update, **export a JSON backup** from Import & backup.
- The version change updates the offline cache name so the new app shell is downloaded after refreshing.
- Running stages are conservative: set a stage by finishing both weekly run/walk finishers and selecting `Comfortable` in the workout logbook. Existing CSV running logs without feedback do not automatically advance stages.
- Exercise diagrams are unchanged. Only the original thruster illustration is provided in the Coach.
- Plan week scheduling stays within Monday–Sunday to avoid miscounting completed strength sessions.

## GitHub Pages

1. Extract the archive.
2. Upload **all extracted contents** into the root of your existing public GitHub repository, replacing same-name files (e.g. `index.html`, `sw.js`). Preserve the `icons` and `assets` folders.
3. Commit, then check `Settings → Pages` for publishing status.
4. Open your existing Pages URL on your phone. If the previous version is cached, refresh/reopen. Do not clear site data unless you have a verified backup.

## Files

- `index.html`: complete self-contained interface and embedded thruster figure.
- `sw.js`: offline shell caching; version 11.
- `manifest.webmanifest`, `icons/`: installable web-app assets.
- `assets/`: existing thruster illustration files maintained for compatibility.
- `.nojekyll`: GitHub Pages configuration.
