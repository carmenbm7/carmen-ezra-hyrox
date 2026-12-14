# Carmen & Ezra · HYROX Journey (v4)

### What changed

- **Individual set logging:** every set has its own checkbox, weight, repetitions, distance, time and RPE. Use **+ Add set** inside any exercise to clone an editable unchecked set.
- **Add exercise/activity:** type a new name (or an existing name) to add a normal exercise card / new set. All sets are ticked before being saved; unchecked sets are never saved.
- **CSV classification preview:** when selecting workout history, review inferred categories by workout title, change any classification manually, then tap **Import reviewed workouts**. Existing data imports are deduplicated.
- **Coach:** searchable technique hints for common gym/HYROX exercises with illustrative vector pose sketches. These are general sketches, not precise physical coaching.

### Upload to GitHub Pages

1. Export a JSON backup from the current tracker before updating the site.
2. In your `carmen-ezra-hyrox` repository, upload/replace all files **inside this folder** (do not upload the folder or ZIP as-is). Keep `index.html`, `sw.js`, `manifest.webmanifest`, `.nojekyll` and the `icons` directory at repository root.
3. Commit changes. If GitHub Pages was already enabled, the existing website link updates automatically. Refresh the installed app / browser to load the new version.

### Storage & privacy

The app still uses localStorage (key `tandem-training-v1`), compatible with your current v3 records. Do not upload personal workout CSVs, Samsung exports, JSON backups or body measurements to this **public** GitHub repository. Hosting on GitHub Pages does not synchronize data between phones.

### CSV categories

When importing, the app infers workout type from `title` first (e.g. Upper Body -> Upper; Leg day -> Legs; Full body/mixed -> Other). If titles are unclear, it considers exercise names. Review the categories in the preview and change any before confirming. The saved classification is used for dashboard weekly/monthly counts, and new exported workout CSVs include the `workout_kind` column.
