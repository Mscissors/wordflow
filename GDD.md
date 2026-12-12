# WordFlow — Game Design Document

**Live game:** https://dailywordflow.com
**Repository:** https://github.com/Mscissors/wordflow (GitHub Pages, branch `main`, root)
**Entire game:** one file — `index.html` (embedded CSS + JS, no build step, no dependencies)

---

## 1. Game Overview

WordFlow is a daily browser word puzzle. Players are shown a vertical **chain of 8 words**. Only the **first word is revealed**; the remaining 7 are hidden, shown as blank tiles (one tile per letter). Every adjacent pair of words in the chain forms a **common two-word phrase** read top-to-bottom (e.g. SECRET → AGENT = "secret agent", AGENT → ORANGE = "agent orange"). The player solves the chain top-down, using each solved word as the clue for the next.

**Tagline / instructions (shown on the start screen):**
> CONNECT THE WORDS, BEAT THE CLOCK.
> - Each word makes a common phrase with the one above it
> - The first letter of every word is revealed for free.
> - A new letter every 15 seconds, but each one is a strike.
> - Solve with the fewest strikes possible!

The game is deliberately **not framed as competitive** — it can be played solo against your own score. Avoid the word "wins" in copy. Sharing/comparison is opt-in.

## 2. Core Mechanics

### The chain
- 8 words per puzzle: 1 revealed anchor (top) + 7 hidden words.
- The player taps/clicks a hidden row to focus it, types a guess, presses Enter (or the Submit Guess button).
- Correct guess: the row flips green (staggered tile-flip animation, with a few green sparks off each tile) and focus auto-advances to the next unsolved word. The link of chain between two solved words turns gold.
- Wrong guess: the row shakes, its ring and typed letters go red for the shake, and the typed letters clear. No penalty, no message.

### The timer & strikes
- Every hidden word starts with its **first letter revealed for free** (blue "given" tile) the moment play begins. This costs nothing and does not count as a strike.
- A **15-second countdown** runs during play. The timer badge is docked directly to the **left of the currently focused row** and follows the focus. It turns red and pulses during the final 5 seconds.
- When the timer hits zero: the next sequential letter of the focused word is revealed (gold "hinted" tile, locked in), the **strike counter increments by 1**, and the timer restarts. Every strike is marked the same way: the edges of the screen flash red once, the counter throws red sparks and the new letter throws gold ones (`flashStrike()`).
- The player can also press the **"Next Letter" button** (gold, with a light bulb icon), docked directly below the currently focused row (it travels with focus, same as the timer and strike badge), to reveal a letter voluntarily — same cost: 1 strike.
- Letter reveals preserve in-progress typing: the revealed letter consumes the tile where the player's *first* typed letter sat; remaining typed letters stay in place.
- If reveals complete a whole word, it auto-solves.
- Solving a word resets the timer to 15.
- The **strike counter** (red badge with a cross, docked beside the focused row) is the score. Lower is better.

### Win state
- Puzzle is complete when all 7 hidden words are solved. Timer stops permanently.
- A victory modal shows a green "chain complete" medal with rays turning behind it, the final strike count, a one-line comparison against today's global average ("2.4 fewer strikes than today's average", green when under it; "N more strikes than…" when over; "Right on today's average" within 0.05), and a **Share** button. The comparison reuses the average already fetched for the intro, read *before* this player's result is reported, so players are measured against the field they played. If the stats fetch failed the line stays empty and its margin collapses, leaving the modal's original spacing.
- Share uses the native share sheet on mobile (Web Share API) and clipboard-copy on desktop. Format:
  `WordFlow #<puzzleNumber> | Strikes: <N> 🔴 | Can you beat me?` + the game URL.
