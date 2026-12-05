# Habit Tracker

A personal habit and language-study tracker that runs as a single web page (`index.html`), built for use on a phone.

## Features
- Habit cards with a one-tap check and a grid of recent days
- Language habits (Korean, Chinese, German): minutes per skill (reading, writing, listening, speaking), new words, session notes
- Vocab goals with progress and pace estimates
- Target exam per language (TOPIK I, HSK 2, Goethe C1) with practice-test scores compared against the pass mark
- Charts: words known over time, minutes per skill, practice-test scores

## How it runs
The live app is a Claude artifact. It saves data per user through the artifact `db` capability (`data/users/<id>/tracker`), with a localStorage copy on the device. Opened as a plain file, it runs on localStorage only.

Count updates sent in chat are written to the shared `admin/counts` document, and the app applies each new `stamp` once.

## Phone app (GitHub Pages)
Served from GitHub Pages, the same `index.html` runs as a standalone app:
- Add it to the iPhone home screen from Safari (Share, then Add to Home Screen) for a full-screen app with its own icon.
- A password, set on first open, locks the app on that device. It is a screen lock, not encryption: the code and `counts.json` are visible to anyone who can see this repository.
- Data is saved in the device's local storage. Use Settings, then Copy backup, to keep a copy.
- `counts.json` carries word-count updates. The app applies each new `stamp` once.

## Automatic backup to GitHub
Settings has an option to back up to a **private** GitHub repo, for example `Linus-Fischer/habit-data`. It uses a fine-grained token with Contents read and write access to that one repo. The token is stored only in the phone's local storage and never in this repository. The app refuses to back up to a public repo. It writes `backup.json` about 5 seconds after each change.
