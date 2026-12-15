# Carmen & Ezra | HYROX Journey — v13 (collapsible exercise log)

Version 13 preserves the forest/sage colour palette from Version 12 and makes the workout logbook much easier to navigate on a phone.

## What's new

- **Exercises start minimized** after loading a workout template: only the exercise name, the next set's planned weight/reps or distance/time, and a live `completed / total` count are displayed.
- **Tap any exercise** to expand the individual editable sets. Tap it again to minimize it.
- **Expand all** / **Minimize all** buttons allow quick navigation through long sessions.
- Set weights, reps, times, effort, checkboxes, **Add set**, **Form tips**, and **Remove** still work exactly as before.
- Completing a set updates the exercise's completion indicator even after you minimize the card.
- Adding a new exercise (or another set to an existing one) automatically expands that exercise so you can edit it.
- Collapsing cards changes only the display, never the saved workout data or progression recommendations. Auto-saved draft data remains compatible with Version 12.

## Updating GitHub Pages

1. Export a JSON backup from **Import & backup** first if you have recorded workouts.
2. Extract this ZIP and upload the **contents** to your existing `carmen-ezra-hyrox` repository root. Replace the old files (especially `index.html` and `sw.js`).
3. Commit changes. Your existing GitHub Pages URL remains the same. An installed app may require reopening because of its offline cache.

**Important:** Workout and body-metric records are still stored locally in each browser; GitHub Pages does not sync them between phones. Don't add personal workout CSVs, Samsung Health exports, private measurements or keys to the public repository.
