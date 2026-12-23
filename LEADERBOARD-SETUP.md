# Turn on the global leaderboard (one-time setup for v14)

Where in the World is Christa with Her Pizza? uses Supabase to share a single score table across all browsers and devices. GitHub Pages hosts the game, but cannot store the shared leaderboard itself.

## If you already configured v13

Keep the same Supabase project and existing leaderboard-config.js on GitHub. There is no need to create a new project, run the SQL again, or reset existing scores. Update the game files listed in README.md instead. If the configuration is blank, follow the steps below.

## If this is your first leaderboard setup

1. Go to https://supabase.com/ and sign in. Create a new project (you may use the free tier if available). Name it something recognizable, such as Christa Pizza Leaderboard. Choose and securely store a database password. Wait for the project to finish initializing.
2. In the Supabase dashboard, select your project and open SQL Editor. Choose New query. Open leaderboard.sql from the extracted game folder in a plain-text editor, copy the entire SQL file, paste it into the editor and click Run. If it succeeds, the shared scores table, public ranking view and score submission function have been created. Do not paste SQL into GitHub expecting it to run.
3. In the project's Connect dialog, find the Project URL (https://YOUR-PROJECT.supabase.co). Find the Publishable key (usually begins sb_publishable_) in Connect or Settings > API Keys. An existing legacy anon key also works. Never copy a secret key, service_role key, database password, or personal access token into this game or GitHub.
4. Open leaderboard-config.js in Notepad or a plain-text editor. Replace the empty values, keeping the quotes and comma:

   ```js
   window.PIZZA_LEADERBOARD_CONFIG = {
     url: "https://YOUR-PROJECT.supabase.co",
     anonKey: "YOUR-PUBLISHABLE-KEY"
   };
   ```

   The property is named anonKey for compatibility; it accepts your public publishable key. The sample values above are placeholders. Save the file with its original .js extension.
5. Follow README.md to upload the v14 game files and your configured leaderboard-config.js to the root of the existing GitHub Pages repository. Commit the changes and wait for Actions to deploy. Keep the assets folder in place.
6. Open the website. Complete a mission, reach the passport, click View Leaderboard, and click Submit My Completed Mission. The score should appear in the global rankings. Open the game on another device or in a private browser, complete a mission and access the same leaderboard to verify shared scores.

## Troubleshooting

- “Global scores are not connected yet”: confirm the deployed leaderboard-config.js has the correct project URL and public key; wait for GitHub Pages deployment and refresh.
- “Server returned 401/403”: verify the key belongs to that project, the Data API is enabled, and the SQL ran successfully. Do not substitute a secret key.
- No scores yet: complete a mission and explicitly click Submit My Completed Mission.
- Old title: use a private browser tab; a browser with a saved game may show the resume screen instead of the opening title.
- Keep using the same Supabase project to retain historical leaderboard scores.

Only the public agent nickname and game statistics are shared, not a player's uploaded photo. Encourage children to choose fictional nicknames rather than real names. Browser-submitted scores are not cheat-proof; a determined user can forge a score or bypass local restrictions. For trusted competitive rankings, use server-side session verification, rate limiting and abuse controls. Free-tier availability and limits depend on Supabase. See https://supabase.com/docs/guides/getting-started/api-keys for official key guidance.
