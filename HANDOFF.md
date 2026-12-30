# Getting started — Rainier Spark Dashboard

Welcome. This is the public innovation dashboard for the 62d Airlift Wing "Rainier
Spark" Innovation Cell.

- **Live site:** <https://audaddy.github.io/rainier-spark-dashboard/>
- **Repo:** <https://github.com/audaddy/rainier-spark-dashboard>

You have **write access**. Anything you push to `main` is live on the public site in
under a minute. There is no staging environment and no review gate, so the short
version of everything below is: **load the page before you push.**

---

## 1. Accept the invite and clone

Check <https://github.com/audaddy/rainier-spark-dashboard/invitations> (or your
GitHub notifications) and accept. Then:

```bash
git clone https://github.com/audaddy/rainier-spark-dashboard.git
cd rainier-spark-dashboard
npm install
```

---

## 2. How the site is built

One file does almost all of it: **`index.html`**, about 4,300 lines. The markup is
plain HTML with [Alpine.js](https://alpinejs.dev) sprinkled on it, and all the
*content* — every card, number, date and bio — lives in one big JavaScript object
starting around line 2282 (`function dashboard()`).

So "update the dashboard" almost always means "edit a JavaScript array in index.html."
You do not need to understand the whole file to change a number.

Styling is [Tailwind](https://tailwindcss.com), **precompiled** into `css/tailwind.css`.
You don't normally have to think about it — a GitHub Action rebuilds that file
automatically whenever you push. Just never hand-edit `css/tailwind.css` itself, and
never add the Tailwind CDN `<script>` tag.

**Full technical rules are in [`AGENTS.md`](AGENTS.md).** It's written for AI agents,
but it's the best summary of the traps in this codebase, so read it yourself too.

---

## 3. Preview locally

```bash
python3 -m http.server 8800
```

Open <http://localhost:8800/index.html>. Don't just double-click the HTML file —
some paths need a real web origin to work.

Leave this running in a second terminal while you work:

```bash
npm run watch:css
```

---

## 4. Ship it

```bash
git pull --rebase origin main    # always start here
# ...make your change, reload the page, check the console...
git add -A
git commit -m "Say what changed and why"
git push origin main
```

Wait about a minute, then hard-refresh the live site to confirm.

> **If your push is rejected** as "non-fast-forward": the CSS bot committed a rebuild
> after your last push. `git pull --rebase origin main` and push again. This is normal
> and happens often.

---

## 5. Using ChatGPT or Gemini on this

### If you're using an agent that can see the repo

OpenAI **Codex**, **Gemini CLI**, **Jules**, Cursor — these read the repo directly and
will automatically pick up `AGENTS.md` (Gemini CLI reads `GEMINI.md`, which points at
the same file). Point them at the repo and they'll have the house rules. You can just
say what you want:

> "In index.html, update the FTEC outreach success story: the total briefed is now 412.
> Grep for every other place that number appears and update those too."

### If you're using ChatGPT or Gemini in a browser

The web chat apps can't see your files, so you have to paste. Two things make this
work much better:

**(a) Paste only the slice you need.** Never try to paste the whole 4,300-line file —
it'll get truncated and the model will hallucinate the rest. Find the one array or one
card you're changing and paste just that.

**(b) Prime it first.** Paste this at the top of a new conversation before you paste
any code:

```
You're helping me edit a public US Air Force innovation dashboard. Constraints:

- It's ONE static HTML file. Alpine.js for interactivity, precompiled Tailwind for
  styles. No React, no build step, no frameworks. Don't suggest adding any.
- Tailwind is PRECOMPILED. Never suggest the Tailwind CDN script tag.
- All content lives in a JS object called dashboard(). I'll paste the relevant array.
- Some fields render as raw HTML (bullets, impact). In those, "&" must be written
  "&amp;" and <b> tags are allowed. Calendar/timeline events are the opposite — they
  get escaped automatically, so write a plain "&" there.
- Lists are rendered with Alpine x-for. Keys must be unique or rows silently vanish.
- It's a PUBLIC government site held to WCAG 2.2 AA. Don't reduce color contrast,
  don't remove focus outlines, don't nest a button inside a clickable card.
- Accuracy matters more than polish. Never write a completed-achievement claim unless
  I've told you it actually happened. Forecasts go in a "next" or "goal" field.

Give me back the edited snippet only, in the same style and formatting as what I pasted.
Don't reformat or "clean up" surrounding code.
```

Then paste your snippet and say what you want changed.

**(c) Check what comes back.** Both models will occasionally reformat things you didn't
ask about, convert quote styles, or helpfully "modernize" code. Diff it against what
you pasted before you commit. `git diff` before pushing catches this instantly.

---

## 6. The things that will actually bite you

In rough order of how often they go wrong:

1. **A number appears in more than one place.** Totals are duplicated across cards,
   success stories, the header stats and the vision tiles. Change one, grep for the
   rest. This is the #1 source of bugs here.
2. **Nothing renders and there's no error on screen.** Open the browser console —
   an Alpine failure drops an entire section silently. The console will show it.
3. **A visible `&amp;` on the page.** You escaped an ampersand in a field that didn't
   need it. See rule 4 in `AGENTS.md`.
4. **Push rejected.** The CSS bot got there first. Pull with `--rebase`.

---

## 7. What not to put on it

This is a public website. Don't publish:

- Anything from a document marked **CUI**, FOUO, or carrying a **Data Rights** legend
- Vendor-proprietary material
- Personal information beyond name, rank, duty role and an official bio
- Any accomplishment that hasn't actually happened yet

If you're not sure whether something is releasable — ask first. It's a lot easier than
taking it down after.

---

Questions, or anything that looks wrong: ask Ryan.
