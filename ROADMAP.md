# Pallas roadmap

Living document. Update it at the end of every session: move items between sections, tick acceptance criteria, add bugs and decisions. Dates are absolute. Audit baseline: **2026-10-20, commit `027e2ca` on `main`** (the live site).

## Priorities (owner's order, 2026-10-20)

1. Persistent progress and resume
2. Literature library
3. Cinema metadata
4. Skip and undo (after the interactions are designed)
5. Taste-analysis engine
6. Personalized Taste Profiles
7. Taste development and Journal
8. Future expansion: complete the IMDb Top 250 and NYT Top 100, the Taste Spectrum, optional accounts

---

## Audit — what exists today (2026-10-20)

| Area | State |
|---|---|
| Home | Built and approved. |
| Film screen | Built and approved: TV with registered overlays, like swipe, dislike power-off, counter, corner bar links. |
| Literature screen | Built and signed off: cover, opening, page turns, dog-ear, tear-out with drag, torn stack, keyboard. |
| Quick-view drawer | Both screens: shelves of responded films / books, liked-disliked and dog-eared-torn-out tabs. |
| Votes | Like / dislike per still and per passage in `localStorage['pallas.votes']`, by stable id. |
| Cinema library | 89 stills across 35 films, each with source, attribution, palette, palette notes, lighting, composition, framing, camera and tags (free text). |
| Literature content | 5 stand-in passages from the handoff (Gatsby, Mrs Dalloway, The Dead, The Awakening, The Sun Also Rises); none from the NYT list; one passage per book. |
| Not built | Resume position, skip, undo, timestamps, sessions, analysis engine, Taste Profiles, Journal, educational content, export / reset / delete, accounts, reduced motion, designed touch behaviour, automated tests. (Most of this was built later; see the sections below and "Handoff update 2".) |

## Completed

- [x] Site implemented from the Claude Design prototype, renamed Pallas and rebuilt to the approved handoff (2026-10-17 → 2026-10-20).
- [x] Film screen to the approved revision; dislike power-off rebuilt and approved (2026-10-20).
- [x] Literature book, dog-ear and tear signed off (2026-10-20).
- [x] Quick-view drawer and shelves on both screens.
- [x] Per-still and per-passage votes in localStorage.
- [x] Cinema library to 89 stills / 35 films.
- [x] GitHub and Vercel deployment.
- [x] `CLAUDE.md` and `ROADMAP.md`.
- [x] Five NYT passages live in the book (2026-10-21).
- [x] Cinema metadata for all 89 stills; taste engine; simulated-user tests; skip and undo data handling; Taste Profile and Journal data foundations (2026-10-21, `feature/pallas-overnight`, not merged).
- [x] Handoff update 2: home objects and your-taste bar, the shelf with fly-in, the phone remote, the phone single-page book, the Taste Profile sorting table (2026-10-27, `feature/handoff-update-2`, not merged).
- [x] Pallas moved into `works/pallas/` so the repository root can hold the Cultural Capital site (2026-10-27, `main`, see "Site structure" below).
- [x] Cultural Capital site at the root: Home (`/`, with the works section), About (`/about/`), Contact (`/contact/`, forwards to culturalcapital.studio), from the Claude Design export (2026-10-27, `main`, see "Cultural Capital site" below).

## In progress

### 1. Persistent progress and resume — built 2026-10-20 on branch `feature/persistence`, awaiting merge to `main`

**Approach:** one versioned, append-only event log in `localStorage['pallas.v1']`, behind a single module `js/store.js` (`Pallas.store`). No dependencies; synchronous; survives refresh and restart; holds tens of thousands of events. IndexedDB only if reflections or saved profiles outgrow it. The existing `Pallas.votes` interface stays as a thin view over the store, so the approved screens and drawer keep working unchanged.

```js
{
  schema: 1,
  owner: { anonId: '<uuid>', createdAt, accountId: null },   // accountId reserved for future accounts
  events: [ { id, t, area: 'cinema'|'literature', item, work, kind: 'like'|'dislike'|'skip'|'undo', undoes?, session, migrated? } ],
  sessions: [ { id, area, startedAt, endedAt? } ],
  cursors:  { cinema: '<itemId>', literature: '<itemId>' },
  lastActive: { cinema, literature },
  profiles: [],       // Taste Profile snapshots, never overwritten (priority 6)
  encountered: {},    // techniqueId -> { first, count } (priority 7)
  reflections: []     // personal reflections (priority 7)
}
```

The current judgment of an item is its latest event that has not been undone. `pallas.votes` is migrated once into events marked `migrated: true` and left in place, read-only.

Browser storage does not synchronise between devices and is lost if site data is cleared; accounts (priority 8) address that.

*Acceptance criteria:*
- [x] Every like and dislike is saved immediately; no Save button.
- [x] **Refresh:** counts, shelves and drawer contents survive a refresh, and each screen resumes where it left off (tested in the pane on both screens).
- [x] **Restart:** the same holds after quitting and reopening the browser on the same device (localStorage persists across restarts; covered by the reload test; worth one manual check in your own browser).
- [x] **Independence:** cinema actions never change literature state or position, and vice versa.
- [x] **No repeats:** after a vote, the next work shown is one not yet evaluated; evaluated works return only when everything has been evaluated or the user explicitly revisits (Previous / Next in the book).
- [x] **History is preserved:** a new discovery session does not delete earlier events; re-votes are new events.
- [x] Migration from `pallas.votes` preserves every existing vote.
- [x] Storage failures (private mode, quota) fall back to memory without errors.
- [x] Store API supports skip, undo, new session, export, reset one area and delete everything, with tests (UI for these waits on designs).
- [x] Automated tests pass: `node --test tests/store.test.js` (13 tests).

