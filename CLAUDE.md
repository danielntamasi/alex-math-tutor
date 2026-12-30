# Alex's Awesome Math Tutor

Single-page flashcard app (`index.html`, no build step) served by GitHub Pages at
https://danielntamasi.github.io/alex-math-tutor/. Progress is stored in Supabase
(project `zrdoyjuffrrcwanhldlb`) through RPC functions: `login`, `logout`, `get_all`,
`add_answers`, `save_round`, `reset_set`. The browser never touches tables directly.

## Profiles (Alex, Heidi)
- Each kid logs in; signed out shows only a neutral "Who's practising?" screen (no exercises, no guest play).
- Exercise keys decide ownership, in both the app (`canUse`) and the database (`_can`):
  a key with a dash belongs only to that profile (`heidi-sub20`); a plain key (`two`, `five`) is a shared
  times table, usable only by profiles with `shared = true` (Alex). Heidi is `shared = false`.
  So a new exercise for Heidi must be keyed `heidi-…`; a new times table for Alex keeps a plain key. No SQL needed.
- Themes per profile (`THEMES` in index.html): Alex = block world (`t-alex`), Heidi = sparkly pop-star stage
  (`t-heidi`), signed out / unknown = neutral (`t-neutral`). Don't use real artists' names, photos, lyrics or logos.
- Heidi's exercise is generated, not from a worksheet: `round: 20` draws 20 cards per round from `sheets.R`
  (3 in 4 start from a two-digit number). Only result blanks; answers are always 1 or more.

- Heidi's sight words (`heidi-sight`, `kind:"words"`): decks Tri 1/2/3 from her school list, rounds of 10.
  Two modes, tracked separately by card key: "With a grown-up" (`assist`, key = word; grown-up taps
  Got it / Needed help / Not yet; needed help is stored as ok=false, ms=1) and "Self practice" (`self`, key = "~word";
  the device speaks the word, she taps it among 3 lookalikes). Mastered = last 3 tries right. No speech recognition.

## Adding a times table (the usual request)
The user sends photos/PDFs of Eureka Math² sprint sheets (usually Sheet B and Sheet C, 44 cards each).
1. Read every card. Write each as `a×b=c` / `a÷b=c` with `?` for the blank, e.g. `4×?=20`, `?÷4=6`.
2. Add an entry to `SETS` in `index.html`, keyed by a word (`two`, `five`, `four`, …):
   `four:{name:"× and ÷ by 4",tab:"4's",source:"Eureka Math² · Grade 3 Module 2",sheets:{B:[...],C:[...]}}`
3. Check every card with the page's own `solve()` (each must give a whole number ≥ 0) and that each
   sheet has the expected count. Tell the user about any card you couldn't read; don't guess.
4. Nothing changes in Supabase: answers are keyed by `set_key`.
5. Commit to `main` (Pages redeploys in about a minute).
- No practice sheet yet? Build estimates (as for the 6's): use the test the user sends as Sheet A, and re-key the
  5's B/C practice sheets to the new table (same order and blank positions). Label them "Sheet B (est.)" etc. in
  `deckNames`, and swap in the real sheets when they arrive (progress is per card, so it carries over).

- Winter review (`review`, tab "2–6 mix"): no fixed sheets. `round: 44, sample: "tables"` draws a new test each round from a
  bank built at load from every card in the 2's–6's sets plus the 2–5 mix (`reviewBank`, 197 cards). `tableRound` = 22 result-blank
  cards then 22 missing-number cards; per half 6 of the 6's and 4 each of 2's–5's (`REVIEW_MIXUP`). A new table added to
  `REVIEW_FROM` joins the bank automatically; adjust `REVIEW_MIXUP` so each half still sums to 22.

- Practice time (home screen panel, per profile, all exercises): each answer carries `t` = ms the card was on screen while
  the tab was visible and the window focused, capped at 20 000 (`actStart/actTake`, `ACT_CAP`). Gaps between cards, reports
  and menus don't count. Stored as `answers.active_ms` (needs supabase-active-time.sql); answers without `t` aren't counted.

## Rules
- Never commit passwords or the family code. They live only in Supabase as bcrypt hashes.
- The publishable key in `index.html` is meant to be public.
- Look: Minecraft-style blocks; the pixel font is for the title only, numbers use the readable font.
- `.github/workflows/keepalive.yml` calls `ping()` (reads + writes the `heartbeat` row) twice a day so the free project doesn't pause; a read-only ping was not enough.
