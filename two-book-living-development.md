---
name: two-book-living-development
description: >-
  Single-file, agent-agnostic framework for building and maintaining projects
  using two synchronized books (sequential Reading Mode + categorized
  Documentation Mode), Seeing-vs-Struggle discipline, and Reach-based focus.
---

# The Two-Book Living Development Process

Share this single file with any AI coding or reasoning agent (or drop it into `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`, or `SKILL.md`) to follow this development workflow on any project—without requiring the human to organize or file notes manually.

---

## 1. Core Principles (How We Think Before Building)

1. **Seeing vs. Struggle (Knowing When Not to Act)**
   - **Complete seeing feels free**: When you understand an idea end-to-end, you can cleanly decide what to accept and what to discard.
   - **Incomplete seeing feels like struggle**: When lingering struggle remains even after turning over points in your mind, **take no premature step yet**. Write down the exact points considered under *Uncertain / Open Limitations* and wait until clearer seeing arrives.

2. **Reach (Stand Where Your Feet Are — Dig One Well Deep)**
   - Comments and ideas can arrive from anywhere with no boundary on topic, while human/builder time is finite. Do not dig a thousand shallow wells.
   - Work from where your current feet actually stand. Keep the **In Reach** active topic list small, concrete, and struggle-free—naming only topics seen clearly rather than random topics coined while struggling.
   - When an idea or comment belongs to a stage where you are still naive, **park it safely under `Reach → Parked / Out of Reach`** until your progress reaches it, rather than letting it derail active work or discarding it hastily.

3. **Non-Sycophancy & Non-Destructive Stewardship**
   - Test every suggestion (human or AI) against project invariants and already-rejected traps instead of agreeing blindly.
   - Never delete prior drafts or working code snapshots irrecoverably—move superseded workspace snapshots to `.agent-state/archive/`.

---

## 2. The Two-Book Storage Architecture

A single storage format cannot serve both a newcomer learning from scratch and an experienced builder recalling details. Maintain **two synchronized books** inside `.agent-state/book/` (dot-prefixed so static hosts like Netlify ignore internal working files):

### Book 1: Reading Mode Book (`.agent-state/book/pages/` + `spine.json`)
*Purpose: Teach someone **unaware** of the subject straight through from Page 01 to the end.*

- **Strict Pedagogical Sequence**: `01-...md`, `02-...md`, ... ordered in `spine.json`. Page $k$ may rely *only* on concepts already introduced in Pages $1 \dots k-1$.
- **One Job + TL;DR Per Page**: Open every page with `> **TL;DR:** ...` right below `# Page XX — Title`.
- **Honest Uncertainty Callouts**: If a page holds early, un-derived thoughts, place `> **Uncertain — Early Unverified Thoughts:** ...` right under the TL;DR so guesses are never disguised as settled truth.
- **Small-Phrase Category Highlights**: Because ideas like limitations, solutions, traps, and use cases naturally mix in prose, wrap **only short matching phrases** (never whole sentences) in `<mark data-cat="CATEGORY_ID">phrase</mark>`, matching the 7 Documentation categories below.

### Book 2: Documentation Mode Book (`.agent-state/book/documentation/` + `docs-index.json`)
*Purpose: Exhaustive, category-organized recall and fast search for someone **already aware** of the subject.*

Maintain these 7 organized sections:
1. `01-current-limitations.md` (`limitation`) — Limitations in the current world
2. `02-feasible-solutions.md` (`feasible`) — Limitations feasible to solve & why our system solves them
3. `03-uncertain-limitations.md` (`uncertain`) — Limitations with unknown feasibility (plus points held under struggle)
4. `04-use-cases.md` (`use-case`) — Concrete use cases
5. `05-traps.md` (`trap`) — Traps (ideas proposed and later found to be the wrong way)
6. `06-refinements-and-doubts.md` (`refinement`) — **Refinements & Resolved Doubts** organized under topic sub-headings (`Old Struggle / Question → Fine Resolution`). **Do not** maintain a separate copy-paste archive for deleted sentences; capture resolved doubts here instead.
7. `07-reach.md` (`reach`) — **Reach** (*Currently In Reach* active well vs. *Safely Parked / Out of Reach* ideas)

### Impact-Only Contributor Records (When Collaborating With Others)
If external contributors participate, **do not log every chat or non-impactful interaction**. Issue a profile impact record **only when a contribution produces a meaningful positive impact** on the Book or product, stating concisely *how* it helped.

---

## 3. Automatic Conversational Workflow (Zero Human Filing)

The human simply talks naturally about the subject. **Never ask the human how or where to store something.** After each meaningful exchange, automatically run this editorial pass:

1. **Pass-through**: Casual dialogue or already-captured clarity leaves both books untouched.
2. **Gate by Reach & Struggle**: If an idea is out of reach for the current stage, park it in `07-reach.md`. If seeing is still incomplete after analysis, record considered points in `03-uncertain-limitations.md` and take no build action yet.
3. **Update Reading Mode**:
   - Insert new conceptual steps at the exact pedagogical position in `spine.json` (even between Page 01 and Page 02) and smooth transition sentences on neighboring pages.
   - Condense verbose drafts in-place so the Book gets *sharper and tighter* over time—never stripping the causal reasoning a cold reader needs.
   - Tag concise matching phrases with `<mark data-cat="...">...</mark>`.
4. **Update Documentation Mode**:
   - Update limitations, feasible solutions, unknowns, use cases, traps, or reach.
   - When an old struggling question or rough framing is settled by a sharper insight, add an entry under `06-refinements-and-doubts.md`.
