# Where in the World is Christa with Her Pizza? — v16
## Curated Visual Investigation Edition

This is a targeted replacement for the existing v15 GitHub Pages website. It keeps the original illustrated Christa, the title artwork, the passport, scoring history, five difficulties, kids/adult modes, state abbreviations, spelling correction for kids, Taproom (adult only), retries, persistence and the global leaderboard. It replaces the clue library with 30 curated case files and 101 credited local image assets. Four pizza styles use a documented kitchen record rather than an unverified food photograph. Maps and other records are explicitly evidence notes, not pretend photographs. Junior pizza options use simple shape diagrams and real recipe traits. Photos are embedded in photos.js, so no new asset folder is necessary.

## Upgrade your existing GitHub Pages site
1. Extract Pizza-Challenge-v16.zip on your computer. Open the extracted Pizza-Challenge-v16 folder.
2. Go to your existing repository https://github.com/TheChoolulu/Pizza-Challenge and make sure the branch is main. Click Code.
3. Choose Add file > Upload files. Drag these six files directly into the upload area: index.html, app.js, data.js, styles.css, visuals.js, photos.js. In addition, upload README.md and PHOTO-CREDITS.md if you wish to keep the updated documentation and source credit index in the repository (the game also has inline photo credits).
4. Click Commit changes, and confirm if prompted. Do not delete or replace assets, leaderboard-config.js, or change Supabase.
5. In Actions, wait for the newest pages build and deployment to display a green check.
6. Open https://thechoolulu.github.io/Pizza-Challenge/ and refresh. A normal reload is fine. If the old edition is cached, use Ctrl+F5 (Windows) or Cmd+Shift+R (Mac).

The v16 storage key is new because previous saved routes have a different case schema: begin a new mission after upgrading. Refreshing thereafter resumes your v16 progress. Previous database scores remain untouched.

The case set is intentionally smaller than v15 to prioritize coherent clues. Recent case selections are remembered on the same browser, reducing immediate repeats. The shipped photos use the source attribution at each photograph (source filenames may reveal answers, so credits are collapsed). The game is still a static GitHub Pages application and client-submitted scores are not cheat-proof.

## Checks
Static JS syntax, 30 cities × 5 difficulties × 2 modes, 3,150 action combinations, and 300 simulated case flows checked. Full real-browser visual and live Supabase deployment remain to be verified on the user's site.
