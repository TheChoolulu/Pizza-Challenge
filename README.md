# Where in the World is Christa with Her Pizza? — v17
## Guided Deduction Edition

A targeted update to the deployed v16 game. All 30 cases, visual assets, vintage artwork, pizza investigations, score records, passports, adult Taproom clues, autosave, and global leaderboard remain intact.

### What changed
- Junior Agent defaults to two complete location choices. Super Agent defaults to writing the country (or US state), followed by three plausible cities from that country/state. Both can switch freely between complete choice, hybrid and full write-in.
- Agent, Special Agent and Director start with full write-in; hybrid city-choice assistance provides four candidates at a one-time cost per stop.
- All 30 cities have a named identifying clue and three alternatives from the same country/state, with short true geographic or landmark profiles. Easier levels show the profiles by default; advanced levels unlock profiles with specific clues.
- In Kids Mode at Junior and Super levels, two location sources automatically reveal the geographic lead; four reveal the named city identifier. Request a More Specific Clue reveals the next lead on demand in both modes, free at Junior/Super, and at a small score/pursuit cost at harder levels. The third lead unlocks hybrid city comparison if the player is using full write-in.
- Country/state must be confirmed before hybrid city options appear. Kids' near-spelling answers prompt correction, adult answers require correct spelling, US state abbreviations are accepted, and Turkey/Türkiye are accepted.
- City guesses rule out previously incorrect options, and the player can return to evidence without losing the confirmed region.
- The final case still requires three independent location clues. The original v16 saved routes are upgraded on resume, and all other existing mission data stays intact.

### Deploy to your existing GitHub Pages site
1. Extract Pizza-Challenge-v17.zip.
2. Open https://github.com/TheChoolulu/Pizza-Challenge, branch main, Code tab.
3. Add file > Upload files. Upload the five files directly from the extracted Pizza-Challenge-v17 folder: app.js, data.js, styles.css, index.html, README.md.
4. Commit changes, then wait for the newest Pages deployment to finish successfully in Actions.
5. Reload https://thechoolulu.github.io/Pizza-Challenge/ (Ctrl+F5 on Windows or Cmd+Shift+R on Mac if needed).
6. Resume an existing v16 mission or start a new one. No Supabase changes needed.

Do NOT replace or delete assets/, photos.js, visuals.js, PHOTO-CREDITS.md or leaderboard-config.js. The photos and artwork are unchanged, and the existing configuration preserves global scores.

### Test scope
Automated JavaScript syntax and simulated state/render flows passed across 30 cities × 5 difficulty levels × 2 modes, including wrong region, city selection, hint progression, country spelling correction, state abbreviations, resume/migration, and correct deduction. Live browser rendering and the actual GitHub Pages/Supabase deployment were not verified here.