- **Sister game (WordSpan).** Shown only once the puzzle on screen is solved, never before or during play, and not at all before WordSpan's launch day, 2026-12-12 Eastern. All three links go to `https://dailywordspan.com/?from=wordflow` (WordSpan counts those click-throughs).
  - **Poster**, on the win modal right under Share (made much bolder on 2026-12-12, at the user's request for an ad that is "much more visible and eye-catching"): a block filled with the accent color, a gold NEW badge pinned to its top edge, WordSpan's mark (white W and N tiles, gold dots lighting up across the gap), "WordSpan", "A 90-second word sprint", a white "Play now" button and, as its last line, "New game from the creator of WordFlow". It pops in after the result, then pulses gently (it swells 3% every two seconds while a halo and a pale ring flare around it) and a band of light crosses it. It shows on every win until it is clicked or dismissed with its ✕ (`wordflow-sister` in localStorage holds `{ done: true }`).
  - **Button**, in the same place once the poster is clicked or dismissed: the mark and "Play WordSpan", outlined in the accent color.
  - **Footer pill**, for after the modal is closed: an accent-filled pill with NEW, the mark and "Play WordSpan".

### Start screen (intro overlay)
- Shown before play; the timer does NOT start until the player presses **START**.
- Contains: the mark (the app icon drawn live in the theme's colors: the W tile, a gold link and the top of the next tile; at Christmas the snow-capped cutout picture instead), WordFlow logo, "Puzzle #N · Month D, YYYY", instructions, a **mini demo board** (GAME solved green / SHOW solved green / HORSE showing H as a free blue "given" letter + O-R hinted gold + 2 blanks, connected by links of chain, gold between the two solved words), the **global average-strikes line**, and the pulsing START button.
- Players who already finished today skip the intro and see their victory modal.
- Players returning mid-game still get the intro (button always says "START", never "Continue").

## 3. Daily Puzzle System

- **Global rollover at midnight US Eastern time** (`America/New_York` via `Intl.DateTimeFormat`, which handles EST/EDT automatically). Everyone on Earth flips to the new puzzle at the same instant. This is NOT per-timezone like Wordle.
- `LAUNCH_DATE = "2026-07-18"` (Eastern). Puzzle number = whole days since launch + 1.
- Puzzles live in the ordered `PUZZLES` array in `index.html`. The day's chain is `PUZZLES[offset % PUZZLES.length]` — the list **cycles** when exhausted, so the game never breaks. Extending the list extends the period before repeats.
- There are currently **200 chains** (see `PUZZLES` in `index.html` for the canonical list). This count goes stale every time the array grows; recompute it from `PUZZLES.length` rather than trusting it.

## 4. Persistence & Stats

### Local state (localStorage, key `wordflow-state`)
Saves per-day progress: solved words, revealed-letter counts, strike total, completed flag, reported flag, leaderboard-sent flag, `startedAt` (wall clock of the first START press), `pausedMs` and `hiddenAt` (time the page spent hidden, which doesn't count) and `secs` (solve time, set on the win). Keyed by Eastern date **and a chain signature** (`chain.join("-")`): state is discarded if the date OR the chain changes, so editing a live puzzle safely resets players.

### Global stats (Firebase Realtime Database, REST — no SDK)
- Database: `https://wordflow-30aa2-default-rtdb.firebaseio.com` (project `wordflow-30aa2`, free Spark tier).
- Schema: `/daily/<YYYY-MM-DD> = { players: <count>, strikes: <total> }` — nothing else, fully anonymous.
- On win, the client PATCHes atomic increments: `{"players":{".sv":{"increment":1}},"strikes":{".sv":{"increment":N}}}`. The persisted `reported` flag ensures one report per player per day. (Until 2026-11-03 `loadState()` never read that flag back, so every reload of a finished game re-reported it and `/daily` counts before that date are inflated.)
- The intro shows `Today's average: X.X strikes ✖` = `strikes / players` for today. If today has no players yet, it shows **yesterday's average + 2**. If neither day has data or the network fails, the line stays empty — stats are best-effort and never block gameplay.
- Security rules (published, no expiry): public read of `/daily`; `players` may only increment by exactly 1 per write; `strikes` may only increase, max +200 per write; no deletes/resets; everything else locked.

### Personal stats (localStorage, key `wordflow-history`)
One record per finished day, kept on the device with no account: `{ "YYYY-MM-DD": { n, s, t, a, p, r, f } }` = puzzle number, strikes, solve seconds, that day's global average, percentile, best top-10 rank seen during the day, final rank. **Top-10 finishes count final ranks only:** the board moves until midnight, so `r` just flags a day to check. Once a day has ended (plus a 15-minute margin for fast device clocks), `finalizeTopTen()` re-reads that day's frozen scores once, on the next visit or stats open, and stores the player's final rank in `f` (0 if their score can't be found). Only days with `f` of 1 to 10 count, so finishing at 12:01am and getting passed later in the day does not. The stats button (a bar-chart icon in the header, and on the intro card and win screen) opens the stats screen: played, average strikes, current and best streak (consecutive Eastern dates), personal best, top-10 finishes, a strike distribution (0 to 9, 10+) and a recent-form chart of the last 30 games against the daily average. The win screen shows the current **Day streak** as a big gold number beside Strikes, always (even at 1), because it is the come-back-tomorrow hook; past puzzles hide it. A "New personal best!" line (with a star) appears below when earned. History began on 2026-11-03; earlier days were never recorded. Clearing browser data erases it.

### Past puzzles (`?day=YYYY-MM-DD`)
- Once today's puzzle is finished, the win screen and the footer show **Play past puzzles**, which lists every day from #1 to today (newest first, finished days marked with their strikes). Each row opens `?day=<date>`, which serves the chain that date served (`puzzleFor(date)`). The page shows "Past puzzle #N · date · Back to today".
- Gate: the date must be a real date from `LAUNCH_DATE` to yesterday, and today's entry must exist in `wordflow-history` on this device. Otherwise the parameter is stripped and today's puzzle loads, so future puzzles can't be peeked at and the archive can't be reached before the daily is done.
- Past plays are just for fun: no `/daily` report, no leaderboard score, nothing in `wordflow-history` (stats, streaks and personal bests stay daily-only). The intro and win screen compare against that day's real average if `/daily` has one. Progress is saved per day in `wordflow-past-<date>`; finished results in `wordflow-past` = `{ "<date>": strikes }`.
- Caveat: a past day shows whatever chain sits at that position in `PUZZLES` now, so rewriting an old chain changes its past puzzle too.

### Daily top 10 (Firebase RTDB + Anonymous Auth, REST, no SDK)
- Every finisher writes `/scores/<date>/<uid> = { s: strikes, t: seconds, at: server timestamp }`; a top-10 finisher may write `/names/<date>/<uid> = "Name"`. `<uid>` is Firebase Anonymous Auth: invisible, no sign-in. Token and refresh token live in localStorage `wordflow-auth`; the last name used lives in `wordflow-name` and is posted automatically on later top-10 days.
- Ranking: fewest strikes, then fastest solve time (wall clock from first START minus any time the page was hidden or closed; rereading the intro after a reload still counts), then earliest finish. The client reads the whole day's scores once and computes both the board and the percentile; entries whose server timestamp is not today (Eastern) are ignored.
- **House entries (cold start).** From 2am Eastern the board is topped up to 10 with made-up players (`HOUSE_NAMES`, 5 to 10 strikes, with a time built from the strikes: 9 to 14 seconds per strike plus 6 to 14 seconds per word, so roughly 1:30 to 4:00 and always under the real ceiling of about 15 x (7 + strikes) seconds) so the first real players never see an empty board. They are built in the page by `houseEntries(date)`, seeded by the date so every device sees the same ten, and are never written to Firebase. They only fill empty spots: with n real finishers the board shows the best 10 - n house entries, so a real player is never pushed off by one (including anyone who finished between midnight and 2am), and they disappear once 10 real players have finished. Before 2am an empty board still says "Be the first!". They are excluded from the percentile but do count for rank, so the "top-10 finishes" stat and the win-screen rank include them. Change the hour with `HOUSE_HOUR`.
- **The player count is never shown.** No totals, no rank below 10th, and the percentile ("You beat N% of players so far today") only appears once 5 people have finished. The raw data is still readable by anyone who opens devtools, same as `/daily`.
- Names: 2 to 12 characters, letters, numbers, single spaces. `NAME_BLOCK_STRONG` (blocked anywhere, leetspeak and repeated letters caught) and `NAME_BLOCK_WORD` (whole word only, to spare Cassandra, Hancock, Sussex) in `index.html`. The strong list is also compiled into the security rules by `marketing/tools/build_firebase_rules.js`; re-run and re-paste the rules after editing it. To remove a bad name or a fake score: Firebase console > Realtime Database > Data > `names/<date>/<uid>` or `scores/<date>/<uid>` > delete.
- Rules: one score per uid per day (write-once), only the owner may write its own score and name, `at` must equal server `now`, strikes 0 to 40, time 10 s to 24 h, names re-checked against the strong list. Source: `marketing/tools/firebase-rules.json` (the complete rules, `daily` included; paste over everything in the console).
- Not cheat-proof (no accounts, answers are in the page source, a private window gets a fresh identity). Proportionate for the current audience; if it gets abused, the next step is server-side validation in Cloud Functions (Blaze plan).
- `FIREBASE_API_KEY` empty in `index.html` = the feature is dark (no auth calls, no Top 10 tab, no leaderboard lines). Personal stats work either way.

## 5. Visual Design

- Dark theme with a seasonal swap. CSS custom properties in `:root` hold the default palette: background `#0f1117`, accent blue `#5b8cff`, accent purple `#7c5bff`, solved green `#35c47c`, strike red `#ff4757`, hint gold `#ffd166`. The SEASONAL THEME script in `<head>` sets `html[data-season="<name>"]` from the US Eastern date, every year, before the page paints. Each season swaps in its own palette, its `-<name>.png` icons, and a win-screen effect:
  - **fall**: from the first day of fall (September equinox, computed astronomically) through November 30. Espresso `#17110d`, pumpkin `#f28c28`, maple `#c8402c`, moss green `#6f9a3c`, strike red `#d9412f`, hint gold `#f2b544`. Falling leaves on the win screen (`dropLeaves()`).
  - **christmas**: all of December (added 2026-12-11; fall used to run until the December solstice). A snowy winter night `#0a161b`, Christmas red `#f0434e` to `#be1c36` for the logo, START and tabs, holly green `#2aa55c`, strike red `#ff4d5a`, star gold `#ffd14d`. Made more wintery later the same day at the user's request: tiles are snow white with dark letters, the logo wears a cap of snow, and light snow falls behind the board and the intro card. Because red is the strike color, the given letters (anchor word, free first letters) sit on ice blue and the focus ring is frost blue `--frost: #a9dcff` (`--focus-ring`) instead of the red accent, so the board still reads blue = given, gold = hint, green = solved, red = strike. The win title fades green to gold, snow falls on the win screen (`dropSnow()`), and the footer sparkle becomes a tree.
    - *White tiles:* the Christmas block sets its material list (see "The finish" below) to snow: an empty tile is snow in shadow (`--slot-bg: #e3edf4`), a typed one stands up bright white with dark ink, and the given letters are ice blue (`--given-top: #e6f4ff`, ink `#135fa8`).
    - *Snow on the logo:* both `.logo` headings carry `data-text="WordFlow"`. In this season `::before` draws a white copy nudged upward and `::after` redraws the red gradient on top, which leaves snow on every upward edge. It is plain text, so it follows whatever system font the device uses.
    - *Background snowfall:* `body::before`/`::after` and `#intro-overlay::before`/`::after` are fixed layers of repeating dots that slide down by exactly one pattern height on a loop (transform only). They sit behind the content, never catch taps, and stop moving under reduced motion. `body` is transparent in every theme (the background color is on `html`), so the layers show above the page background.
  - Both effects are skipped under reduced motion. Preview with `?season=fall`, `?season=christmas` or `?season=off`. To add another season: a `data-season` CSS block, `<name>`-suffixed icons, a date range in that script, and its name in the script's `SEASONS` list.
- **The finish (added 2026-12-11, shared with WordSpan, at the user's request "so that it matches").** Nothing about the rules, scoring or wording changed; only the look.
  - *Materials:* each theme sets one list of plain colors in its palette block (`--slot-*`, `--tile-*`, `--given-*`, `--gold-*`, `--ok-*`, `--bad-*`, `--btn-edge`). A piece is a face running from `-top` to `-bot` on a darker `-edge`. A new theme must set the whole list.
  - *Typeface:* Fredoka (`fonts/fredoka.woff2`, open license in `fonts/OFL.txt`) for the logo, tiles, numbers, badges and buttons; sentences stay in the system font.
  - *Icons:* drawn, not emoji. The shapes are `<symbol>`s in one `<svg>` at the top of `<body>`; use `<svg class="ico"><use href="#i-name"/></svg>` in markup and `icon("name")` in the script. The share text still uses emoji (it leaves the page), and so do the fall leaves and the Christmas tree in the footer.
  - *Backdrop:* a fixed layer on `html::before` (a wash of light plus film grain) behind everything; the Christmas snow sits in front of it.
  - *Main buttons* (START, Next Letter, Share, Save) are glossy pieces that sink when pressed; the rest are quiet dark buttons with a light rim. Panels (win modal, stats, past puzzles) are lit along the top edge.
  - *Effects:* one full-screen canvas, `#fx`, drawn by the `fx` module: sparks (`fx.burst`) and the win-screen confetti (`fx.confetti`, default theme only; fall keeps its leaves, Christmas its snow). `#vignette` is the red flash on a strike. All of it is off under reduced motion.
  - *Top 10:* the first three places wear gold, silver and bronze badges.
  - *Desktop:* from 720px wide the chain sits on a panel of its own.
- Tile states: **empty** (a hollow in the board), **typed** (a raised keycap with the player's letter), **anchor** and **given** (blue keycap: the top word and each free first letter; the anchor glows a little), **hinted** (gold keycap, locked reveal), **solved** (green keycap). The intro demo board teaches these states visually.
- Mobile-first, max content width 480px. Typing on mobile works via a hidden input (`#ghost-input`) that summons the keyboard; desktop uses direct keydown.
- Animations: tile flip-in (`flipIn`, rotateX), a small pop when a letter is typed or revealed, row shake on wrong guess, strike-counter pop, timer pulse when low, START button breathing glow with a band of light crossing it, the win medal stamping in, modal fade/spring.
- Branding assets in repo: `wordflow-app-icon.png` (1024², white W on a blue-purple tile with a gold chain link), `wordflow-banner.png` (1200×630 Open Graph image), `favicon.png` (64), `apple-touch-icon.png` (180). Fall versions of the three icons carry a `-fall` suffix (pumpkin-to-maple tile on espresso). Christmas versions carry a `-christmas` suffix (snow-capped red tile chained to a green one, snow in the sky); they are generated from the default icons by `marketing/tools/make_christmas_icons.py`. The same script writes `wordflow-logo-christmas.png`, the artwork with no background (transparent, no snowflakes, cropped to the tiles). The intro screen shows that cutout in December instead of the drawn mark, at the user's request on 2026-12-11; the favicon and home-screen icons keep their solid background because iOS fills a transparent icon with black. The banner has no seasonal version since link crawlers do not run JS. Full social metadata is in the `<head>`.

## 6. Deployment & Operations

- Hosting: GitHub Pages from `main` branch root. **Deploy = `git push`** — live at dailywordflow.com within ~1 minute. No build step.
- Domain: `dailywordflow.com` via Porkbun; 4 A records → GitHub Pages IPs (185.199.108–111.153), CNAME `www` → `mscissors.github.io`, `CNAME` file in repo. HTTPS enforced, cert auto-renews.
- The old URL `mscissors.github.io/wordflow` redirects to the domain.

---

## 7. HOW TO AUTHOR NEW PUZZLES (guide for AI assistants)

New puzzles are appended to the `PUZZLES` array in `index.html`. Each entry is an array of 8 uppercase strings plus a comment listing the connecting phrases.

### Hard rules (every chain MUST satisfy all of these)
1. **Exactly 8 words.** Word 1 is the revealed anchor; words 2–8 are guessed.
2. **Every word is a standalone English dictionary word, 6 letters or fewer.** No proper nouns as words (KEY WEST is acceptable because KEY and WEST are both common words; the *phrase* may be a name, the *words* may not be obscure).
3. **Every adjacent pair, read top-to-bottom, forms a genuinely common two-word phrase or collocation.** "Common" means an average adult American would recognize it instantly: `secret agent`, `rush hour`, `bench press`, `game over`.
4. **Compound links are allowed if the compound is widely known.** `SNOW → BALL` (snowball) and `RAIN → BOW` (rainbow) are fine, as are spoken phrases like `SPACE → BAR`. What matters is that an average adult instantly recognizes the join, not whether it is conventionally written with a space. Obscure or technical compounds still fail rule 3. *(Revised 2026-07-19: this rule previously banned compounds outright. The ban was stricter than the genre norm, since commercial word-chain games such as Chainlink and web games like ChainWhich and COMPOUND all permit them, and it disqualified some of the most guessable links available, which the game needs while average strike counts sit above target. Rule 7 below now carries the quality burden that this rule used to.)*
5. **No word appears twice in the same chain.**
6. Family-friendly: no profanity, slurs, drugs, or innuendo-dependent phrases.
7. **The chain must PIVOT in meaning at least twice.** A pivot is a link where the shared word changes sense or subject: `BALL PIT → PIT STOP` (playground to motor racing), `DOOR BELL → BELL PEPPER` (chime to vegetable), `BAR STOOL → STOOL PIGEON` (furniture to informant). A chain where all 8 words sit in one topic is rejected even if every individual link is valid: `PEANUT BUTTER CUP CAKE POP CORN BREAD BOX` is seven legal food links and a bad puzzle. Also reject links between synonyms (`HOUND → DOG`), which stall instead of turning. This rule, not rule 4, is what keeps chains interesting.

### Quality guidelines (strive for these)
- **Surprising turns make the fun.** The best chains pivot meaning mid-stream: `PARTY → FOUL → PLAY → DATE` or `KEY → WEST → COAST → GUARD`. A chain of same-topic words is boring.
- **Avoid ambiguous forks near the top of the chain.** If the anchor is DOG, the second word could be PARK, HOUSE, FOOD, BONE... The player only has letter-count + the free first letter + timer reveals to disambiguate; that's acceptable mid-chain but frustrating at word 2. Prefer anchors whose first link is strongly determined (SECRET → AGENT).
- **Mind the bottom of the chain**: there is no bottom anchor, so the final word is constrained only by the word above it. End on a strongly-bound phrase (`GAME → OVER`, `SOAP → OPERA`) rather than a loose one.
- Mix word lengths; 3-letter words (BOX, TAG, BAR) feel snappy between longer ones.
- Reusing a word across *different days* is allowed but avoid reusing a whole phrase pair, and vary anchors.
- Difficulty knob: shorter words + more famous phrases = easier. Aim for a solver finishing at roughly 3–8 strikes.

### Verification procedure (do this for every candidate chain before adding)
1. Read each adjacent pair aloud in order; confirm each is a real, common phrase *in that word order* (`PRESS BOX` and `BOX PRESS` are not interchangeable).
2. Check every word: ≤6 letters, real word, correctly spelled, uppercase.
3. Count: exactly 8 words, no duplicates.
4. Simulate a solve: for each hidden word, ask "knowing only the word above (and the letter count), is this guessable within a few 15-second reveals?" If a word is only obvious in retrospect, the chain is too hard.

### Adding puzzles to the game
1. In `index.html`, find `const PUZZLES = [`.
2. Append new entries at the **end** of the array (never reorder or edit *earlier* entries once their day has passed — the day-to-chain mapping is positional, and reordering changes which chain a given date serves).
   - Entries whose day has **not** yet arrived may be freely reordered, edited, or replaced: nobody has seen them. Index `n` is served on launch date + `n` days, so compute today's offset before touching anything and leave index 0 through today's index alone.
   - If you reorder programmatically, normalize the trailing comma on every chain line. The last entry in the array has none, and once it moves into the middle, `["A"]` followed by `["B"]` parses as a property access and silently yields an `undefined` element instead of a syntax error.
3. Format (match existing style):
   ```js
   ["ANCHOR", "WORD2", "WORD3", "WORD4", "WORD5", "WORD6", "WORD7", "WORD8"],
   // anchor word2, word2 word3, word3 word4, ... (list all 7 phrases)
   ```
4. Editing **today's** chain mid-day is safe from a data-integrity standpoint (players' saved progress auto-resets via the chain signature) but resets everyone's progress — avoid unless necessary.
5. Deploy: `git add index.html && git commit -m "..." && git push`.

### Examples

ACCEPTED. All spoken two-word phrases, and it pivots (frog leg to leg room, room key to Key West):
```js
["ROYAL", "FAMILY", "TREE", "FROG", "LEG", "ROOM", "KEY", "WEST"],
// royal family, family tree, tree frog, frog leg(s), leg room, room key, key west
```

ACCEPTED. Heavy on glued compounds, which rule 4 used to forbid, but every
join is instantly recognizable and the senses keep turning (a road trip becomes
a tripwire, a wire becomes a wiretap):
```js
["NIGHT", "LIFE", "GUARD", "RAIL", "ROAD", "TRIP", "WIRE", "TAP"],
// night life, life guard, guard rail, rail road, road trip, trip wire, wire tap
```

REJECTED. Seven perfectly valid links, but all 8 words are food and the chain
never changes subject. This is the rule 7 failure mode:
```js
["PEANUT", "BUTTER", "CUP", "CAKE", "POP", "CORN", "BREAD", "BOX"],
// peanut butter, butter cup, cup cake, cake pop, pop corn, corn bread, bread box
```

---

## 8. Known Constraints & Future Ideas

- Stats are unauthenticated and spoofable by a motivated actor (acceptable for current scale).
- Puzzle list is public in the page source — solutions are viewable by anyone who opens dev tools (inherent to serverless design; acceptable).
- The rotation repeats silently once it runs out. `PUZZLES` holds **200 chains** as of 2026-12-11, so index 0 is served again on **day 201 = 2027-02-03**; extend the array before then to avoid repeats. *(This line has gone stale many times now: "21 chains / 2026-08-08", "42 / 2026-08-29", "60 / 2026-09-16", "90 / 2026-10-16", "120 / 2026-11-15", and "150 / 2026-12-15". Recompute it from `PUZZLES.length` whenever you add chains rather than trusting the prose. Note also that a count here describes the LOCAL file: on 2026-08-29 live was three commits behind and serving only 42, so check production separately before claiming what players see.)*
- Ideas floated but not built: streak tracking, strike-count distribution graph ("you beat X% of players"), hard mode (10-second timer), first-letter-free variant for the final word (superseded 2026-07-22 by giving every word a free first letter). *(An untimed variant with no countdown was tried on 2026-07-22 and reverted the next day in favor of the timer — it made the game too easy; the free first letter stayed.)*
