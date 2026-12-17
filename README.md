# Swift Study Plan

A free, open-source 24-week Swift + AI/vibe-coding study plan for becoming job-ready as a junior iOS developer in the UK. Built for 4 study days per week, 2 hours per day (96 sessions, 384 bite-size tasks, weekly quizzes).

## Use it

Open the GitHub Pages site for this repository, then sign in with your own Gmail account. Your progress (tasks, quiz answers, notes) is saved as `swift-study-plan-progress.json` in the hidden application data folder of **your own Google Drive**. The site requests only the non-sensitive `drive.appdata` scope, so it cannot see your other Drive files, and the project owner cannot see your progress.

Works on Windows, iPad and iPhone from the same link. Progress also works offline on one device before you sign in, with JSON export/import as a backup.

## Run your own copy

1. Fork this repository and enable GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).
2. In [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the **Google Drive API**.
3. Configure the OAuth consent screen (External), adding only the scope `https://www.googleapis.com/auth/drive.appdata`.
4. Create an OAuth **Web application** client. Add authorised JavaScript origins:
   - `https://YOUR-USERNAME.github.io`
   - `http://localhost` (for local testing)
5. Paste the Client ID into the site's Cloud sync tab, or set `DEFAULT_GOOGLE_CLIENT_ID` in `index.html` and commit. A Client ID is a public identifier, not a secret. Never commit a client secret.

## Privacy

No server, no tracking, no analytics. The page is static; sync goes directly from your browser to Google Drive.

## Licence

MIT — see [LICENSE](LICENSE). Use it, fork it, improve it.
