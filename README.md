# JEE 2027 War Room — V2

An animated, responsive, local-first preparation command centre for Class 12 PCM, JEE Main 2027, board theory and practical work.

## Features
- Animated dark UI, light/dark theme toggle and mobile layout
- Editable JEE and board countdown dates
- Daily missions and progress tracking
- Editable school-day timetable
- Physics, Chemistry and Mathematics chapter tracker
- JEE practice log, question counts and accuracy
- Practical experiment, record-file and viva checklist
- Backlog manager with priority
- Focus timer and session history
- Spaced-repetition revision planner
- Mock-test tracker with average/best score and subject marks
- Searchable notes vault for formulas, doubts and mistake notes
- Weekly analytics
- JSON export/import
- PWA manifest and service worker for installability/offline shell
- V1 local data compatibility: new V2 fields are added without discarding existing data

## Run locally
Extract the ZIP and open `index.html` in a modern browser. For PWA installation/offline caching, serve it from localhost or GitHub Pages because service workers require HTTPS or localhost.

## Publish on GitHub Pages
1. Create a public GitHub repository (e.g. `jee-2027-war-room`).
2. Upload **all files** from this folder to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
5. Wait for deployment and open the URL shown in the Pages panel.

## Data and privacy
Data is saved in `localStorage` in the current browser/device. There is no login, cloud sync, external API or tracking. Export a JSON backup regularly; clearing browser site data can erase progress. Notes are local and should not contain passwords or sensitive information.

## Academic accuracy
Chapter lists and countdown dates are editable planning aids, not official exam announcements. Confirm the final JEE Main 2027 and board syllabus/dates with official notices and your school. The timetable is built around school 7 AM–4 PM and evening coaching; it is not a 20-hour study target. Protect sleep, meals, breaks and practical work.

## Stack
HTML · CSS · Vanilla JavaScript · localStorage · PWA
