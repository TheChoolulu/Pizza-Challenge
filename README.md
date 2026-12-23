# Where in the World is Christa with Her Pizza? — v15 Visual Investigation Edition

## Upgrade the existing GitHub Pages game (recommended)

Your working Supabase connection is not included in this package, so there is no risk of accidentally replacing it with a blank configuration. Keep your existing repository, deployment branch and URL.

1. Extract Pizza-Challenge-v15.zip and open the Pizza-Challenge-v15 folder.
2. In GitHub, open TheChoolulu/Pizza-Challenge, select Code and main.
3. Choose Add file > Upload files.
4. Select these five files individually from the top level of the extracted folder:
   - index.html
   - app.js
   - styles.css
   - visuals.js (NEW — essential for the visual evidence)
   - README.md
5. Commit directly to main, e.g. “Version 15 — Visual Investigation Edition.”
6. In Actions, wait for the latest pages build and deployment to display a green check.
7. Open https://thechoolulu.github.io/Pizza-Challenge/ and start a new mission to test all features. A previously saved game can also resume; its pre-v15 point total will be carried forward rather than reconstructing old itemized scoring.

Do not upload the ZIP, enclosing folder, assets folder, data.js (unchanged), setup-reference folder, or any new Supabase configuration. Your existing leaderboard-config.js and database remain in place. The historical scores remain; v15 changes penalties/bonuses, so scores across versions are not strictly comparable.

## Features

- 80 destinations with two curated landmark subjects each; photos are requested on demand from Wikimedia via the free-image PageImages and Commons metadata APIs. Only images with a recognized free license and file metadata are displayed. Credits link to the source and may reveal the clue; users can enlarge photos. Images are not bundled and may be unavailable due to network restrictions, missing thumbnails or license checks. Meaningful symbol/field-note fallbacks remain playable. Internet connection is needed for photos.
- Flag and currency evidence, short Kids Mode clue notes, a flag recognition challenge and an optional Kids Mode landmark match with one-time bonuses, photo inspection, and food photos where a suitable article has been mapped. Other dishes have clearly labeled illustrated ingredient evidence derived from the existing clues. Currency codes are available for all 80 locations; banknote imagery is not available for every currency. Photos from an article about a dish family may be representative rather than an exact local recipe.
- Reopen evidence for free; select location clues for the evidence-theory bonus. The final destination requires three distinct location evidence sources.
- Persistent score, funds and pursuit meters; signed point/fund/pursuit changes and detailed score history. Children lose up to 25 points on destination errors, 15 on pizza errors, and 10 on code errors; score never goes below zero. Adult penalties are greater. Single-use assistance costs are displayed; review past assistance without paying again.
- Dedicated encouraging retry screens, partial location feedback, close-spelling correction for Kids Mode, stable multiple-choice answers with incorrect options disabled, and retry saving.
- Correct-location and pizza reveals, original passport art/stamps, printable score history; existing avatar and photo features.
- Shared leaderboard filters for mode, difficulty, mission length and last 30 days. Existing database schema and records are preserved. A submitted score is not independently verified; public agent nicknames and statistics are visible to other players. Do not use real names for children.

## First-time installation only
If installing in a new repository, upload all top-level game files, data.js and all assets in their existing assets folder. Copy setup-reference/leaderboard-config.example.js to leaderboard-config.js and configure it with your public Supabase Project URL and publishable key. Run setup-reference/leaderboard.sql in a new Supabase project only. Never use secret or service-role keys. This SQL includes the parenthesis correction made during v14 setup.

## Testing
JavaScript syntax and simulated DOM game-flow tests passed. All 80 visual entries have been checked for coverage, not independently verified as delivered photographs. Live browser rendering, external photo responses, and your actual Supabase connection still require deployment testing. No database change is necessary for an existing v14 installation.
