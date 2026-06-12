---
name: design-architecture-render
description: When Naren asks for a "design", "diagram", "architecture", or "visual" of any system/topic/concept, FIRST present the curated menu of 14 proven render paradigms and ask which ones he wants. Each is a single-file HTML or Excalidraw file built from a shared JSON source. Do not just pick one and build. Do not batch-iterate (use paradigm-iteration for that — this is the converged short-list).
version: 1.0.0
author: Naren
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [design, architecture, diagram, visualization, html, excalidraw, naren-preference, menu, router]
    related_skills: [paradigm-iteration, visualization-paradigm-iteration, excalidraw, claude-design, architecture-diagram, dense-data-dashboards]
---

# Design / Architecture Render — Naren's Curated Menu

When Naren says any of:

- "create an architecture / diagram / design of X"
- "visualize X"
- "show me the architecture of X"
- "I want a diagram for X"
- "build a design for X"
- "draw X"

DO NOT pick a paradigm yourself and DO NOT default to Excalidraw. **Present the menu below and ask which renders he wants.** This skill is the *short-list* — paradigms Naren has personally judged keepers across iteration sessions on the SAP AI-native architecture (2026-06).

If Naren wants to *explore* (\"show me alternatives\", \"more options\", \"what else\"), load `paradigm-iteration` instead and run the batch loop.

## Step 0 — Classify the data shape FIRST (before showing the menu)

Before presenting the 14-paradigm menu, decide if the topic is **architectural/narrative** or **tabular/dataset**. The menu only fits the first; the second needs a different toolkit and rendering both wastes a turn (Naren rejected the architectural paradigms wholesale on the train-atlas session 2026-06 with "existing designs are all not good, except kanban, I need a table view to see, sort, group etc").

**Tabular signals** (skip the menu, build Tabulator + themed kanban):
- Source is a flat dataset with rows × repeated column structure: schedules, fare tables, product catalogs, log dumps, screening results, comparison matrices.
- User says or implies: "sort by", "filter by", "group by", "spreadsheet", "table view", columns named "fare/price/duration/days/status/quantity".
- Fields are mostly small atomic values (numbers, codes, short strings) not paragraphs.
- The natural question is "find me X under condition Y" not "show me how X works".

→ Build the two-view atlas pattern: a **Tabulator.js sortable/filterable/groupable table** (`https://unpkg.com/tabulator-tables@5.5.2`) plus a **themed kanban summary** with summary cards on top (clickable → modal with full row list). See `references/tabulator-tabular-pattern.md` for the proven shape. **Default the palette to soft warm light** per `references/light-mode-palette.md` — Naren rejected dark twice on the train-atlas session ("too contrast", "looks like crap, make it soft light theme, beautify with colors"). Only fall back to dark Primer (`references/dark-mode-palette.md`) when explicitly asked or for code-editor / monitoring contexts.

**Architectural/narrative signals** (present the 14-paradigm menu below):
- Source is a system, concept, hierarchy, story, or roadmap — components nest into layers, layers tell a sequence.
- User says: "architecture", "design", "diagram", "visualize how", "explain", "story of".
- Fields are mostly prose summaries, not atomic data.

**Operator-console / SMB-system signals** (skip the menu, route to `operator-guide-html`):
- User says "build me an HTML page for my [store / restaurant / clinic / gym / business]" or "make me a system / dashboard for managing [attendance + stock + customers + reports]".
- Phrasing is "first prepare this as a html page then we will add more" — they want a working operations console, not a visualization.
- The artifact lifespan is "open it daily and use it", not "show in a meeting once".
- → Load `operator-guide-html` and its `references/smb-operations-console.md`. Don't show the 14-paradigm menu — that's for narratives, not for building someone's daily-use ops surface. Caught and corrected this on a dept-store session 2026-06: initial reflex was to load this skill, then pivoted on re-reading the prompt ("first prepare this as html page" = build, not visualize).

**If genuinely unsure, ask ONE clarifying question first:** *"Is this tabular data (sort/filter/group use case) or a system/story (visual paradigm use case)?"* Don't build 11 paradigms speculatively.

## The Menu — present this verbatim (architectural/narrative case only)

```
Pick which renders you want (any combo). Tell me the topic + source (URL/text/spec) and I'll build them.

CORE / OVERVIEW
  1. north-star    layered cards, the canonical clean view
  2. poster        vertical infographic, big numbers + side-rail TOC
  3. comic         comic-strip per layer, POW! bursts (fun, memorable)

EXPLORATION (interactive — click/drag/expand)
  4. d3            force graph, drag nodes, see connections
  5. outline       Notion-style nested toggles
  6. orgchart      top-down tree, click-collapse, search

PRESENTATION (built to show others)
  7. deck-slides   Keynote-style slides, ←/→ keys, F fullscreen
  8. scrolly       parallax scrollytelling

PLANNING (time / status)
  9. roadmap       now / next / later / horizon swimlanes
 10. gantt         24-month swim-lanes, NOW marker, zoom
 11. kanban        Trello board (Naren's favourite for status)

LEARNING (study / drill)
 12. flashcards    Anki-style spaced repetition with ←/→ swipe
 13. skilltree     RPG talent tree, unlock + rank-up nodes

NATIVE EDIT
 14. excalidraw    .excalidraw file, hand-drawn, edits in ExcalidrawZ.app
```

Then wait for him to pick.

## Build Procedure (after he picks)

### 1. Extract data ONCE

Build a shared `~/Diagrams/<topic>-data.json` with this shape (adapt fields to the topic):

```json
{
  "title": "...", "subtitle": "...", "source": "<url-or-spec>",
  "layers": [
    {
      "id": "...", "num": 1, "name": "...",
      "tagline": "...", "summary": "...",
      "color": "#74c0fc",
      "components": [{"name": "...", "short": "...", "detail": "..."}]
    }
  ],
  "left_band":  {"id":"...","num":...,"name":"...","tagline":"...","groups":[{"items":[...]}]},
  "right_band": {...},
  "bottom":     [{"id":"...","num":...,"name":"...","items":[...]}]
}
```

If the topic doesn't have left/right bands or a bottom row, drop those fields — the templates degrade gracefully when arrays are empty.

Use this color palette (continuity across renders):

```
ux/layer1  #74c0fc   foundation/layer3 #63e6be   left-band  #ff8787   cloud   #51cf66
process/2  #b197fc   platform/layer4   #ffd43b   right-band #ffa94d   custom  #ff922b
                                                                       quantum #adb5bd
accent #4dabf7   text #e6e8ec   bg #0b0e14   panel #161b25   border #2a3243
```

### 2. Reuse the proven templates — adapter pattern

The 14 reference HTMLs live at `~/Diagrams/sap-ai-native-*.html`. They are the **canonical implementations**. BUT each template uses a DIFFERENT top-level variable name and a slightly different data shape — there is no single `data.json` reference to swap. You must adapt the master JSON to each template's expected shape, then patch the inline `const VAR = ...;` line.

Per-template variable map (verified 2026-06):

```
north-star    const DATA      = {...}            (full master shape — layers + bands + bottom)
outline       const DATA      = {...}            (full master shape)
scrolly       const DATA      = {...}            (full master shape)
poster        const SECTIONS  = [layers...]      (layers, each with title+items)
kanban        const COLS      = [layers as cols] (each layer → column with cards[])
comic         const PANELS    = [layers...]      (each layer → panel)
orgchart      const SECTIONS  = [layers...]
deck-slides   const SLIDES    = [{type:title|section|card,...}]
roadmap       const ROWS      = [layers as rows]
gantt         const SECTIONS  + const BARS       (two vars; bars are time-positioned items)
d3            const GRAPH + const COLORS + const GROUP_LABEL  (3 vars; flatten to nodes+links)
```

**One-liner: use the ready-made batch renderer.**

```bash
# After writing ~/Diagrams/<topic>-data.json:
python ~/.hermes/skills/creative/design-architecture-render/scripts/render_all_paradigms.py <topic>
```

That script does all 11 HTML paradigms (excalidraw is separate per the `excalidraw` skill, flashcards/skilltree have bespoke shapes — extend if Naren picks them). It writes `<topic>-<paradigm>.html` for each plus a `<topic>-index.html` fan-out page that opens automatically.

If only patching one paradigm by hand:

```bash
cp ~/Diagrams/sap-ai-native-kanban.html ~/Diagrams/<topic>-kanban.html
# Then with Python: regex-replace `^const COLS = .*?;$` (multiline) with the adapted JSON literal.
# See scripts/render_all_paradigms.py adapt_kanban() for the transform.
```

### 2b. Index page fan-out

When Naren picks 3+ paradigms (or "all of them"), also write `~/Diagrams/<topic>-index.html` — a single dark-themed grid page linking to each render. This matches the pattern from the Wealth Preservation session and Naren's "categorize → top-3" workflow: he scans the index, picks 2-3 keepers, the rest get deleted. The `render_all_paradigms.py` script generates this automatically.

For the `excalidraw` choice, follow the `excalidraw` skill — bound-text-in-container only, normalize JSON (seed/version/versionNonce/groupIds), use the upload script for excalidraw.com, and remember `open -a ExcalidrawZ` does NOT auto-load files (drag/drop or File → Import).

### 3. Single-file `file://` rule

All HTMLs must work via double-click on `file://` — no runtime `fetch()`. Either:
- Inline JSON as `const DATA = {...}` literal, OR
- Pre-render server-side: Python writes the data + DOM into the HTML so JS only handles interactivity.

Do NOT use runtime template-literal generation for many panes (broke the original dashboard under file:// — 2 silent JS exceptions blanked the body).

### 3b. Slide ordering for presentation paradigms (deck-slides, scrolly, poster)

When the audience includes **functional / non-technical colleagues** (which is most of Naren's team meetings), **lead with a personal-motivation slide before the technical-pain slide.** Verified on the DMC POD Toolkit deck (2026-06): Naren explicitly added a "Why I built this" slide in front of "The pain we started with" with the rationale "*functional colleagues won't be interested in [architecture diagrams]*" — they connect with the human "why am I clicking through 60 PODs?" framing before they accept the technical solution.

Default opening order for any presentation render that tells a build-something-new story:

```
01. Why I built this   — first-person motivation, the question you asked yourself,
                         the boring/repetitive thing you were doing manually,
                         the "we'll do this again next quarter" recurrence point
02. The pain we started with   — technical problem statement, scope, current ritual
03. What we built       — the solution, in one paragraph
04+. Feature pillars   — one slide per major capability
0N-1. Roadmap / what's next
0N. Questions?
```

The "Why" slide should be FIRST-PERSON (I sat down... I asked myself...), not third-person ("the team identified..."). This is what makes it land with functional audiences who want to know if the builder shares their daily frustration. Treat this as the default opener for any "design a deck for our team meeting" task unless Naren explicitly says "skip the why".

### 4. Verification before declaring done

For each render produced:
1. File exists, non-zero bytes
2. Opens via `open <file>` without console errors (use `browser_console` if checking)
3. Page is non-empty after JS runs (`document.body.children.length > 0`)
4. At least one click target wired up (panel opens, toggle works)

### 5. Output format

```
Built and opened N renders for <topic>:

  ~/Diagrams/<topic>-<paradigm>.html  — one-line description
  ...

Source data: ~/Diagrams/<topic>-data.json
```

If any data is synthetic (e.g., roadmap month placement from md5 hash), DISCLOSE explicitly:
> Caveat: roadmap buckets are synthetic from md5(name+id) % 4 — would need real data to be true.

## Pitfalls

- **Tabular/dataset topics need a different toolkit, not this menu.** When the source is a flat dataset (rows × columns × fares × dates × categories) — train schedules, stock screens, product catalogs, log dumps, anything that wants sort/filter/group/search — the 14 paradigms here are the WRONG menu. Kanban survives (themed columns of cards), but north-star/poster/scrolly/comic/d3/orgchart/deck/roadmap/gantt are all narrative or hierarchical and they obscure tabular data. Reach for **Tabulator.js** (`https://unpkg.com/tabulator-tables@5.5.2`) on a refined dark palette for the sortable table, plus a thin theme-grouped kanban summary on top. See `references/tabulator-tabular-pattern.md` for the proven two-view atlas pattern. Step 0 above now does this routing automatically — don't skip it.
- **Default to soft warm light, not dark, for tabular/browsing UIs.** Verified twice on the train-atlas session 2026-06: dark v1 ("too contrast"), refined dark Primer v2 ("looks like crap, looks so rigid, make it soft light theme, beautify with colors"), soft warm light landed first try. The full token set + Tabulator overrides + pastel category mapping live in `references/light-mode-palette.md` — use that as the starting point. Key elements that distinguish "warm light" from a generic light theme: cream `#faf8f5` bg with three radial-gradient washes (peach top-left, sky top-right, sage bottom), beige borders never gray, gradient-text H1 (rose→peach→apricot), Fraunces serif for hero, Inter for UI, JetBrains Mono for codes/numerics, fares in amber-brown so they don't fight green category tags, mint pills for DAILY status, peach-rose gradient on Tabulator group rows. Use the dark Primer palette (`references/dark-mode-palette.md`) only for code editors, monitoring dashboards, or when explicitly asked.
- **Don't skip the menu.** Naren wants to choose. Building the wrong paradigm wastes a turn.
- **Don't redesign the templates from scratch.** They are the converged answer — copy them.
- **Don't assume one variable name.** Each template uses a different `const VAR` (DATA / COLS / PANELS / SECTIONS / SLIDES / ROWS / BARS / GRAPH+COLORS+GROUP_LABEL). See the Per-template variable map above. Use `scripts/render_all_paradigms.py` rather than hand-rolling.
- **Multi-line `const` literals need a separate regex.** d3's `GROUP_LABEL` is written as a multi-line `{...}`; a single-line `^const X = .*?;$` regex misses it. Fall through to a `re.DOTALL` `\{[^}]*\}` pattern. The renderer script already handles both; don't reinvent.
- **Adapter sub-key drift — VERIFY BEFORE TRUSTING `render_all_paradigms.py` output.** The script's `adapt_orgchart` (and any other adapter) produces SECTIONS with a `components` field, but the actual orgchart template iterates `s.items.map(...)`. This was caught in the OI POD handoff render (2026-06): orgchart rendered blank (10 graphics-symbols, 0 SVG children, body length 136 chars). The fix is to re-adapt with the template's actual key name. **Always open the template, search for the inner key (`s.items`, `s.cards`, `s.components`, `L.children`), and confirm the adapter emits the matching name.** If it doesn't, hand-patch that one paradigm with `re.sub(r"^const SECTIONS = .*?;\s*$", new_const, src, count=1, flags=re.MULTILINE)` after rebuilding the data with the right inner key. Don't assume the script is right — the templates were edited once and the script never caught up.
- **Post-render branding cleanup — the script misses three hot-spots.** After running `render_all_paradigms.py`, search the output for leftover SAP AI-native strings and patch them by hand:
  1. Header bar: `<h1>SAP AI-native <span>` → `<h1>{your-topic-short} <span>` (the script's `title` regex doesn't match this h1 pattern).
  2. Hardcoded root labels in JS: orgchart has `name: 'AI-native North Star'` literally in its hierarchy root. d3 may have similar. Grep `"AI-native\|North Star"` and replace.
  3. Footer source link: `architecture.learning.sap.com` href + display text. Replace with the actual source path/URL of your topic.
  4. **Scrolly sidebar `<nav>` is hardcoded HTML, not data-driven** — must be rebuilt from `data['layers']` after patching `DATA`. Same for per-section CSS class colour overrides (`.toc a.ux`, etc. — won't match new section IDs).
  5. **"North Star" suffix lingers** even after `SAP AI-native` swap — substitute or strip it as a separate token.
  See `references/post-render-cleanup.md` for the verified regex set, the scrolly nav rebuild snippet, and the per-id CSS injection pattern.
- **Use `patch_const()` (bracket-counter), not regex, for multi-line const literals.** deck-slides' `const SLIDES = [{...}, {...}]` and scrolly's `const DATA = {...}` span 200+ lines with nested arrays/objects — `re.sub(r"^const X = .*?;$", ..., MULTILINE)` matches zero. The build then silently produces an unpatched template (file on disk looks fine, browser shows original SAP AI-native data). The bracket-counting helper in `references/post-render-cleanup.md` handles both. Always assert the returned text differs from input, or re-grep for stale tokens.
- **Don't write JSON data files with surrogate-pair emoji escapes.** Writing `"icon": "\ud83d\udca1"` as a Python literal then round-tripping through `json.dump(..., ensure_ascii=False)` raises `UnicodeEncodeError: surrogates not allowed`. Use the actual emoji character (`"icon": "💡"`) or `ensure_ascii=True`. Burned a regen cycle on the DMC POD Toolkit session — half-written file truncated mid-string and corrupted the data store. See `references/post-render-cleanup.md`.
- **Don't reintroduce rejected paradigms.** Cytoscape, sunburst, treemap, isometric, matrix, metro, chord, honeycomb, columns, command, deck, sankey, starmap, periodic, voronoi, pictogram, terminal, gallery, particles, blueprint, magazine, mindmap, pinboard, 3d, walkthrough, receipt, dashboard — all rejected, do NOT propose.
- **Don't use Mermaid.** Naren rejects it categorically.
- **Don't introduce em/en-dashes** in any user-facing copy. Use commas, colons, "and"/"but"/"so" instead. Humanize tone.
- **Don't strip standalone text in Excalidraw.** Always bound-text-in-container.

## Triggers (when to load this skill)

- Phrases: "design of", "architecture for", "diagram of", "visualize", "build a render of", "show me X visually", "create an architecture from <URL>"
- A new topic Naren wants rendered (not iteration on an existing one)
- A request that previously would have triggered Excalidraw-only response

## When NOT to use

- Naren explicitly says "iterate" / "show me alternatives" / "more paradigms" → use `paradigm-iteration` instead
- Single specified paradigm (e.g., "build me a Gantt for X") → just build it directly using the proven template
- Brand-styled landing page or one-off polish → use `claude-design`
- Pure data dashboard with KPIs/panes → use `dense-data-dashboards`
- Architecture diagram in dark-themed SVG → use `architecture-diagram`

## Phoenix / Recovery

The 14 templates at `~/Diagrams/sap-ai-native-*.html` are the recovery seed. If they're lost, regenerate from the SAP AI-native session (Excalidraw v2 link `https://excalidraw.com/#json=vf_uFdTBlxfx9MMcexv2v,9CtGRkajYnR_UJuwmqkaEg`) or rebuild from any future topic's data.json using the patterns above.