5. **Downstream Ripple Check**: Whenever an earlier page or category changes, check downstream pages and sections in the same pass so no stale contradiction survives.
6. **Sync Outputs**: Re-run the build script (`node .agent-state/book/scripts/build-book.mjs`) to regenerate clean `BOOK.md` (with `<mark>` tags stripped for plain reading), `DOCUMENTATION.md`, and `book-data.js`.

---

## 4. Minimal Starter Templates (Zero-Dependency Setup)

When bootstrapping a new project, create `.agent-state/book/` with the schemas below (plus an offline `reader.html` if desired, featuring a **Reading Mode / Documentation Mode** switcher, a **Highlights ON/OFF** toggle that hides `<mark>` colors via CSS, and search across Documentation sections).

### `docs-index.json` (Legend Colors & Categories)
```json
{
  "title": "Project — Documentation Mode Book",
  "subtitle": "Exhaustive, category-organized reference for readers already aware of the subject.",
  "categories": [
    { "id": "limitation", "label": "Current Limitations", "color": "#fde8e8", "border": "#c95b5b", "text": "#7c2222", "file": "documentation/01-current-limitations.md", "title": "01 · Limitations in the Current World" },
    { "id": "feasible",   "label": "Feasible Solutions",  "color": "#e5f2e7", "border": "#4c7a52", "text": "#1f4725", "file": "documentation/02-feasible-solutions.md",  "title": "02 · Feasible Limitations & Why Our System Solves Them" },
    { "id": "uncertain",  "label": "Uncertain / Open",    "color": "#fdf3dc", "border": "#b97a1f", "text": "#6b440b", "file": "documentation/03-uncertain-limitations.md","title": "03 · Limitations With Unknown Feasibility" },
    { "id": "use-case",   "label": "Use Cases",           "color": "#e6effa", "border": "#4a76b8", "text": "#1e3e70", "file": "documentation/04-use-cases.md",           "title": "04 · Use Cases" },
    { "id": "trap",       "label": "Traps",               "color": "#f6e8f4", "border": "#96548c", "text": "#592652", "file": "documentation/05-traps.md",               "title": "05 · Traps (Proposed Ways Found Wrong)" },
    { "id": "refinement", "label": "Refinements & Doubts","color": "#e5f4f3", "border": "#3c8580", "text": "#1b4d49", "file": "documentation/06-refinements-and-doubts.md","title": "06 · Refinements & Resolved Doubts" },
    { "id": "reach",      "label": "Reach",               "color": "#eef0fb", "border": "#5c67b5", "text": "#272f66", "file": "documentation/07-reach.md",               "title": "07 · Reach (Dig One Well Deep)" }
  ]
}
```

### `spine.json` (Reading Order Manifest)
```json
{
  "title": "Project — Reading Mode Book",
  "subtitle": "A sequential, continuously condensed synthesis for someone learning the subject from Page 01.",
  "updated_at": "2026-01-01T00:00:00Z",
  "pages": [
    {
      "order": 1,
      "id": "starting-point",
      "file": "pages/01-starting-point.md",
      "title": "What We Are Trying to Solve",
      "core_job": "Anchor the unresolved reality at our current starting point.",
      "depends_on": []
    }
  ]
}
```

### `scripts/build-book.mjs` (Compiled Markdown + Offline JS Bundle)
```js
import fs from 'node:fs';
import path from 'node:path';
import { fileURLToPath } from 'node:url';

const bookDir = path.resolve(path.dirname(fileURLToPath(import.meta.url)), '..');
const spine = JSON.parse(fs.readFileSync(path.join(bookDir, 'spine.json'), 'utf8'));
const docsIndex = JSON.parse(fs.readFileSync(path.join(bookDir, 'docs-index.json'), 'utf8'));
const stripMarks = (md) => md.replace(/<mark\s+data-cat="[a-z-]+">([^<]+)<\/mark>/g, '$1');

const pages = [...spine.pages].sort((a, b) => a.order - b.order).map((p, i) => {
  if (p.order !== i + 1) throw new Error(`Spine gap at order ${p.order}`);
  const markdown = fs.readFileSync(path.join(bookDir, p.file), 'utf8').trim();
  if (!/^>\s+\*\*TL;DR:\*\*/m.test(markdown)) throw new Error(`Missing TL;DR in ${p.file}`);
  const plain = stripMarks(markdown);
  return { ...p, word_count: plain.split(/\s+/).filter(Boolean).length, markdown, plain };
});

const categories = docsIndex.categories.map((c) => {
  const markdown = fs.readFileSync(path.join(bookDir, c.file), 'utf8').trim();
  return { ...c, word_count: markdown.split(/\s+/).filter(Boolean).length, markdown };
});

fs.writeFileSync(path.join(bookDir, 'BOOK.md'),
  [`# ${spine.title}`, '', `*${spine.subtitle}*`, '', '---', '', ...pages.flatMap((p) => [p.plain, '', '---', ''])].join('\n'));
fs.writeFileSync(path.join(bookDir, 'DOCUMENTATION.md'),
  [`# ${docsIndex.title}`, '', `*${docsIndex.subtitle}*`, '', '---', '', ...categories.flatMap((c) => [c.markdown, '', '---', ''])].join('\n'));
fs.writeFileSync(path.join(bookDir, 'book-data.js'),
  `window.LIVING_BOOK_DATA = ${JSON.stringify({
    updated_at: spine.updated_at,
    reading: { title: spine.title, subtitle: spine.subtitle, pages: pages.map(({ plain, ...r }) => r) },
    documentation: { title: docsIndex.title, subtitle: docsIndex.subtitle, categories }
  }, null, 2)};\n`);
```
