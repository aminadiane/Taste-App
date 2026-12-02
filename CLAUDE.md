# Pallas — instructions for Claude Code

Read this file and `ROADMAP.md` at the start of every session. Update `ROADMAP.md` when work is completed, started, or newly discovered.

## What Pallas is

Pallas is an interactive cultural experience presented by **Cultural Capital**, a multidisciplinary studio (handbags and leather goods first, plus digital experiences, websites and events). It was called *Taste* during development; the repository is still `Taste-App`.

Pallas helps people **discover, understand, articulate and develop their aesthetic taste** in film and literature. Users respond to film stills on a hyperrealistic silver CRT television and to literary passages in a hyperrealistic vintage paperback. Over time Pallas will analyse those responses and help users describe their own preferences in their own vocabulary.

## Product principles — never violate these

1. **Pallas never tries to convince anyone to like something.** No copy, ordering, scoring or nudging may imply that a user should change a judgment.
2. **A dislike is a valid, informative judgment.** It never signals a lack of sophistication or understanding, and Pallas never encourages users to reverse it.
3. **Techniques are explained neutrally.** Describe what a work does and how; do not rank approaches as better or worse.
4. **Popularity, obscurity and critical acclaim are not measures of good taste.** The IMDb Top 250 and the NYT list are sources of works, not standards of value.
5. **Evidence, not invention.** Taste findings come from the user's own responses, account for how often each characteristic was encountered, and separate tentative observations from well-supported ones. No personality types, no arbitrary scores, no population comparisons without real comparative data.
6. **Observation is kept separate from interpretation** in all content metadata.
7. **Exposure is the goal.** Introduce unfamiliar approaches; never gatekeep.
8. **Collect as little personal information as possible.** Users own their data and must be able to view, export, reset and delete it.

## Design philosophy (approved)

- Hyperrealistic vintage objects (the CRT television, the 1950s–60s paperback) in stark white, minimal environments. Contemporary environment, nostalgic objects, tactile interactions.
- The Cultural Capital design system: near-monochrome interface, colour only from the works and the objects, Archivo with its width axis (wdth 100 / 112 / 125), plus Ultra, Gloock and Newsreader for the book. Lowercase sentence-fragment UI text; no uppercase, widely letter-spaced, monospaced headings (except where the approved design already uses small caps, e.g. Previous / Next / Close).
- No generic dashboard layouts, cards, charts-as-decoration, badges or gamification.
- **Any major new visual interface (Taste Profile, Journal, onboarding, skip/undo controls) is designed in Claude Design and approved before it is implemented.** Do not invent UI in code.

### Approved and signed off — do not change without explicit approval

| Area | Status |
|---|---|
| Home (`pallas`, "develop your taste in film / literature") | Approved |
| Film screen: TV photograph with % / `cqw` overlay system, cap buttons, cobalt nameplate, green "liked" / red "disliked" OSD | Approved |
| Like = channel-change swipe with the black band | Approved (band kept by decision) |
| Dislike = static → bright line → dot → black → next still fades on (one 340 ms WAAPI collapse) | Approved 2026-10-20 |
| Quick-view drawer (not "on the TV"), shelf of responded items A–Z, liked/disliked tabs | Approved |
| Book cover (cv.a only), photographic book, page turns, dog-ear (like), tear-out (dislike) | Signed off 2026-10-20; the torn stack and both corner counters were removed by update 2 |
| Update 2 (2026-10-27): home with the `cultural capital` link, the your-taste bar and the TV and book object links; the shelf (desktop rail, mobile mini shelf, fly-in); film on phones with the remote and tilt to vote; literature on phones as a single-page view; the Taste Profile "sorting table" (1b) and its empty state | Approved 2026-10-27; built on `feature/handoff-update-2` |

Design source of truth: `Claude Design Handoffs/design_handoff_pallas 2/UPDATE_2.md` and its `prototype/` (`Taste v2.dc.html`, `Taste Profile.dc.html`, `BookPage.dc.html`); `UPDATE_2.md` supersedes the first handoff's `README.md` wherever they differ, and that README still covers everything it does not mention. Where a later approval supersedes a handoff (the dislike sequence; the mobile book gestures below), the approval wins and is recorded in `ROADMAP.md`. Owner's decisions of 2026-10-27: the your-taste bar shows from the first response (the handoff said five); on phones the sideways swipes vote, and the earlier approved downward pull and edge tap stay as second ways to tear and to move between pages.

