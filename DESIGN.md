# Design System — Gate Board

<!-- impeccable:design-schema 1 -->

## World

A departure-board world for the IPR and SCR question banks: flat ink-on-paper panels separated by hairline rules, every number and label set in tabular monospace, and one alert amber reserved for change and attention. State changes happen in place and stay lit. No gradients, no glass, no shadows-as-decoration, no celebration theater.

## Platform

Web — single self-contained `index.html`, Tailwind via CDN, dark mode via `.dark` class, works offline and from `file://`.

## Tokens

Light: ground `#E8E9E5`, panel `#FBFBFA`, panel-2 `#F1F2EE`, ink `#191C1E`, muted `#5A6165`, line `#DCDDD7`, hairline `#E7E8E3`, alert/selected amber `#B45309` on `#FBF3E4`, ok green `#1B7A4D` on `#E9F4ED`, error red `#B3361E` on `#FBEDE9`.

Dark: ground `#101114`, panel `#17191C`, panel-2 `#1D2023`, ink `#E9EAE8`, muted `#9AA09F`, line `#2A2D31`, hairline `#232629`, alert/selected `#F0A930` on `#2A2113`, ok `#55C08A` on `#12261C`, error `#E4705B` on `#2B1712`.

All tokens are CSS custom properties on `:root` / `.dark`; components never hardcode them.

## Type

- **Archivo** (400–800): questions, prose, button labels.
- **Fragment Mono** (400): every number, ID, count, uppercase micro-label (`.lbl`, `.num`). `font-variant-numeric: tabular-nums` everywhere numbers change.

Scale: question text 19–20px/700; panel headings 14–16px/700; micro-labels 10.5px mono uppercase, +0.09em tracking. Question measure capped at 70ch.

## Surfaces

- Panels: 1px line border, 12px radius (10px for options, 8px buttons, 6px keys/cells). Elevation is declared once — border only, no shadows.
- Hairlines (`--hair`) divide sections inside panels; `--line` outlines panels.
- Progress is a 3px strip that fills with ink (session strips fill amber).

## Controls

- Buttons: primary (ink fill), ghost (1px line), quiet (borderless), ok (green fill), err (red-tint). Mono uppercase micro-labels on data actions.
- Chips (filters, unit/scope selectors): 1px line, mono uppercase; active inverts to ink; hover turns amber.
- Segmented controls (mode, tabs): shared 1px border, active segment ink-filled (`.seg-on`).
- Fields: panel-2 ground, 1px line, focus turns ink.
- Option rows: full-width bordered rows with a 26px mono letter key; states `opt-sel` (amber), `opt-ok` (green), `opt-err` (red), `opt-dim` (55%).

## Color jobs

Amber is the alert/change color only: streaks, answered-in-filter counts, saved marks, session strips, live-session marks. Green and red carry correct/missed semantics only. Nothing else is colored.

## The Board

The signature surface: the active subject’s bank (330 or 242 questions) as a grid of monospace cells (`.board-cell`) — ink-filled current, green-tinted correct, red-tinted missed, panel-tinted exam-answered, and amber-boxed saved (`.bc-saved`: amber border + tint + corner dot, kept visible on the ink-filled current cell). Appears as the desktop sidebar and the mobile "BOARD" modal.

## Mobile

Bottom bar carries a full-width amber progress strip above 44px-minimum nav buttons, padded by `env(safe-area-inset-bottom)`. Option rows are 48px minimum with 15px text on phones and 28px letter keys. Header icon targets are 40px. The filter rail scrolls horizontally with end padding so the last chip is never clipped.

## Motion

Two authored moments. First, the change-hold: an answered option row or a re-entered live session flashes amber for 900ms (exponential ease-out) and settles into its state — the gate-board "row changes and stays lit." Second, the card deck: the question card sits on two wider, downward-offset panel layers (side rails 6px and 12px, deepest layer faded toward the ground) with a soft offset shadow under the top card; on next/prev/swipe/board-jump a ghost of the current card flies out (320ms, 118% horizontal travel with a 4° tilt, left for next, right for prev) while the real card comes forward from the stack (260ms rise-and-scale from 16px below). A minimal two-note triangle blip (`SoundFX.swipe`, ~80ms each, Duolingo-register) plays per transition — ascending E5→A5 for next, descending A5→E5 for prev. Modal entrances are 260ms rise-fades, options staggered 40ms. `prefers-reduced-motion` disables all of it.

## Icons

Authored inline SVG only, 1.8 stroke, `currentColor`, one consistent weight. No emoji as icons anywhere in the interface or toasts.
