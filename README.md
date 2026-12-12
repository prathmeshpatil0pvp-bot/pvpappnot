# StudyMate

A simple, offline-first student productivity web app in a single HTML file. No build step, no backend, no dependencies.

## Features

- **Tasks:** subjects, due dates, High/Medium/Low priority, progress bar, overdue flags
- **Timetable:** weekly classes with per-class reminders (at start, or 5 to 30 minutes before) and optional study nudges
- **Notes:** five renamable subject sections, each with notes, search and PDF uploads
- **Focus timer:** 25 min, 50 min and break sessions with a completed-session count
- **Motivation:** daily quote, day streak and cheer messages when you finish a task
- **Themes:** Sunrise, Forest, Berry, Ocean and Night

## Run it

Open `index.html` in any modern browser. That is all.

## Host it free on GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings, then Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute your app is live at `https://<your-username>.github.io/<repo-name>/`.
5. On your phone, open that link and choose **Add to Home screen**.

## Notes

- All data (tasks, classes, notes, PDFs) is stored in your own browser using localStorage and IndexedDB. Nothing is uploaded anywhere.
- Alarms ring only while the page is open.
- The page loads the Bricolage Grotesque font from Google Fonts and falls back to system fonts offline.

## License

Add a license of your choice (for example MIT) before sharing publicly.
