# Swift Study Plan

A free, open-source Swift + AI/vibe-coding study plan for becoming job-ready as a junior iOS developer in the UK.

**Live site:** https://ngkannan7-del.github.io/swift-study-plan/

## Version 2.1

- **Home page dedicated to learning** — welcome-back greeting by name, motivation about your next task, hours of learning completed and ⭐ points; My plan, Sign in & sync, Future updates, Privacy and GitHub live under a menu.
- **Setup wizard** — your name (the site becomes e.g. "Gopi's Study Plan"), target finish date with skip, duration slider with Weeks/Months toggle, and study rhythm with auto-suggested hours.
- **Quiz-gated tasks** — completing a task requires passing a short topic check, Easy → Expert as modules progress, with hints and explanations; optional bonus fun challenges earn points.

## Version 2

- **Personalised availability** — set your study days per week (1–7) and hours per day (0.5–8). The same 192-hour curriculum (384 bite-size tasks, quizzes, notes, milestones) reshapes into your own schedule: 4 days × 2h finishes in 24 weeks, 7 days × 5h in about 6 weeks, 3 days × 1h in 64 weeks. Changing pace never loses progress.
- **Simple sign-in** — one "Continue with Google" button, like social apps. No technical setup for learners.
- **Light / Dark / System theme** toggle, remembered and synced.
- **Future updates** roadmap section in the site, ready for the next version.

## Use it

Open the live site, set your availability, and tap **Continue with Google**. Your progress (tasks, quiz answers, notes, availability and theme settings) is saved as `swift-study-plan-progress.json` in the hidden application data folder of **your own Google Drive**. The site requests only the non-sensitive `drive.appdata` scope, so it cannot see your other Drive files, and the project owner cannot see your progress.

Works on Windows, iPad and iPhone from the same link. Progress also works offline on one device before you sign in, with JSON export/import as a backup.

## Run your own copy

1. Fork this repository and enable GitHub Pages (Settings → Pages → Deploy from a branch → `main` / root).
2. In [Google Cloud Console](https://console.cloud.google.com/), create a project and enable the **Google Drive API**.
3. Configure the OAuth consent screen (External), adding only the scope `https://www.googleapis.com/auth/drive.appdata`.
4. Create an OAuth **Web application** client. Add authorised JavaScript origins:
   - `https://YOUR-USERNAME.github.io`
   - `http://localhost` (for local testing)
5. Set `DEFAULT_GOOGLE_CLIENT_ID` in `index.html` to your Client ID and commit. A Client ID is a public identifier, not a secret. Never commit a client secret.

## Privacy

No server, no tracking, no analytics. The page is static; sync goes directly from your browser to Google Drive.

## Licence

MIT — see [LICENSE](LICENSE). Use it, fork it, improve it.
