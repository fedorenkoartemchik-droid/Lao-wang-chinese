# Lao Wang 老王

A gamified Mandarin course in one HTML file. Lao Wang is a tutor who teases you while you learn.

## What's inside

- 16 units, 160 words and 16 grammar rules (roughly HSK 1)
- A "Sounds" starter unit: the four tones and the pinyin letters that mislead
- Exercise types: word cards, multiple choice, listening, tone picking, typing pinyin, sentence building, speaking, stroke-order writing
- Unit tests (80% to pass), spaced-repetition review, four short stories
- XP, levels, streaks, daily quests and achievements

## Run it

Open `index.html` in Chrome. There is no build step and no install.

Progress is saved in the browser's local storage.

## What needs Claude

These features only work when the app runs as a Claude artifact, because they call Claude through the artifact runtime:

- Free chat with Lao Wang
- AI-written missions and stories
- "Why was I wrong" explanations
- Cloud save across devices

From this repo or GitHub Pages the app shows chat as offline and everything else still works.

## Notes

- Audio uses the device's built-in Chinese voice.
- Speech input uses the browser's speech recognition and falls back to typing.
- Stroke data comes from [Hanzi Writer](https://chanind.github.io/hanzi-writer), bundled inline.
- The Chinese content has not been checked by a native speaker yet.

Built by [Artemii Fedorenko](https://www.linkedin.com/in/artemii-fedorenko).
