# AGENTS.md — Rainier Spark Dashboard

Instructions for any AI coding agent working in this repo (OpenAI Codex, Gemini CLI,
Jules, Claude Code, Cursor, etc.). Read this before your first edit.

---

## What this is

A public innovation dashboard for the **62d Airlift Wing "Rainier Spark" Innovation
Cell**, McChord AFB (JBLM, WA).

- **Repo:** `audaddy/rainier-spark-dashboard` — public
- **Live site:** <https://audaddy.github.io/rainier-spark-dashboard/> — public
- **Stack:** one static HTML file + Alpine.js + precompiled Tailwind. No framework,
  no bundler, no server.

It is read by wing leadership and by the public. Accuracy is the top priority, above
anything aesthetic. See **Content rules** below — that section is the important one.

---

## Architecture in one minute

Almost everything is in **`index.html`** (~4,300 lines):

| Lines (approx) | What |
|---|---|
| 1–40 | `<head>`, meta, Alpine.js CDN tag |
| 41–292 | Inline `<style>` — hand-written CSS, animations, focus rings |
| 297 | `<link>` to the **compiled** Tailwind CSS |
| 307–2280 | Markup — all of it, driven by Alpine directives |
| 2282+ | `function dashboard()` — the single Alpine data object |
| 2420+ | `projects: [...]` — the LOE cards |

Supporting files:

```
css/tailwind.css      compiled output — DO NOT hand-edit, it is generated
src/tailwind.css      the three @tailwind directives (the build input)
tailwind.config.js    design tokens: colors, fonts. Single source of truth.
img/                  photos and icons, referenced by path
sw.js                 service worker (offline cache)
admin.html            private analytics view — plain CSS, no Tailwind
badge.html            embeddable badge widget — plain CSS, no Tailwind
worker/               Cloudflare Worker backend (leaderboards). Separate deploy.
```

---

## Build and deploy

**Deploy = push to `main`.** GitHub Pages serves the repo root. Live in roughly
40–60 seconds. There is no staging environment, so what you push is what the wing sees.

```bash
npm install          # once
npm run build:css    # after adding/removing any Tailwind utility class
npm run watch:css    # or leave this running while you work
```

To preview locally, serve the folder — do not just double-click the file, because the
service worker and some paths need a real origin:

```bash
python3 -m http.server 8800
```

Then open <http://localhost:8800/index.html>.

**You usually do not have to run the build.** `.github/workflows/build-css.yml`
rebuilds `css/tailwind.css` on every push that touches `index.html` or a build input,
and commits it back if it changed. If you push a new utility class without building,
CI fixes it within a minute. If you push *and* build, CI sees nothing to do. Both are
fine. Just don't hand-edit the compiled file.

> After CI pushes a rebuild, your local branch is behind. `git pull --rebase origin main`
> before your next push or it will be rejected.

---

## Hard rules — these break things silently

1. **Never add the Tailwind Play CDN script.** Tailwind is precompiled here. The CDN
   would work locally and then fight the compiled stylesheet in production.

2. **The `<link>` to `css/tailwind.css` must stay *after* the inline `</style>`.**
   The Play CDN used to inject at the end of `<head>`, so utilities win ties at equal
   specificity. Moving the link earlier silently flips dozens of style decisions with
   no error.

3. **`css/tailwind.css` is generated.** Edit `tailwind.config.js` (tokens) or
   `src/tailwind.css` (directives) instead, then rebuild.

4. **Escape `&` in the two fields that render through `x-html`.** Exactly two render as
   HTML — **`bullets`** and **`detail.impact`**. In those, `<b>` works and a bare `&`
   must be written `&amp;`.
   Everything else — `title`, `sub`, `eyebrow`, `metrics`, `detail.problem`,
   `detail.solution`, `milestones[].e`, `sif.what`, bios — renders through `x-text` and
   escapes itself, so write a **plain `&`**; an `&amp;` there shows on the page as the
   literal five characters. **`timeline` events** go through `fmtEvent()`, which also
   escapes, so they take a plain `&` too. Getting this backwards is the most common
   visible bug in this repo.

5. **`x-for` keys must be unique.** `:key` on a duplicated value throws an uncaught
   TypeError and silently drops rows. Milestone lists repeat dates ("MAY 2026" twice),
   so milestones are keyed on **index**, not on the date. Keep it that way.

