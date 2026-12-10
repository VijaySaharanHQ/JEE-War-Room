# JEE 2027 War Room — V3

A local-first preparation command centre for Class 12 PCM, JEE Main 2027, board theory and practical work. V3 adds a weekly execution planner, dedicated error-analysis notebook and board answer-writing tracker.

## V3 additions
- **Weekly Planner:** date-wise tasks, subject, priority, estimated duration, completion status and weekly progress.
- **Error Analysis Lab:** classify mistakes (concept, calculation, misread, time management, formula recall or careless/guessing), record the correction and review recurring patterns.
- **Board Answer-Writing Studio:** track subject-wise writing practice, question count, time spent and self-review.
- Existing V2 features retained: syllabus tracker, practice log, practical checklist, backlog, focus timer, analytics, spaced revision, mock-test tracker, searchable notes, themes, JSON backup/import and PWA support.
- V2 data is preserved: V3 adds new fields to the existing local data instead of resetting it.

## Run locally
Extract the ZIP and open `index.html` in a modern browser. For PWA installation and service-worker offline caching, serve it from localhost or GitHub Pages (HTTPS).

## Publish on GitHub Pages
1. Create a GitHub repository, for example `jee-2027-war-room`.
2. Upload **all files** in this folder to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Open the published URL shown by GitHub Pages.

## Data and privacy
All study data stays in this browser's `localStorage`; there is no login, cloud sync, external API or tracking. Data is not automatically shared across devices or browsers. Export a JSON backup regularly. Clearing browser site data can erase progress. Avoid storing passwords or sensitive personal information in notes.

## Study balance
The timetable is a planning aid, not a demand to study all day. Adjust around school, coaching, practicals, meals, breaks and adequate sleep. Consistency and review matter more than extreme hours.

## Academic accuracy
Chapter lists, exam dates and board requirements are editable planning aids. Confirm the official JEE Main 2027 and board syllabus, dates and practical requirements from official notices and your school.

## Stack
HTML · CSS · Vanilla JavaScript · localStorage · PWA
