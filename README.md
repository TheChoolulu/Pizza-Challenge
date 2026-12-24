# Where in the World is Christa with Her Pizza? — v18
## Visual Investigation and Independent Deduction Edition

A targeted upgrade for the existing v17 GitHub Pages deployment.

### What's new
- Every one of the 30 destinations has three distinct photographs: surveillance, landmark and arrival. Real flag images and currency specimens are included for all 30; some money is historic, and labeled accordingly.
- 48 added/replacement image records, with source credits. Two food styles (Regina and Montreal) use a shape diagram and recipe observation record rather than an unrelated photo. Ho Chi Minh City has a real preparation photograph, not a plated dish photo.
- Rewritten child-friendly geographic, local culture, landmark, photo and transit evidence; reviewed adult clues with more useful distinctions. Geographic records and reconstructed evidence notes are intentionally labeled; these are not authentic maps, tickets or witness documents.
- Every stop now shows two steps: find the city and country (or U.S. state), then identify the pizza. Progress updates with the game.
- A player can choose to write the city before seeing the options for +100 points on top of the normal +350 location points. Junior can still select complete multiple-choice locations; Super can write the country/state then select a city. Higher levels can write both or request city-choice assistance. Once choices have appeared, the bonus is unavailable for that stop.
- Kids' close spelling correction and adults' accurate write-in rules remain. U.S. state abbreviations work. Pizza remains multiple choice (2–6 options); advanced pizza choices use recipe descriptions, with names and history revealed when solved.
- Preserves the approved Christa character art, all 30 destinations, final challenge, evidence board, adult-only Taproom, scoring history, retry screen, passport with stamps, autosave, avatars, and configured global leaderboard.

### Upload instructions — existing v17 site
1. Extract this ZIP. Open the folder Pizza-Challenge-v18.
2. Visit https://github.com/TheChoolulu/Pizza-Challenge and select the main branch and Code tab.
3. Click Add file > Upload files. Upload these seven files directly from the extracted folder (not the enclosing folder): index.html, app.js, data.js, styles.css, photos.js, PHOTO-CREDITS.md, README.md.
4. Commit changes.
5. In Actions, wait for the newest “pages build and deployment” run to display a green check.
6. Visit https://thechoolulu.github.io/Pizza-Challenge/ and refresh. On Windows, Ctrl+F5; on Mac, Cmd+Shift+R. Start a new mission if you want to experience v18 from the first screen. Existing v17 saved missions can resume.

Do NOT overwrite assets/, agent-christa.png, christa-reference.jpg, visuals.js, or leaderboard-config.js. Supabase does not need to be changed. The existing leaderboard stays connected and previous scores remain; scores earned in v18 can include the new bonus, so they are not strictly comparable to scores from earlier versions.

### Test scope
Automated syntax, image decoding/reference validation and simulated JavaScript state/render tests across all 30 cities, five difficulty levels and two modes passed. The checks covered evidence, wrong region/city/pizza, hints, scoring, independent deduction bonus and no double award, correction, abbreviations, save/resume, and three-stop missions through passport. Full real-browser layout, printing and live Supabase score submission are not independently verified. No bugs were detected in the tests performed; no software release can be guaranteed bug-free.
