---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface: IPR Question Bank (index.html)

Scope: the full single-page quiz app (shell, filters, question card, board, modals).
Mode: Operate. Audience: HU1006-1 students cramming the night before the exam.
Job: drill the 330-question bank and walk in fluent.
Proof: the live board of all 330 states, per-unit accuracy, retry loops.
Constraints: single self-contained HTML file, no backend, offline-capable, Tailwind CDN.

## Direction contract

- THESIS: the quiz is a departure board for the question bank — every question is a row with labeled segments, and state changes happen in place and stay lit. It refuses the glass/aurora/gradient "vibe-coded" look and the flashcard-app default.
- OWN-WORLD: flat ink-on-paper panels with hairline rules, Fragment Mono tabular figures for every number and label, Archivo for questions and prose, one alert amber reserved for change and attention, green/red only for correct/missed semantics. Recognizable with content removed by the mono label voice and the 330-cell board.
- STORY: the student sees the whole bank as a board, knows instantly where they stand, drills, and every answer holds its lit state — no celebration theater, just the board updating.
- FIRST VIEWPORT: sticky ink hairline header (330 MCQ block, mono stats, sessions/share/sound/theme), filter chip rail, progress strip with mono readout "Q 42 / 330", then the question panel: #ID and unit segment row, 70ch question in Archivo, four option rows with mono letter keys, footer nav. Sidebar (desktop): the QUESTION BOARD grid of 330 mono cells.
- FORM: gate board (boarding pass and gate board), dealt challenger position 5 of 6, winning challenger by user choice. seed:7ddc666a5d87da9d
- FINISH: "unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance"

Raises kept from declined challengers: from the manual-acetate challenger, the current division owns its band (the active filter is the board); from datamatics, tabular numerics at data density (all counts set in Fragment Mono); from the star atlas, a magnitude ramp of state colors on the board cells.
