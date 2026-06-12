# SAP AI-native North Star — Architecture Renders

Thirteen interactive HTML renditions plus a native Excalidraw of the
**SAP AI-native North Star Architecture**, all built from a single shared
JSON source. Each render takes the same data and shows it through a
different mental model: cards, force graph, Notion outline, comic strip,
Gantt, Kanban, flashcards, RPG skill tree, and more.

> Source: https://architecture.learning.sap.com/docs/ai-native-north-star-architecture
>
> Tagline: **From System of Record → System of Context**

## Quick start

```bash
# clone
git clone https://github.com/narendra-babu-m/sap-ai-native-architecture-renders.git
cd sap-ai-native-architecture-renders

# open any render
open renders/sap-ai-native-kanban.html        # macOS
xdg-open renders/sap-ai-native-kanban.html    # linux
```

Every HTML is **single-file, runs from `file://` (double-click)**, and
needs no server. CDN deps (D3, Three.js) load over the wire, the rest is
inlined.

## Renders by activity

### CORE / OVERVIEW
- **`sap-ai-native-north-star.html`** — layered cards, the canonical clean view
- **`sap-ai-native-poster.html`** — vertical infographic, big numbers + side-rail TOC
- **`sap-ai-native-comic.html`** — comic-strip per layer, POW! bursts, fun & memorable

### EXPLORATION (interactive — click / drag / expand)
- **`sap-ai-native-d3.html`** — D3 force graph, drag nodes, see connections
- **`sap-ai-native-outline.html`** — Notion-style nested toggles
- **`sap-ai-native-orgchart.html`** — top-down tree, click-collapse, search

### PRESENTATION (built to show others)
- **`sap-ai-native-deck-slides.html`** — Keynote-style slides, ←/→ keys, F fullscreen
- **`sap-ai-native-scrolly.html`** — parallax scrollytelling

### PLANNING (time / status)
- **`sap-ai-native-roadmap.html`** — now / next / later / horizon swimlanes
- **`sap-ai-native-gantt.html`** — 24-month swim-lanes, NOW marker, zoom
- **`sap-ai-native-kanban.html`** ★ — Trello board, the favourite for status

### LEARNING (study / drill)
- **`sap-ai-native-flashcards.html`** — Anki-style spaced repetition, ←/→ swipe
- **`sap-ai-native-skilltree.html`** — RPG talent tree, unlock + rank-up nodes

### NATIVE EDIT
- **`sap-ai-native-north-star.excalidraw`** — 374 elements, opens in
  [ExcalidrawZ.app](https://github.com/likui628/excalidraw-z) or excalidraw.com.
  Live link: <https://excalidraw.com/#json=vf_uFdTBlxfx9MMcexv2v,9CtGRkajYnR_UJuwmqkaEg>

## How the data works

Everything reads from `data/sap-ai-native-data.json` (35 KB). Edit it
once and every render updates on next load.

Schema (truncated):

```json
{
  "title": "SAP AI-native North Star",
  "source": "https://architecture.learning.sap.com/docs/ai-native-north-star-architecture",
  "layers": [
    {
      "id": "ux", "num": 1, "name": "User Experience",
      "tagline": "...", "summary": "...", "color": "#74c0fc",
      "components": [{"name": "Joule Work", "short": "...", "detail": "..."}]
    }
  ],
  "left_band":  {...},   // ISEGC band (Integration / Security / Ethics / Governance / Compliance)
  "right_band": {...},   // Ecosystem band
  "bottom":     [...]    // Cloud, Customer-Specific Dev, Quantum
}
```

### Color palette (consistent across renders)

| Section            | Color     |
|--------------------|-----------|
| UX                 | `#74c0fc` |
| Process            | `#b197fc` |
| Foundation         | `#63e6be` |
| Platform           | `#ffd43b` |
| Trust band (left)  | `#ff8787` |
| Ecosystem (right)  | `#ffa94d` |
| Cloud              | `#51cf66` |
| Customer-Specific  | `#ff922b` |
| Quantum            | `#adb5bd` |

## Reuse for any topic

These 13 templates are reusable for **any structured architecture or
taxonomy**. The workflow:

1. Build a `<topic>-data.json` matching the schema above
2. Copy any template (`cp renders/sap-ai-native-kanban.html renders/<topic>-kanban.html`)
3. Swap the inline `const DATA = ...` block (or the fetch path)
4. Open in browser

The `skills/design-architecture-render.md` file documents the menu and
build procedure for the Hermes Agent that produced this repo.

## File map

```
.
├── README.md                                    this file
├── docs/
│   └── SESSION-NOTES.md                         full session log + decisions
├── data/
│   └── sap-ai-native-data.json                  shared source of truth
├── renders/
│   ├── sap-ai-native-north-star.html            CORE
│   ├── sap-ai-native-poster.html
│   ├── sap-ai-native-comic.html
│   ├── sap-ai-native-d3.html                    EXPLORATION
│   ├── sap-ai-native-outline.html
│   ├── sap-ai-native-orgchart.html
│   ├── sap-ai-native-deck-slides.html           PRESENTATION
│   ├── sap-ai-native-scrolly.html
│   ├── sap-ai-native-roadmap.html               PLANNING
│   ├── sap-ai-native-gantt.html
│   ├── sap-ai-native-kanban.html                ★ favourite
│   ├── sap-ai-native-flashcards.html            LEARNING
│   ├── sap-ai-native-skilltree.html
│   └── sap-ai-native-north-star.excalidraw      NATIVE EDIT
└── skills/
    └── design-architecture-render.md            Hermes skill (menu router)
```

## Caveats / known synthetic data

These fields are **derived, not from the source spec**:

- Roadmap maturity buckets (`now/next/later/horizon`) — `md5(name+id) % 4`
- Gantt month placement — also hash-derived
- Skill-tree max-rank per node — `1 + md5(name) % 3`
- Flashcards "got it / didn't know" stats — your runtime score

The component names, descriptions, layer structure, taglines, and
summaries are all from the official SAP source.

## Recovery / Phoenix

If this repo is wiped:

1. Re-scrape `https://architecture.learning.sap.com/docs/ai-native-north-star-architecture`
2. Rebuild `data/sap-ai-native-data.json` matching the schema above
3. Restore renders by re-running the Hermes skill `design-architecture-render`
4. The Excalidraw v2 link at the top of this README is the canonical fallback

## Next steps

- [ ] Compare Kanban render with Notion's Kanban — surface what to add
      (drag-between-columns, sub-task checklists, cover images, swimlanes
      by assignee, linked-DB filters)
- [ ] Wire up the `excalidraw` skill upload script for one-click sharing
- [ ] Add a `compare` page that opens 2 renders side-by-side
- [ ] PNG/SVG export per render
- [ ] Cross-cutting overlay: dashed teal "context compounds ↑" + dashed red "trust governs ↓"

## License

MIT — copy, fork, remix.
