# Where in the World is Christa with Her Pizza? — v14

This release is based directly on v13. The opening title and browser tab use the new name, while all ten image assets are byte-for-byte unchanged. The original artwork includes old lettering, so the new title is displayed as a styled HTML overlay. Existing gameplay, case data, share-a-slice storyline, Grand Finale evidence requirement, passport, autosave key and global leaderboard are retained. The leaderboard request headers also support modern Supabase publishable keys without sending them as JWTs.

## Upgrade your existing GitHub Pages site

1. Extract Pizza-Challenge-v14.zip on your computer. Open the extracted Pizza-Challenge-v14 folder.
2. Open your existing Pizza-Challenge repository on GitHub. Select the Code tab and the same publishing branch you used before (usually main).
3. If the leaderboard is already configured, KEEP the existing leaderboard-config.js and do not replace it with the blank template in this ZIP. The same Supabase project preserves existing global scores.
4. Choose Add file > Upload files. Upload index.html, app.js, styles.css and data.js directly to the repository root (not the enclosing version folder). If you do not already have a configured leaderboard-config.js, upload that file too, after completing LEADERBOARD-SETUP.md or leave it blank until ready. You may also upload README.md, LEADERBOARD-SETUP.md and leaderboard.sql for reference; GitHub Pages does not execute SQL.
5. Commit the changes. The assets folder does NOT need replacing if v13 assets are already present. Never delete it. For a first-time installation only, upload the entire contents, keeping assets in an assets subfolder.
6. In Actions, wait for the Pages build/deployment to succeed. The existing website URL stays the same; do not rename the repository. Open the link from Settings > Pages (or use your existing link). Refresh the site; use a private/incognito tab to check the new title if your current browser has a saved mission or cached files.

## Leaderboard

GitHub Pages cannot store shared scores by itself. If not yet connected, follow LEADERBOARD-SETUP.md to configure Supabase. The game remains playable with an unconfigured leaderboard, but global submission and rankings require that one-time setup. No secret API key belongs on GitHub.

For a first-time test, finish a mission, open the passport, select View Leaderboard, submit an agent nickname and score with the Submit My Completed Mission button, then check rankings from a different browser/device. The leaderboard is optional for gameplay.