6. **Guard optional fields before you dereference them.** Modal content evaluates
   during teardown, when `open` is briefly null. Use `x-show="open && open.crew && …"`,
   not `x-show="open.crew.length"`.

7. **Alpine auto-runs a store's `init()`** when the store is registered. Never call
   `Alpine.store('x').init()` yourself — it runs everything twice.

8. **Accessibility is a floor, not a goal.** This is a public-sector site held to
   **WCAG 2.2 AA**. It currently passes with zero violations and no text below a
   4.5:1 contrast ratio. Do not introduce a nested interactive element inside a card
   (the cards use a stretched-link `::after` pattern precisely to avoid that), do not
   remove a focus ring, and do not drop below AA contrast.

9. **Never commit secrets.** The Cloudflare Worker's `ADMIN_KEY` and VAPID keys are
   Worker secrets and must never appear in this repo. `worker/` deploys separately
   via `wrangler deploy` — a push to `main` does *not* deploy it.

---

## Where to edit what

All of these are arrays inside `function dashboard()`:

| Want to change | Edit |
|---|---|
| An LOE card | `projects: [...]` (~line 2420) |
| A completed win | `successStories: [...]` |
| A funding-request tile | `vision: [...]` |
| The calendar / month strip | `timeline: [...]` |
| The four header stats | `topStats: [...]` |
| People and bios | `team: [...]` |
| Colors, fonts | `tailwind.config.js` — not inline hex |

LOE filter keys: `suas`, `hpt`, `infra`, `am`, plus the pseudo-filters `all`,
`priority`, `vision`.

A project card's shape:

```js
{
  sif: { amt:'$11.7K', what:'what the money bought' },  // optional — adds a gold chip
  id: 'unique-slug', kind: 'project', stage: 'concept|pilot|fielded',
  title: '…', eyebrow: '…', sub: '…',
  icon: 'drone|watch|lab|…', priority: true,
  img: 'img/photo.jpg', imgFit: 'cover|contain', imgPos: '50% 33%',
  status: 'IN PROCESS', statusColor: 'amber|blue|green', progress: 55,
  loe: 'suas',
  metrics: [ { k:'Label', v:'Value', big:true } ],   // big | lg | plain; 3–5 of them
  bullets: [ '<b>Bold lead-in</b> then the detail.' ],  // x-html — escape &
  lead: 'TSgt Name', crew: ['…'], tag: 'STATUS TAG',
  detail: {
    problem: '…', solution: '…',
    impact: ['…'],                                   // x-html — escape &
    milestones: [ { d:'SEP 2026', e:'what happened' } ],
  },
}
```

---

## Content rules — read this one twice

**Everything here is published to a public website.**

- **No CUI, no FOUO, no vendor-proprietary data.** Source decks for this project carry
  CUI and Data Rights markings on specific pages. Material from a marked page does not
  go on the dashboard. If you are unsure whether something is releasable, leave it out
  and ask — do not publish and apologize later.
- **No personal information** beyond name, rank, duty role and an official bio.
- **Never state an accomplishment that has not happened.** This has already gone wrong
  once: a card claimed "14 trained pilots" for a program whose training had not begun,
  and those 14 were students from a *different* course who were already counted
  elsewhere — so the dashboard both invented an achievement and double-counted people.
  Forecasts belong under `next`, `goal`, or a milestone dated in the future.
- **Don't let a stale number sit next to a fresh one.** If you update a headcount and
  the related figure beside it (tours run, classes held) wasn't updated too, remove it
  or ask. Two numbers that no longer agree are worse than one number.
- **Spell out non-obvious acronyms on first use** — `METL (Mission Essential Task List)`.
  Common ones (AFB, USAF, sUAS) can stand alone.
- **When a number changes, grep for every place it appears.** Totals are duplicated
  across cards, success stories, the header stats and the vision tiles on purpose.
  Changing one and missing the others is the most common mistake in this repo.

---

## Before you push

1. Serve it locally and **actually load the page.**
2. Open the browser console. **Zero errors.** An Alpine error usually shows up as a
   whole missing section rather than a visible crash, so the console is the only
   reliable signal.
3. Click into whatever you changed — open the card, open the modal, open the calendar.
4. Check it at 375px wide as well as desktop. Most readers are on a phone.
5. Write a commit message that says *why*, not just what.

If something looks wrong and you can't see why, `git diff` is your friend — and
`git revert` is always acceptable. Nothing here is precious.