*Waiting on design (Claude Design):* the returning-user prompt (continue / start a new session), and the state shown when every work has been evaluated. Until then the screens resume silently, and when everything is evaluated they continue in library order.

## Next

### 2. Literature library — started 2026-10-21 on branch `feature/literature`

Built: `library/literature.json` (version 2) with books keyed by slug, any number of passages per book, source and attribution fields, and literary metadata split into `observed` (narrative voice, person, tense, prose style, rhythm, pacing, imagery, techniques) and `interpretation` (tone). `js/book.js` loads every passage marked `ready`; until at least one is ready, the handoff stand-ins in `library/excerpts.json` keep the book working. Tested in the pane for both paths, including dog-ear votes saved by passage id and resume.

First batch: excerpts verified 2026-10-21 at their official or authorised sources (correcting the earlier note that none were found). Each record has the source URL, verified date, ISBN and edition, attribution, a locator (first and last words, chapter or page), info-page notes, and observed / interpretation metadata written from a reading of the passage.

| Book | NYT rank | Source | Status |
|---|---|---|---|
| My Brilliant Friend — Elena Ferrante, tr. Ann Goldstein | 1 | Diane Rehm Show, Scribd excerpt used with Europa's permission, p. 27 | ready |
| Wolf Hall — Hilary Mantel | 3 | Macmillan, Read Excerpt | ready |
| Austerlitz — W. G. Sebald, tr. Anthea Bell | 8 | Penguin Random House Canada excerpt | ready |
| Never Let Me Go — Kazuo Ishiguro | 9 | KCRW, excerpt supplied by Dial-A-Book | ready |
| Gilead — Marilynne Robinson | 10 | Macmillan, Read Excerpt | ready |

**Imported 2026-10-21:** the owner supplied the five texts; each was imported at its locator range (the pasted excerpts ran longer), with line-break artefacts in the My Brilliant Friend paste restored ("togo" to "to go" and similar). The validator reports 5 ready. Tested in the book: every excerpt and info page ends clear of its folio, Next cycles all five, a dog-ear vote saves by passage id, and the book resumes at the saved passage. The import file is reset to its blank template after each import.

