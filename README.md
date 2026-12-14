# Carmen & Ezra · HYROX Journey (v3)

GitHub Pages-ready mobile web app (PWA). The default tracker has **no imported personal data**.

## Included functionality

- **Dashboard:** Current week's legs, upper body and HYROX checkmarks; weekly cardio km/minutes; workout counts for a selectable month (including other/full-body); running summary; strength progression chart.
- **Workout schedule:** Configure the Monday that starts Week 1, browse all 12 weeks, see beginner running progression, and see increasing weight/rep targets for Carmen and Ezra separately. Weeks 4/8/12 are lighter.
- **Workout logbook:** Open a scheduled workout or load a template, tick only exercises actually completed, edit sets/reps/kg/km/minutes, optionally add uneven/custom sets, save; dashboard and schedule update automatically.
- **Body metrics:** Log and chart weight, body fat and waist measurements for each person.
- **Import & backup:** Import the original workout CSV structure, import a simple weight CSV / try Samsung weight export, export workout CSV and all records as JSON, restore or merge backups. Optional fictional demo records can be added and removed.

## How to publish on GitHub Pages

1. Create a GitHub repository, for example `carmen-ezra-hyrox`.
2. Add **all** the files from this folder to the repository root (`index.html`, `manifest.webmanifest`, `sw.js`, `.nojekyll`, and `icons/`).
3. GitHub repository → **Settings → Pages → Build and deployment → Deploy from a branch**. Choose branch `main`, folder `/ (root)`, then **Save**.
4. Open `https://YOUR-USERNAME.github.io/carmen-ezra-hyrox/` on your phone. On Chrome/Samsung Internet, use **Add to Home screen** or **Install app** if offered.

## Important storage limitation

Data is stored **locally in each browser** using localStorage. Hosting on GitHub Pages does not synchronize workout data between Carmen's and Ezra's phones, and the published code is publicly accessible. Do NOT upload workout CSVs, Samsung exports, JSON backups or body measurements to the public repository. Transfer data manually using backup export/merge until a secure shared backend is built.

Your existing tracker data stored under key `tandem-training-v1` remains compatible when you publish this update to the **same site URL and browser**. Export a JSON backup before changing hosting or clearing browser data.

## Notes on training targets

Weights and reps are suggestions, not automatically adjusted based on performance. They use your original exercise vocabulary and approximate starting loads; Ezra's numbers are estimates. Check technique and recovery before progressing. HYROX team stations show team totals; suggested 50/50 individual contributions are generated for logbook, with actual contributions editable.