## Architecture

### Site structure

The repository root is the Cultural Capital site (culturalcapital.world), deployed as static files:

| URL | File | What |
|---|---|---|
| `/` | `index.html` | Cultural Capital Home: the statement, then the works section (`#works`, "N 001 — Pallas") |
| `/about/` | `about/index.html` | Cultural Capital About |
| `/contact/` | `contact/index.html` | forwards to `https://culturalcapital.studio` (307 in `vercel.json`; the page itself has a meta refresh, `location.replace` and a visible link) |
| `/thoughts/` | `thoughts/index.html` | Thoughts: every essay, newest first (generated) |
| `/thoughts/<slug>/` | `thoughts/<slug>/index.html` | one essay (generated from `thoughts/essays/<slug>.md`) |
| `/works`, `/works/` | none | 307 to `/#works` in `vercel.json` (there is no works page) |
| `/works/pallas/` | `works/pallas/` | Pallas |
| `/works/karamo/` | `works/karamo/index.html` | Karamo Carryall Brief (N 003): the bag's page, self-contained (see ROADMAP 2026-12-01) |

Shared by the site pages and Pallas: `ds/` (the Cultural Capital design tokens, at the root since 2026-10-27; linked as `/ds/styles.css`; never edit values). Site code is in `site/`: `site.css` (header, footer, the design system's TextLink and Label as classes, Home and About styles), `site.js` (`window.CulturalCapital`: header shrink past 24 px, the typed-line helper, the 720 px breakpoint), `home.js` (the statement typed by scroll, the television screen), `about.js` (the 600vh scroll stage), `assets/pallas-tv.png`. The site pages are plain HTML at the root with root-absolute paths (`/site/…`, `/ds/…`).

Site design source of truth: `Claude Design Handoffs/design_handoff_cultural_capital_about/home-page-culturalcapital-world/project/` (`Cultural Capital Home.dc.html`, `Cultural Capital About.dc.html`, and its `CLAUDE.md` standing rules: never the degree sign or the ordinal indicators, write "N 001"; the Cultural Capital wordmark is cobalt). Built at each page's default props; the review variants (About type, emphasis, CTA and brand-outline options) are not built. `support.js` and `_ds_bundle.js` there are Claude Design editor tooling and are never shipped. The site pages deliberately use uppercase tracked labels, a cobalt flood on About and a "we" voice; those come from the approved design, not from the Pallas interface rules above.

Owner's decisions of 2026-10-27: `/` is Home (with the works section), not About; there is no works page (`/works/` goes to `/#works`); `/contact/` forwards to culturalcapital.studio; a Contact link joins Works and About in the header and footer; Pallas links open `/works/pallas/` in a new tab; old Pallas links on the root (`/#cinema`, `/#literature`, `/#taste…`) are forwarded to `/works/pallas/` with the same hash by an inline script at the top of `index.html` (`#works` is not); Pallas's `cultural capital` link now goes to `/` in the same tab.

Thoughts (2026-11-07): each essay is one file in `thoughts/essays/` (a details block, then the owner's text, used exactly as written). `npm run thoughts` (`tools/build-thoughts.js`) writes the Thoughts page, the article pages and the home page's essay sections between `<!-- thoughts:start -->` and `<!-- thoughts:end -->` above Pallas; never edit those generated parts by hand. The generated HTML is committed, so deployment stays static. Never name it `build` in `package.json`: Vercel runs a `build` script on every deployment, and `tools/` is not deployed, so the deployment fails (it did on 2026-11-07). Thoughts sits between Works and About in every header and footer.

Pallas moved into `works/pallas/` on 2026-10-27. Its runtime paths are all relative to its page (no `<base>`, no root-absolute paths except Vercel's `/_vercel/insights/script.js`), so it needs the trailing slash: `vercel.json` sets `trailingSlash: true`, and `.claude/serve.js` redirects the same way. `localStorage['pallas.v1']` is per origin, so saved responses survive the move. `.vercelignore` keeps development material out of the deployment (`Claude Design Handoffs/`, `docs/`, `tests/`, `tools/`, `.claude/`, `works/pallas/library/originals/`, `works/pallas/library/import/`); no page may reference those, and `tools/check-site.js` fails if one does.

### Pallas

App paths below (`index.html`, `styles.css`, `app.js`, `js/`, `library/`, `assets/`) are inside `works/pallas/`; `ds/` is at the root and linked as `/ds/styles.css`. `tests/`, `tools/`, `docs/` and `.claude/` stay at the repository root; the tools and tests reach the app through a `works/pallas` constant.

- **Static site, no build step, no framework, no package.json.** Plain HTML, CSS and JavaScript (IIFE modules on a `window.Pallas` namespace).
- `index.html` — four screens (`#home`, `#cinema`, `#literature`, `#taste`) plus the drawer and the shelf rail. Hash routing: `''` home, `#cinema` film, `#literature` literature, `#taste?m=film|lit` the Taste Profile. The visible label is "film" while the route stays `#cinema`.
- `styles.css` — all page styles. `/ds/` (at the repository root) — Cultural Capital design tokens (do not edit values).
- `app.js` — router, the Home screen's your-taste bar, and the Film screen (TV, like/dislike sequences, film quick view, the phone remote with tilt to vote).
- `js/book.js` — the Literature screen (660×520 book space, one scale transform, CSS 3D, WAAPI page turns, dog-ear, tear; the phone single-page view). `Pallas.book` exposes the entries and the flat page renderer to the profile screen.
- `js/shelf.js` — the shelf (`Pallas.shelf`): the desktop rail at 900 px and up with its closed tab, the mobile mini shelf below, and the fly-in after each response. Each screen registers a provider listing the works it has responses for; the rail's open state is memory only and re-opens on every entry to a screen.
- `js/taste-screen.js` — the Taste Profile screen (`#taste`), fed only by `Pallas.taste.profile()`: findings drawn to / away from with the engine's strength labels and counts, glossary terms, the works re-sorting into supports / contradicts bands, the examine overlay, the empty state. With responses but no finding yet it shows the engine's own summary sentence.
- `js/drawer.js` — the Drawer and shared shelf helpers. `js/store.js` — persistence (see below).
- `js/taste/` — the taste-analysis engine: `stats.js`, `features.js`, `analyse.js`, `profile.js`, and `index.js` (the browser facade, `Pallas.taste`). Pure and deterministic; see `docs/taste-engine.md`. No visible interface.
- `js/taste/interpret.js` — the interpretation layer: readable, grounded prose from findings, separate from the statistics, using craft knowledge in `library/vocab/qualities.json`. Every claim carries a check (`tests/fixtures/verify-interpretation.js`). See `docs/interpretation-layer.md`.
- `js/journal.js` — assembles Taste Journal data from the store (`Pallas.journal`). No visible interface. See `docs/journal-data.md`.
- Skip and undo handlers without controls: `Pallas.cinema` and `Pallas.literature` (`skip`, `undo`, `canUndo`, `busy`).
- `library/stills.json` — cinema library (films keyed by slug, one record per still). Display images in `library/stills/<slug>/NN.jpg`, untouched downloads in `library/originals/`.
- `docs/cinema-metadata-audit.md` — what the metadata audit found and corrected; retired terms are listed in the vocabulary's `retired` block.
- `library/cinema-metadata.json` — per-still metadata in three blocks: `measured` (from pixels, `node tools/measure-stills.js`), `observed` (from viewing, applied from `library/import/cinema-observed.txt` by `tools/apply-observations.js`) and `interpretation` (subjective). Validate with `node tools/validate-cinema.js`.
- `library/vocab/cinema.json`, `library/vocab/literature.json` — controlled vocabularies: every term, its definition, its basis (measured / observed / interpretation) and measurement thresholds. Never rename a published term.
- `library/literature.json` — books and passages, with sources, locators, notes, metadata, and vocabulary `features`. Validate with `node tools/validate-literature.js` (`--verbose` lists what each pending passage needs).
  - Research batches: `node tools/import-research.js <csv> [features.json]` adds pending records and never imports placeholders. Batches are kept in `library/import/research/`.
  - Passage text: `node tools/make-import-template.js`, paste, then `node tools/import-passages.js`. A passage goes live only when its info page is complete.
- `library/excerpts.json` — the handoff stand-ins, used only if no passage is ready, plus the paperback spine presets.
- `library/PROPOSAL.md` — research and sourcing notes for the cinema library. `library/review.html` — internal review tool.
- `assets/` — production photographs, textures and masks from the handoff.
- **Hosting:** GitHub `aminadiane/Taste-App`, deployed by Vercel from the repository root as static files. `main` is live. The root is the Cultural Capital site (Home, About, Contact; see Site structure); Pallas lives in `works/pallas/` and is served at `culturalcapital.world/works/pallas/`.

### Persistence

`js/store.js` (`Pallas.store`) keeps an append-only event log in `localStorage['pallas.v1']`: likes, dislikes, skips and undo as events with timestamps and session ids, each area's cursor and last activity, plus reserved slots for profiles, encountered techniques and reflections, and a small `prefs` slot for interface preferences (which one-time hints have been seen). An item's judgment is its latest event that has not been undone. `Pallas.votes` is the read/write view the screens and drawer use. Never delete or rewrite events except through the explicit reset / delete functions. Browser storage does not sync between devices and is lost if site data is cleared; `owner.accountId` is reserved for future accounts. Profiles (snapshots, never overwritten) and reflections live in the same document.

### Checks

- `node --test tests/*.test.js`: the store, cinema metadata, the taste engine with simulated users, the journal, the interpretation layer, and the guard that mobile CSS never reaches desktop.
- `node tools/check-site.js --tests`: the pre-deploy check (there is no build step). It confirms every referenced file exists, every script parses, the data parses, the validators pass, and the tests pass. It scans `works/pallas/index.html`, the root `index.html` (required), every `<folder>/index.html` one level down (`about/`, `contact/`; `works/` only through `works/pallas/`, plus `works/index.html` if one is ever added), with their linked stylesheets; root-absolute references (`/x`) resolve against the repository root, relative ones against the page's folder, and a folder reference (`/works/pallas/`) needs that folder's `index.html`.
- `node tools/build-thoughts.js --check`: the Thoughts pages match the essay files (also run by `check-site.js`, which scans the article pages too); `tests/thoughts.test.js` checks the article text word for word.
- `node tools/stress-engine.js --seeds 100`: the engine stress test (`docs/engine-stress-report.md`). Re-run it after any change to `js/taste/analyse.js`, and change thresholds only when its results support it.
- `node tools/example-profiles.js` and `node tools/example-interpretations.js`: regenerate the examples in `docs/examples/`. The simulated people are in `tests/fixtures/personas.js`.

### Local preview

The app's preview runner cannot bind a port in this folder. Run from Bash:

```bash
PORT=8799 node .claude/serve.js
```

then open `http://127.0.0.1:8799/` for the Cultural Capital site and `http://127.0.0.1:8799/works/pallas/` for Pallas (`/works/pallas` without the slash redirects; the server also follows `vercel.json`'s exact-path redirects, so `/contact/` goes to culturalcapital.studio and `/works/` to `/#works`; open `/contact/index.html` to see the forwarding page itself) (the built-in browser pane works). If that port is already held by a stale server from another folder (it answers "not found"), use another port. The pane throttles `requestAnimationFrame` and can freeze the document timeline, so verify animations with `document.getAnimations()` and paused `currentTime`, not with stopwatch screenshots.

### Mobile

Mobile styles live at the end of `styles.css`, each inside an `@media` or `@supports` block that desktop does not match. Breakpoints (update 2): `phone` is a viewport narrower than 640 px; the desktop shelf rail needs 900 px or more, and between the two the mini shelf is used with the desktop TV and book. Touch behaviour in `js/book.js` depends on the pointer type on tablets and desktops: a mouse click on a page dog-ears or tears it, as approved, while a finger needs a second tap (dog-ear) or a deliberate drag (tear). Keep both rules when changing either screen. On phones (`phone()` in `js/book.js`) the open book shows one page at a time, clipped and slid by a camera transform on the stage. Swiping left tears the passage out and swiping right dog-ears the notes page; the downward pull on the passage page also tears it; the scrub bar under the book, a tap on the page's outer edge, and the buttons move between pages; taps on the pages never vote. On phones the film screen shows the remote under the set: its buttons vote, and dragging it sideways past ±9° votes. Both one-time hints are remembered in the store's `prefs`. The earlier proposal is in `docs/proposals/mobile-book.md`; update 2 supersedes its framing.

## Fixed technical rules

- Keep the TV as a percentage / `cqw` overlay on its photograph and the book as one 660×520 space scaled by a single transform. Never re-derive positions.
- Ancestors of 3D layers must not get `overflow:hidden`, `filter` or `opacity < 1`.
- Use `-webkit-mask-*` and `-webkit-mask-composite: source-in` alongside standard masks.
- Lock TV and book input while a sequence runs; clean up timers, animations and noise when leaving a screen.
- Votes and all saved data are keyed by **stable** still, film and passage ids. Never key by array index. Never rename an id once published.

## Content rules

- Cinema: IMDb Top 250 titles only (check the live chart). Every still record carries `source.url`, `rights.status` and attribution, as the existing records do.
- **FilmGrab is reference only. Never download from it.** No TMDB content in the AI features without authorisation.
- Literature: target is the NYT 100 Best Books of the 21st Century; each passage records its source URL and attribution. Prefer official publisher or authorised excerpts.
- Each still and passage is analysed individually; never copy a general description of the film or book.
- No paid API usage (vision models, LLMs) without the owner's approval.
- Taste findings come only from the engine's statistics. Any later AI-written interpretation goes in a profile's `interpretations` slot, cites the findings, and never replaces them.

## Working rules

- **Do not redesign.** Preserve the Cultural Capital branding, typography, the television, the paperback, approved interactions and animations, film assets and metadata, and the GitHub/Vercel setup.
- **The site is live from `main`.** Do significant work on a branch (Vercel builds preview deployments for branches). Do not push unfinished work to `main`, and do not redeploy or reconfigure Vercel unless asked.
- Commit the working version before substantial changes. End commit messages with the attribution line requested in the session.
- Inspect before assuming something is missing; do not rebuild working functionality.
- When a decision belongs to the owner (design, paid services), ask; record the outcome in `ROADMAP.md` or `README.md`.

## Handoff (2026-10-30, account migration)

Written for a fresh Claude Code session with no memory of earlier work. Everything above is still the rulebook; this section is the "where things stand".

**What this is:** the Cultural Capital site (culturalcapital.world, deployed on Vercel from `main` of github.com/aminadiane/Taste-App), with Pallas, the film and literature taste experience, at `/works/pallas/`.

**State on 2026-10-30**
- `main` is at `502c349 Review fixes: Cultural Capital site`, with a clean working tree. Every feature branch (`feature/persistence`, `feature/literature`, `feature/pallas-overnight`, `feature/handoff-update-2`, `docs/claude-md-roadmap`) is already merged into `main`. ROADMAP's "In progress: persistence awaiting merge" heading is stale, so update it when you next touch ROADMAP.
- Built: Home, About and Contact at the root; Pallas with the TV film screen (89 stills, metadata, lazy loading), the paperback literature screen (5 live NYT passages, 20 pending), the shelf and drawer, phone layouts (remote, tilt, single-page book), the persistent store (`localStorage['pallas.v1']`), the taste engine 1.1.0, the interpretation layer, the Journal data and the Taste Profile sorting table (update 2).
- Tests: all 77 pass, run per file with `for f in tests/*.test.js; do node --test "$f"; done` (`node --test tests/` alone errors on the fixtures folder). `node tools/check-site.js` passes.

**How to run it:** `npm run serve` (or `node .claude/serve.js 8765`), then open http://127.0.0.1:8765/ for the site and http://127.0.0.1:8765/works/pallas/ for Pallas. There's no build step, and it deploys as static files.

**Where to look first:** `ROADMAP.md` (status, owner decisions, pending decisions), `README.md`, `Claude Design Handoffs/design_handoff_pallas 2/UPDATE_2.md` (Pallas design source of truth), and `Claude Design Handoffs/design_handoff_cultural_capital_about/…/project/` (site design source of truth).

**What's left (from ROADMAP "Decisions pending" and "Known bugs")**
1. Designs, from Claude Design and approved before building: skip and undo controls, the returning-user prompt (continue / new session), and the all-evaluated state. The store APIs already exist.
2. The 20 pending literature passages need real text plus info-page notes. Ask the owner whether Claude drafts the notes or she supplies them.
3. Choose a vision-model provider and cost cap for metadata analysis (owner decision; no paid APIs without approval).
4. Accounts: whether and when.
5. Licensing or replacement of the homepage object photographs and the remote images.
6. Real-device mobile testing; only Chromium has been tested.

**Migration note:** the owner moved to a new Claude account on 2026-10-30. The design system now lives on the new account as the "Cultural Capital" Design System artifact. Exports of all the Claude Design projects (including DESIGN - Taste / Pallas and Home Page - CulturalCapital.World) are in `~/Desktop/Claude Migration/Design System/`. The old Claude Design will be retired on 2026-12-14.