**Shortened 2026-10-21 to keep the designed 14.5 px type** (owner's decision): each passage is a contiguous run of whole sentences that fits one page. My Brilliant Friend now starts at "I remember the violet light" (99 words). Wolf Hall ends at "is unraveling." (92). Austerlitz is the novel's first two sentences, ending "only by name." (80). Never Let Me Go ends at "a complete waste of space." (111). Gilead is unchanged (120). Locators and the technique notes that quoted removed lines were updated to match. The page holds about 115 words in one paragraph, less with paragraph breaks; measure before choosing a range. `fitExcerpts()` in `js/book.js` stays as a safety net and is a no-op for all five; it still scales the facing info notes slightly (0.88–0.96) where they run long.

**Batch import workflow** (built and tested 2026-10-21 with throwaway text, then reverted):
- `library/import/passages.txt` has one `=== <passage id> | <title> — <author> ===` block per passage, with the expected first and last words and the source as `#` comments.
- `node tools/import-passages.js [file]` matches each block by passage id or book title, checks that the text starts and ends at the locator (straight or curly quotes and dashes both accepted), and imports nothing if any block fails, printing the exact error. On success it writes the text, sets `status: ready`, keeps a `.bak`, and runs the validator.
- Empty blocks are skipped, so batches can be partial.

Scaling to 100 books: (1) add each book to `books` and its passages to `passages` with source, attribution, locator and metadata (status `needs-text`); (2) regenerate the template so it lists every `needs-text` passage; (3) paste texts in batches of any size and run the importer; (4) the validator enforces the schema and the book shows every ready passage. Several passages per book use ids `<book>-01`, `<book>-02`…; titles then no longer identify a single passage, so blocks must use the id.

**Second batch, 2026-10-21 (research by ChatGPT Work, 2026-10-20):** 20 more books integrated with `node tools/import-research.js library/import/research/pallas-literature-research.csv library/import/research/features-2026-10-20.json`. They are ranks 2, 4, 7, 13, 14, 15, 17, 18, 22, 23, 27, 28, 34, 37, 39, 49, 72, 78, 82 and 93; five are in translation. Each record has bibliography (original and first-English year, language, translator, genre), the verified excerpt URL and date, an attribution, anchors, section and retrieval boundaries, and Work's craft analysis (voice, prose style, rhythm, pacing, imagery, techniques, tone, craft explanation). Claude added vocabulary features mapped only from Work's descriptions, marked *provisional*. The research CSV and report are kept in `library/import/research/`.
- **All 20 are pending.** Work's import file contains placeholders only, with no passage text and no reuse permission established, and nothing from it was imported as literature. The book still shows the five ready passages, and no votes or progress changed.
- **To make one live:** paste its text into `library/import/passages.txt` (regenerate the template with `node tools/make-import-template.js`) and run `node tools/import-passages.js`. The importer refuses placeholder text. It saves real text but keeps the passage pending until it also has info-page notes (author, work), a note for each technique, the publisher, and a feature check against the text. The validator lists what each pending passage needs (`node tools/validate-literature.js --verbose`).
- Research anchors can sit slightly inside the passage (`startWithin` / `endWithin`), unlike the owner's exact locators.
- Duplicates are blocked by research id, book slug, and title with author; re-running the batch adds nothing. The validator also blocks duplicate NYT ranks.
- Vocabulary grew with a `form` dimension (novel, short story, literary nonfiction, testimony, poetry), a `testimony` narration, and 11 devices (prolepsis, analepsis, anaphora, simile, personification, irony, understatement, pastiche, montage, ekphrasis, delayed disclosure).
- Tests: `tests/literature-tools.test.js` runs on a temporary copy of the library.

*Accept when:* ~~the 5 passages above are `ready` and load in the book~~ (done 2026-10-21); then 20 passages; the stand-ins retired once list passages are live; ranks beyond the top ten checked against the NYT list.

### 3. Cinema metadata — built 2026-10-21 on `feature/pallas-overnight`

- **Vocabulary:** `library/vocab/cinema.json` defines every term with a definition (it doubles as the glossary). Each dimension has a basis: `measured` (computed from pixels), `observed` (seen in the image) or `interpretation` (subjective). Thresholds for measured terms live in the same file.
- **Measured** (`node tools/measure-stills.js`, free and deterministic with macOS `sips`): tonal key, contrast, saturation, toned print, colour temperature, dominant hues, tonal symmetry, surface detail, plus raw metrics and a five-colour palette. Letterbox bars are trimmed first. Re-run any time; it never touches observations.
- **Observed:** all 89 stills viewed one by one and recorded in `library/import/cinema-observed.txt` (light quality, key-light direction, apparent source, shot scale, angle, composition devices, depth of field, spatial layers, figures, setting). Applied with `node tools/apply-observations.js`, which rejects any term not in the vocabulary. "-" means the image does not show enough.
- **Interpretation:** atmosphere terms, marked `subjective: true`, stored apart from observation.
- Output: `library/cinema-metadata.json`, keyed by still id; the free-text notes in `stills.json` are unchanged.
- *Accept when:* ~~all 89 stills validate, observed fields use only vocabulary terms, no interpretive term in observed, validator reports zero errors~~ done: `node tools/validate-cinema.js` reports 89 observed, 0 errors; `tests/cinema-metadata.test.js`.
- **Audit 2026-10-21** (`docs/cinema-metadata-audit.md`): 16 stills re-examined at full resolution, with 10 unchanged and 6 fields corrected (light source or setting read from context rather than the image). Vocabulary version 2:
  - `focus: flat` is retired. Twelve stills are now undetermined for focus.
  - Measured symmetry is relabelled *tonal* symmetry.
  - `atmosphere: nostalgic` is retired, because it depended on period.
  - "Practical light" now requires a visible source.
  - A new observed `medium` dimension records live action or animation (13 animated stills).
  - Undetermined values are listed per still in `observed.undetermined`.
  - Extra dimensions go in `library/import/cinema-observed-extra.txt`.
  - Broad terms such as medium contrast (66 of 89) are documented. Changing the contrast cut-points is a question for the owner.
- Limitations: tonal symmetry measures mirrored brightness, not mirrored shapes, so dark, even frames can score high; the composition term "symmetrical" is the viewer's judgment. Observations were made from a 560-pixel copy, by Claude, in one pass; the owner may want to review a sample.

### 4. Skip and undo — data handling built 2026-10-21; controls wait on designs

- Store: `skip`, `undo` (steps back one judgment at a time, never deletes; an undone re-vote restores the earlier vote; an undone skip reopens the work) and `lastUndoable(area)` to tell a future control whether undo is available.
- Screens: `Pallas.cinema.skip() / .undo() / .canUndo() / .busy` and `Pallas.literature.skip() / .undo() / .canUndo() / .busy`. Both refuse while a sequence runs. Skip in the book turns the page like Next; undo returns to the restored still or passage, and the drawer counts, shelf and torn stack update from the votes.
- No visible controls were added. Undo and cinema skip cut directly, because no transition is designed for them.
- Book votes now record the book slug as the work; earlier events recorded the passage id, and the engine reads works from the library, so nothing breaks.
- Tested: store tests (skip, undo, re-vote, persistence across reloads) and in the pane: cinema skip and undo, undo after a like (refused while the like sequence ran), book skip with page turn, undo after a tear-out (passage restored, torn stack emptied). The pane's saved progress was backed up and restored.
- *Remaining:* designs for the controls and their transitions (Claude Design), then wire them to the functions above.

### 5. Taste-analysis engine — built and tested 2026-10-21; version 1.1.0 after stress testing

- `js/taste/` (stats, features, analyse, profile, index): one engine for both areas, deterministic, no LLM, no paid service. Method, assumptions and limitations: `docs/taste-engine.md`.
- Per characteristic: Fisher's exact test against the person's own likes and dislikes, Benjamini–Hochberg correction, Wilson interval. Strength labels (tentative, emerging, well supported) come from those numbers only. Well supported needs evidence from at least two films or books.
- Characteristics that always co-occur are reported together. Confounded findings are marked `explainedBy` the stronger one (Cochran–Mantel–Haenszel). Combinations must beat each part. Spread reads focused, mixed or broad. Reversed judgments are listed.
- Inputs are never modified. Every result records the engine version and thresholds, so profiles can be recalculated from the event log at any time.
- *Tests:* `tests/taste-engine.test.js` checks reference values for every statistic, agreement with direct counts, determinism, six simulated users, and false-discovery control (2 of 30 random users get a well-supported finding, the expected rate).
- **1.1.0 (stress-tested, `docs/engine-stress-report.md`):** `node tools/stress-engine.js` runs 16 scenarios × 100 simulated users. Changes made only where the numbers showed a weakness:
  - work-level and leave-one-film-out checks, so repeated stills from one film count once
  - a two-way confounding test that separates *explained by* from *goes together with*
  - combinations that must hold beyond the single findings and show an interaction (spurious combinations fell from up to 68% of users to 0–2%)
  - grouped terms (close shots, distant shots, off-level camera), lifting recovery of a rare preference from 3% to 78%
  - signatures built only from emerging and well-supported findings, with hedged wording
  - profiles record the vocabulary version, and `Pallas.taste.staleness(area)` says when to regenerate
- *Remaining:* real-user calibration once there is real data. Literature findings wait on more passages, since five cannot support any.

### 6. Personalized Taste Profiles — data foundation and interpretation layer built 2026-10-21; screen waits on design

- **Interpretation layer** (`js/taste/interpret.js`, `docs/interpretation-layer.md`) turns findings into grounded prose, separately from the statistics:
  - themes named from craft qualities in `library/vocab/qualities.json`
  - combinations, and conditions within a liked characteristic
  - separate strands, aversions, and stated uncertainty
  - specific liked and disliked works for each claim
  - a verifiable `check` on every claim
- Fourteen simulated people's interpretations, with their hidden rules and verification: `docs/examples/interpretations/README.md`. Tests: `tests/interpret.test.js`.
- Snapshots save the reading beside the statistics (`reading`), and the Journal shows it.

- Profile snapshot format `pallas.taste-profile/1` (`docs/taste-profile-format.md`): signature, preferred and disliked characteristics with evidence and statistics, combinations, confidence (`evidenceLevel` and per-finding strength), glossary terminology, limitations, an empty `interpretations` slot for later AI commentary, and `regeneratedFrom`.
- Store: `profiles(area)`, `latestProfile`, `deleteProfile`. Browser: `Pallas.taste.profile / snapshot / regenerate / lastChange`.
- **For review:** `docs/examples/taste-profiles/README.md` (regenerate with `node tools/example-profiles.js`).
- *Remaining:* ~~the results screen (Claude Design)~~ built 2026-10-27 as the Taste Profile sorting table (`js/taste-screen.js`), and owner review of the example wording.

### 7. Taste development and Journal — data foundation built 2026-10-21; screen waits on design

- `js/journal.js` builds `pallas.journal/1` from the store export and the libraries. It covers evaluated works with history, skips, reversed preferences, activity by month and session, techniques encountered, profile history and changes, and reflections. Reference: `docs/journal-data.md`.
- Store: reflections with edit history and delete; `resetArea` also clears that area's profiles and reflections; `encountered()` is reserved for explicit learning content.
- *Remaining:* Journal and educational-content designs; deciding which dimensions count as techniques (`TECHNIQUE_DIMENSIONS`).

### 8. Future expansion

- Complete the IMDb Top 250 (cinema) and the NYT 100 Best Books of the 21st Century (literature).
- Taste Spectrum: mainstream vs niche, focused vs eclectic, unusual combinations; no population-based scores without real comparative data.
- Optional accounts and cross-device sync (Supabase Auth and Postgres are candidates); discuss before adding any dependency or paid service. The event log's uuids and `owner.accountId` allow merging on sign-in.
- AI-generated interpretations with controlled, approved costs.

### Deferred technical work

- [x] Literature touch interactions for mobile (2026-10-21): with a finger, a tap on the passage page previews the tear and only a deliberate leftward drag tears it; a first tap on the info page lifts the corner and a second tap within about three seconds folds it. Mouse behaviour is unchanged.
- [ ] Reduced-motion accessibility for the TV and the book.
- [ ] Higher-resolution book photography per the photography brief.
- [ ] Safari and Firefox testing, especially CSS 3D and `-webkit-mask-composite`.
- [~] Responsive behaviour of the TV and the paperback on phones and tablets (2026-10-21): tested at 320, 375, 390, 430 and 768 px and in landscape, with no horizontal scrolling and nothing clipped. TV buttons have 44 px touch areas. Reading on phones in portrait: one page at a time, approved and built 2026-10-21 (`docs/proposals/mobile-book.md`).
- [x] Lazy-load stills (2026-10-21): the current still, its neighbours and the next one load at once, and the rest load when the browser is idle. Tested in the pane: 3 requests at start instead of 89, both images of the like swipe fully loaded, all 89 loaded in the background.

## Karamo Carryall Brief, N 003 (2026-12-01, `feature/karamo`)

- New page `works/karamo/index.html` (served at `/works/karamo/`): the Karamo intro (four lines, VHS static between them, about 7.5 s, ending dimmed over the model photo and fading out; scrolling fades it early), then the front and back pair, the photo of the two men, and the three views (front, interior, strap down). Designed in Claude Design ("Handbag website redesign", artboard Main) and approved by the owner in chat. Self-contained: its own styles and script, Archivo from Google Fonts, photos in `works/karamo/img/` (product photo backgrounds whitened to sit on the page).
- Home: an N 003 entry above the essays, built from the approved "culturalcapital.world homepage entry (N 003)" artboard: title "karamo / carryall brief", the bag on white (`/site/assets/karamo.jpg`), kicker OBJECT · LEATHER GOODS · MENSWEAR, the owner's two-line description, and "Meet the Karamo Carryall Brief". Title, photo and button all link to `/works/karamo/` in the same tab.
- `#works` now marks the newest work (Karamo); Pallas's section is `id="pallas"`. `tests/thoughts.test.js` checks essays sit above `id="pallas"`. New essays are still written between the thoughts markers, below Karamo.
- Open: the kicker words and the DEC 2026 date are placeholders to confirm; `check-site.js` does not scan `works/karamo/` (it only follows `works/pallas/`).

## Known bugs and limitations

| # | Issue | Status |
|---|---|---|
| 1 | Both screens restart at item 1 and re-present evaluated works | Fixed on `feature/persistence` |
| 2 | No skip or undo controls (data handling done) | Waiting on designs |
| 3 | All stills load eagerly on the film screen | Fixed on `feature/pallas-overnight` |
| 4 | Only tested in Chromium | Deferred |
| 5 | Literature content is stand-in until list passages are supplied | Fixed on `feature/literature`: five NYT passages live |
| 6 | No reduced-motion support, no designed touch behaviour | Deferred |

## Overnight session 2026-10-21 (`feature/pallas-overnight`)

All work is committed on the branch. Nothing is merged to `main`, pushed or deployed. Checks: `node --test tests/*.test.js` (48 tests) and `node tools/check-site.js` (references, syntax, data, validators). A browser pass found the approved screens unchanged, with no console errors; the pane's saved progress was backed up and restored around each test.

**Continue tomorrow:**
1. Review `docs/examples/taste-profiles/README.md` and a sample of `library/import/cinema-observed.txt` against the stills.
2. Answer the questions below.
3. Merge `feature/pallas-overnight` when satisfied. The branch already contains `feature/literature`.

### Questions for Review

1. **Observed cinema metadata.** Claude recorded every still from a 560-pixel copy in one pass. Should the owner spot-check a sample, or should a second pass be made by another method?
2. **Atmosphere terms.** The engine counts them, marked subjective. Should profiles use interpretive terms at all, or only measured and observed ones?
3. **Wording of signatures.** The templates are "A clear / developing leaning towards …", "Early signs of …" and "Less drawn to …". Do they fit the voice, and do they avoid any hint that a dislike is a mistake?
4. **Thresholds.** The engine needs 8 judgments before anything is reported and 30 before a profile is "established". Strength labels use the conventional *q* < 0.05. Keep these?
5. **Techniques for the Journal.** Which dimensions count as craft techniques (`TECHNIQUE_DIMENSIONS` in `js/journal.js`)?
6. **Skip and undo controls.** These need designs, including whether skipping a still or undoing should have a transition (currently a direct cut).
7. **Literature register terms** (restrained, lyrical, experimental, ornamental) are interpretations recorded by Claude for the five passages. Keep the four terms?

## Overnight session, phase 2 (2026-10-21, `feature/pallas-overnight`)

All work is committed and pushed to the branch behind draft PR #1. Nothing is merged or deployed. Checks: `node tools/check-site.js --tests` (references, syntax, data, both validators, 64 tests).

| Milestone | Status |
|---|---|
| 1. Twenty researched books | Done. 25 literature records: 5 live, 20 pending text (Work's file held placeholders only). Importer, template generator, duplicate guards and tests are in place. |
| 2. Cinema metadata audit | Done. 16 stills re-examined, 6 fields corrected, vocabulary version 2 (two retired terms, clearer definitions, `medium` added, undetermined values recorded). `docs/cinema-metadata-audit.md` |
| 3. Engine stress test | Done. `tools/stress-engine.js`, `docs/engine-stress-report.md` |
| 4. Engine improvements | Done. Engine 1.1.0; also fixed a store and Journal bug where a skip could hide a vote. |
| 5. Example profiles | Done. Ten simulated people with hidden rules and draft interpretations: `docs/examples/taste-profiles/README.md` |
| 6. Readiness | Lazy-loaded stills, profile staleness check, and a site check that runs the tests. |

**Review first tomorrow:** `docs/examples/taste-profiles/README.md`, then `docs/engine-stress-report.md`.

**Questions added in phase 2:**
8. **Wording of the draft interpretation** (`profile.narrative`). It opens "Clearly, …" or "Possibly, …", then gives counts and examples, and adds "That is a description of your judgments, not a gap to correct" after dislikes. Does it fit Pallas's voice?
9. **Contrast cut-points.** Medium contrast covers 66 of 89 stills. Should the measured cut-points change? That would change what the terms mean.
10. **Combinations are now conservative.** A real two-characteristic taste is reported less often (28% in one test) in exchange for almost no spurious ones. Keep this balance?
11. **Info-page notes for the 20 pending passages** (author, work, technique notes). Should Claude draft them from the research for your approval, or will you supply them?
12. **Permission to display the 20 new passages.** Work's report says reuse permission was not established for any of them, so a decision is needed before their text is entered.

## Interpretation work (2026-10-21, `feature/pallas-overnight`)

| Task | Status |
|---|---|
| Audit stills against images | Done. All 89 re-viewed (no further corrections beyond the first audit's 6). |
| Vocabulary richness | Version 3 adds light pattern, atmospherics, gaze, motion (observed), colour harmony and accent (measured), and groups for shaped light and veiled air. |
| Interpretation layer | Built, separate from the statistics, and replaceable under the same contract and checks. |
| Combinations explained | Themes and combination sections explain how techniques work together, with counter-examples that have one technique but not the other. |
| Grounding and uncertainty | Every claim cites liked and disliked works and carries a re-derivable check; an uncertainty section always closes. |
| 10+ simulated people | 14, including eclectic, two-strands, too-short and real-literature cases. |
| Tests | Supported, specific, different between people (average overlap below 25%), silent without evidence, no judging language: 74 tests pass. |

**Questions for review (interpretation):**
13. **Quality names and explanations** in `library/vocab/qualities.json` (chiaroscuro, closeness, scale and space, designed colour, and so on). Are these the words Pallas should use?
14. **Voice of the interpretation.** It is direct and specific: "The stills you liked consistently share … You can see it in … By contrast, you did not like …". Should it be warmer, more essayistic, or briefer?
15. **Later AI writer.** A reviewed model could rewrite the prose under the same contract and checks. Is that wanted, given it is a paid service?

## Mobile optimisation (2026-10-21, `feature/pallas-overnight`)

Desktop is unchanged: every new style is gated by a media or feature query a desktop browser with a mouse does not match (`tests/mobile-css.test.js`), and touch-specific behaviour depends on the pointer type.

- **Home:** the title scales with the width below 420 px (the same 112 px at 375 px), and short landscape screens size it by height so the film and literature links stay on screen.
- **Cinema:** the TV keeps its proportions at every width. Its cap buttons, 6 px tall on a phone, get invisible 44 px touch areas that extend over their own labels and never overlap. Double-tap zoom is off on controls. The counter moves above the bottom links on narrow screens, where they collided. Landscape gives the TV more height.
- **Literature:**
  - Touch-safe dog-ear and tear-out (above).
  - The book is placed without sliding on first load.
  - On the smallest phones the spread, including the torn stack, always fits the width.
  - Landscape uses the available height.
  - Larger touch areas for previous, next, tear out, dog-ear, close and the drawer tabs.
- **Drawer:** full-width on phones; the shelf scrolls by touch; the book's drawer shows pages at a readable size.
- **Viewport height:** `dvh` is used where supported, so mobile toolbars no longer push content below the fold.
- **Not tested:** Safari or WebKit. The environment has no Xcode or simulator, and every test ran in Chromium with phone emulation. Physical devices were not tested.

**Questions for review (mobile):**
16. ~~Reading on phones~~ approved 2026-10-21 (one page at a time; swipe and tap-on-edge) and built. On the passage page in this framing, tearing is now a downward pull, because sideways swipes move the view. Please confirm that gesture on a real phone.
17. **TV button labels.** "like" and "dislike" are printed on the photographed TV at about 4 px on a phone. They match the object but can't be read. Is that acceptable, given the "liked" or "disliked" message on the screen after each press, or should phones get a separate label?

## Handoff update 2 (2026-10-27, `feature/handoff-update-2`)

Built from `Claude Design Handoffs/design_handoff_pallas 2/UPDATE_2.md` and `prototype/Taste v2.dc.html` / `Taste Profile.dc.html`, in the handoff's order. Nothing is merged to `main`. Checks: `node tools/check-site.js --tests` (77 tests). Verified in the pane at 1280×800 and 375×812 (Chromium with phone emulation): the rail and tab, both fly-in paths, the drawer links, the profile with 40 seeded judgments (15 findings, bands re-sorting, examine), the sparse and empty states, the remote with tilt to vote, and on the phone book the swipe-left tear, scrub bar, swipe-right dog-ear, downward pull, edge tap and button slide. Not tested: real iOS Safari or Android Chrome, Safari or Firefox on desktop.

| Step | What changed |
|---|---|
| 1. Removals | `still 01 / 06` and `excerpt 01 / 05` counters, the torn-page stack, and the old `shelf — liked — disliked` corner links are gone. While the book is closed the page hit areas take no clicks, so the cover opens on a click anywhere. |
| 2. Home | `cultural capital` is a cobalt link to culturalcapital.world; the your-taste bar (`your taste` / `from N responses`) links to the profile of the medium with more responses; `taste` in the lead is a bold link; the TV and the paperback photographs sit above `film` and `literature`, side by side on desktop and stacked on phones. |
| 3. Shelf | `js/shelf.js`: the 208 px rail at 900 px and up (open on every entry, count, `all` / `liked` / `disliked` or `dog-eared` / `torn out` filters, rows of upright spines, `responses collect here`, `close shelf` and the vertical `shelf (N)` tab); the mini shelf below 900 px; the fly-in (slot opens 360 ms, copy arcs 820 ms, lands, real spine fades in 200 ms) after each screen's own sequence, skipped under reduced motion. A film with several stills is liked on the shelf if any still was liked. |
| 4. Film on phones | The remote under the set (buttons with enlarged tap areas, labels, `cultural capital`), tilt to vote (±13°, vote at ±9°, spring back 560 ms, the TV caps glow towards the tilt), and the one-time hint, remembered per user in the store's `prefs`. |
| 5. Literature on phones | Single-page view at `min(1.6, (vw−16)/330, (vh−230)/520)`, slides of 520 ms, the scrub bar, swipe-left tear and swipe-right dog-ear following the finger, `tear out` / `dog-ear` with `or swipe left` / `or swipe right`, `Previous` / `Next`, the one-time swipe hint. Kept by the owner's decision: the downward pull also tears, and a tap on the page's outer 24 book px moves to the other page. The phone breakpoint moved from 600 px portrait to 640 px. |
| 6. Taste Profile | `#taste?m=film|lit`: heading, basis line from `basedOn`, findings from `preferred` (drawn to) and `disliked` (away from) with the engine's strength labels and counts (findings the engine marks `explainedBy` another are left out), glossary terms from `terminology`, `shares … with ii.` from shared works, the works re-sorting into `supports` / `contradicts` / `not part of this finding`, the examine overlay with each finding's role, the mobile strips, and the empty state. Between one and seven responses the engine's own sentence stands where the findings would be. |

**Where the build departs from the handoff, and why:**
- The remote's top is `72 + tvH + 78`, as in the prototype source; `UPDATE_2.md` says 56. The source was followed.
- The edge tap has no visible strip in the update's framing (the page fills the width), so it is the outer 24 book px of the current page.
- The findings list is as long as the engine's output (15 with 40 judgments in the test); the prototype showed three. Combinations are not listed.
- The desktop table is fluid: bands wrap into rows and the page scrolls, instead of the fixed 1440×960 artboard.

**Assets that need licensing or replacement before launch** (flagged by the handoff): `assets/home-tv.png` (Toshiba logo), `assets/home-book.png` (Dell *Bonjour Tristesse* with Sagan's portrait), `assets/remote-body.png`, `remote-power.png`, `remote-green.png` (from a retailer photo of the Toshiba CT-90101; permission unconfirmed; see `docs/Remote photography brief.md` in the handoff).

**Questions for review (update 2):**
18. Do the swipe and tilt thresholds feel right on a real phone (tuned with a mouse in the prototype and tested only with Chromium emulation here)?
19. With many judgments the findings list runs long and the `shares … with` line grows with it. Cap the list, or group the findings?
20. The remote's position: the source's 78 px gap or the document's 56 px?

## Site structure: Pallas moves to `/works/pallas/` (2026-10-27, `main`)

The repository becomes the Cultural Capital site: `/` will be the About page (`index.html`), `/works/` the works index (`works/index.html`), and Pallas is now served at `culturalcapital.world/works/pallas/`. Both root pages are still to be built; the root `index.html` slot is left empty, so until they land `/` has no page.

- **Moved with `git mv`** (history kept): `index.html`, `styles.css`, `app.js`, `js/`, `ds/`, `library/`, `assets/` → `works/pallas/`. The app's HTML, CSS and JavaScript are unchanged: every runtime path is relative to the page, and hash routing never reads the path. `localStorage['pallas.v1']` is per origin, so saved responses survive.
- **Trailing slash:** `vercel.json` (`trailingSlash: true`) redirects `/works/pallas` to `/works/pallas/`; `.claude/serve.js` does the same locally (301) and gained `.svg`, `.ico`, `.woff2` and `.webmanifest` types.
- **Not deployed** (`.vercelignore`): `Claude Design Handoffs/`, `docs/`, `tests/`, `tools/`, `.claude/`, `works/pallas/library/originals/` (untouched downloads, 14 MB; nothing fetches them) and `works/pallas/library/import/`.
- **Tooling:** every tool and test reaches the app through a `works/pallas` constant. `tools/check-site.js` also scans the root `index.html` and `works/index.html` when they exist (root-absolute references against the root, relative ones against the page's folder, linked stylesheets followed), skips `Claude Design Handoffs*` in the script walk, and fails if a page references something `.vercelignore` excludes. `library/review.html` posts to `/works/pallas/library/remove|restore`.
- **Preview:** `PORT=8799 node .claude/serve.js`, then `http://127.0.0.1:8799/works/pallas/`.
- ~~**Open:** the home's `cultural capital` link still points to `https://culturalcapital.world`~~ resolved the same day: it now goes to `/` in the same tab (see below).
- **Superseded the same day** by the owner's routing: `/` is Home (not About), About is `/about/`, and there is no works index (`/works/` goes to `/#works`).

## Cultural Capital site (2026-10-27, `main`)

Built from the Claude Design export `Claude Design Handoffs/design_handoff_cultural_capital_about/` (`Cultural Capital Home.dc.html`, `Cultural Capital About.dc.html`) at each page's default props. Measured side by side with the design pages in the pane at 1024×768 and 375×812 (header, statement, sections, works, television, CTA, footer at the same scroll positions): every box and font size matches, apart from the added Contact link.

- **Routes (owner's decisions):** `/` Home with the works section (`#works`); `/about/` About; `/contact/` forwards to `https://culturalcapital.studio` (`vercel.json` 307 for `/contact` and `/contact/`; the page also has a meta refresh, `location.replace` and a visible link); `/works` and `/works/` → `/#works` (307; there is no works page); Pallas stays at `/works/pallas/`. Old root links `/#cinema`, `/#literature`, `/#taste…` are forwarded to `/works/pallas/` with their hash (on load and on `hashchange`); `#works` stays.
- **Navigation:** Works, About and the new Contact in the header (a second row centred under the wordmark below 720 px, as designed) and About and Contact in the footer, as the design system's TextLink; the current page's header link stays underlined. The Pallas title and "Enter Pallas" open `/works/pallas/` in a new tab.
- **Pallas:** its `cultural capital` link now goes to `/` in the same tab (owner's default); its stylesheet link is `/ds/styles.css`. Nothing else in the app changed.
- **Files:** `index.html`, `about/index.html`, `contact/index.html`, `site/` (`site.css`, `site.js`, `home.js`, `about.js`, `assets/pallas-tv.png`); `ds/` moved from `works/pallas/ds/` to the root (`git mv`, values unchanged). Claude Design's `support.js` and `_ds_bundle.js` (React, Babel, editor panels) are not shipped; TextLink and Label are CSS classes.
- **Choices beyond the design:** `#works` has a scroll margin (48 px, 80 px below 720 px) so a jump from another page does not hide the N 001 rule under the sticky header. With Contact added, the footer's `culturalcapital.world — © 2026` label wraps to its own line on phones. `.claude/serve.js` follows `vercel.json`'s exact-path redirects locally.
- **Tooling:** `tools/check-site.js` requires the root `index.html` and scans every `<folder>/index.html` one level down (`about/`, `contact/`).

**For the owner to look at:**
21. The site's design uses uppercase, widely tracked labels (`N 001`, `DIGITAL EXPERIENCE · TASTE · TECHNOLOGY`, the TextLinks), a full cobalt flood on About (the wordmarks turn white there so they stay visible), and a "we" voice. These differ from the Pallas-era interface rules in `CLAUDE.md` (lowercase UI text, colour only from works and objects) and the design system's readme (no "we"). Implemented as designed.
22. `site/assets/pallas-tv.png` (the television on Home) has no recorded source or rights in the handoff.
23. The About CTA points to culturalcapital.studio (which currently shows a "Coming Soon" page) while the footer reads `culturalcapital.world — © 2026`. Left as designed.
24. The `/works/` → `/#works` redirect relies on a fragment in a Vercel redirect destination; check it on the preview deployment.
25. The project's standing rule bans the degree sign everywhere; the Pallas docs still use it for the tilt angles (`CLAUDE.md` Mobile, this file's update 2 table).

## Thoughts: the essays section (2026-11-07, `feature/thoughts`)

Built from the owner's `thoughts-design` handoff (`home-page.html`, `thoughts-page.html`, `article-page.html`, `style-reference/`, the article as Markdown; kept in the owner's Downloads, not in the repository). Checked in the pane at 1280×900 and 375×812.

- **Pages:** `/thoughts/` (the wide "thoughts" heading, ESSAYS · RESEARCH, rows of date / cobalt title / grey description, the whole row a link) and `/thoughts/<slug>/` (All thoughts top and end, label, title, description, cobalt byline, 66ch body, 48 px dividers, cobalt pull quotes). Home gets one section per essay above Pallas (N 002, OCT 2026, cobalt title, label, description, Read essay / All thoughts).
- **One file per essay:** `thoughts/essays/<slug>.md` (a details block, then the text; `---` divider, `>` pull quote). `npm run thoughts` (`tools/build-thoughts.js`) writes `thoughts/index.html`, each article page and the home sections between the `<!-- thoughts:start -->` / `<!-- thoughts:end -->` markers; it removes article folders it wrote for an essay that no longer exists. The generated HTML is committed, so Vercel still serves static files with no build step. `/thoughts/essays/` is in `.vercelignore`.
- **Navigation:** Thoughts between Works and About in every header (wide and narrow) and in the footer (Thoughts · About · Contact).
- **Text:** used exactly as in the owner's file; `**` removed; the three pull quotes placed before "To this effect", "Consider the following" and "In a neighborhood where economic capital is scarce". `tests/thoughts.test.js` checks the page text against the essay file, the quote positions, the menus, and that the pages are up to date; `tools/check-site.js` also fails when they are not.
- **Owner's decisions (2026-11-07):** the title is "What the Bronx Can Teach Us About the Future of AI" (the handoff files said "What a Bronx Salon…"); Contact stays in the menu after About.
- **Choices beyond the design:** the article and Thoughts pages use the site's sticky shrinking header (the design's was static); below 560 px the "thoughts" heading is 18vw so it fits a phone (the design's 80 px floor overflowed); the Thoughts row drops to one column under 488 px; the byline has `·` separators as in the owner's brief. The read time is worked out at 238 words a minute unless the file gives `read:`.
- **Limitation:** essays always sit above the works on Home; a future work newer than an essay is placed by hand.

## Decisions pending

1. Designs for skip and undo, the returning-user prompt, and the all-evaluated state (Claude Design).
2. Vision-model provider and cost cap for metadata batch analysis.
3. ~~Touch and reduced-motion fallbacks~~ phones designed and built in update 2; reduced motion skips the fly-in and the hints. Real-device testing is still open.
4. Whether and when to add accounts.
5. Licensing or replacement of the homepage object photographs and the remote images (update 2).
6. ~~Where the home's `cultural capital` link should point~~ resolved 2026-10-27: `/`, the Cultural Capital Home, in the same tab.
