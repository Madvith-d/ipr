# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary: students in the HU1006-1 "Introduction to Intellectual Property Rights" and SCR "Social Connect & Responsibility" courses (university classmates of the author), studying on desktop and mobile, most often in the run-up to exams. Secondary: friends challenged via share links who take the same quiz to compare scores.

## Product Purpose

An interactive multi-subject practice quiz covering the full 330-question HU1006-1 IPR bank (Units 1, 2 & 3) and the 242-question SCR bank (Units 1, 2 & 3), with a first-visit subject picker and fully independent per-subject progress. Success means students walk into the course exam already fluent in the question bank — having drilled weak areas, tracked accuracy per unit, and rehearsed under exam conditions.

## Positioning

A single-file, offline-ready quiz that carries the entire course question bank, with practice mode (instant feedback, streaks, sounds, confetti), exam mode (no feedback), bookmarks, saved/mistake filters, custom sessions with random-N and range scopes, and friend-challenge share links — no install, no account, runs on any phone from one HTML file.

## Operating Context

Students study alone between classes or in groups comparing scores; sessions are stored per device (localStorage) so progress persists without accounts. The app ships as one self-contained index.html that also works from a file:// URL, so it can be shared directly in WhatsApp/Telegram groups or hosted on simple static hosts (tiiny.host, Netlify Drop).

## Capabilities and Constraints

- Two subjects picked at first visit (IPR: 330 MCQs; SCR: 242 MCQs, Units 1 (114), 2 (102), 3 (26)); practice and exam modes; answer-shuffling and question-shuffling.
- Unit filters, keyword/#number search, custom question ranges, bookmark ("Saved") and "Missed" filters, quick-jump grid.
- Practice sessions: pick units, all/random-N/range scopes, per-session progress banner and completion review with "retry missed".
- Scorecard: attempted/correct/missed/accuracy, per-unit breakdown, attempt review.
- Share links, challenge links with challenger name and score banner, standalone .html download; confetti, streaks, sound effects (toggleable), light/dark theme.
- Constraint: fully static, no backend; progress is device-local. Tailwind via CDN, Plus Jakarta Sans + JetBrains Mono type stack.

## Evidence on Hand

- `index.html` — the complete app and question bank (verbatim course MCQs).
- README is a stub ("ipr"); no brand assets or docs beyond the app itself.

## Product Principles

- Exam success is the metric: every feature exists to make drilling the question banks faster and more effective.
- Zero friction: no accounts, no install; one file that opens and works on any phone.
- Practice should feel rewarding, not punishing — instant feedback, streaks, and celebratory moments keep students drilling.
- Own your weak spots: bookmarks, missed-question filters, and retry-missed loops target revision where it counts.

## Accessibility & Inclusion

Light/dark themes; recently hardened with pinch-zoom support, focus-visible rings, and prefers-reduced-motion handling.
