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
