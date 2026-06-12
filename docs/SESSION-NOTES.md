# Session Notes — SAP AI-native North Star Architecture Renders

> Build session: 2026-06-08 (Naren + Hermes Agent)
>
> Outcome: 13 interactive HTML renders + 1 Excalidraw + shared JSON +
> Hermes skill router. Curated down from ~30 paradigms tried.

## Goal

Produce a detailed visual representation of the
**SAP AI-native North Star Architecture**
(<https://architecture.learning.sap.com/docs/ai-native-north-star-architecture>)
capturing all four layers (UX, Process, Foundation, Platform/BTP), the
two cross-cutting bands (left = Integration/Security/Ethics/Governance/
Compliance, right = Ecosystem), and the bottom row (Cloud,
Customer-Specific Dev, Quantum). Naren wanted high detail, populated
text labels, interactivity, and *multiple* paradigms to compare.

## Method — Paradigm iteration

Followed the `paradigm-iteration` skill workflow:

1. Extract data ONCE → `sap-ai-native-data.json` (35 KB shared source)
2. Build paradigms in batches of 3-4
3. Open all at once via `open <files>...` for side-by-side judgement
4. Naren judges → keep / drop verbatim
5. Drops: `rm -f` immediately, no archive
6. Next batch: zero overlap with anything tried (kept or rejected)
7. Stop when Naren explicitly converges

## Tried / kept / rejected

### Kept (13 + 1 Excalidraw)

| File | Activity | One-liner |
|---|---|---|
| north-star.html | core | layered cards, canonical clean view |
| poster.html | core | vertical infographic, big numbers + side-rail TOC |
| comic.html | core | comic-strip per layer, POW! bursts |
| d3.html | exploration | D3 force graph, drag nodes |
| outline.html | exploration | Notion-style nested toggles |
| orgchart.html | exploration | top-down tree, click-collapse, search |
| deck-slides.html | presentation | Keynote-style, ←/→ keys, F fullscreen |
| scrolly.html | presentation | parallax scrollytelling |
| roadmap.html | planning | now / next / later / horizon swimlanes |
| gantt.html | planning | 24-month swim-lanes, NOW marker, zoom |
| **kanban.html** ★ | planning | Trello board (Naren's favourite — beats Obsidian) |
| flashcards.html | learning | Anki-style spaced repetition, ←/→ swipe |
| skilltree.html | learning | RPG talent tree, unlock + rank-up |
| north-star.excalidraw | native | 374-element hand-drawn |

### Rejected (deleted, do NOT propose again)

cytoscape · sunburst · treemap · isometric · matrix · metro · chord ·
honeycomb · columns · command · deck (trading-card) · sankey · starmap ·
periodic · voronoi · pictogram · terminal · gallery · particles ·
blueprint · magazine · mindmap · pinboard · 3d · walkthrough · receipt ·
dashboard · festival · **Mermaid** (categorical reject)

## Lessons / pitfalls discovered

### Excalidraw round-trip strips standalone text labels

V1 had 196 elements with separate text nodes — most empty after upload
to excalidraw.com. Fixed v2 by binding text inside containers:

```python
{"type": "rectangle", "id": "...", ..., "boundElements": [{"type":"text","id":"text-1"}]}
{"type": "text", "id": "text-1", "containerId": "...", "text": "Joule Work"}
```

→ V2 = 374 elements (each container has bound text).

### `open -a ExcalidrawZ <file>` does not auto-load

Have to drag/drop or File → Import. Documented in the `excalidraw` skill.

### `file://` runtime template-literal failures

The original dashboard built 13 panes via JS template literals at runtime.
Worked fine over `http://localhost:8765` (verified via
`python3 -m http.server`) but blanked completely under `file://` —
two silent JS exceptions. Fix was to **pre-render server-side** in
Python so JS only handles clicks + filters. Eventually dropped the
dashboard entirely as not useful for Naren's activities.

### Kanban beats Obsidian Kanban for status

Naren's verdict. Next steps: compare with Notion to find what's missing
(drag-between-columns, sub-task checklists, cover images, linked DB
filters, swimlanes by assignee).

## What the data captures

```json
{
  "layers": [
    {"id":"ux", "num":1, "name":"User Experience", ...},
    {"id":"process", "num":2, "name":"Process", ...},
    {"id":"foundation", "num":3, "name":"Foundation", ...},
    {"id":"platform", "num":4, "name":"Platform / BTP", ...}
  ],
  "left_band":  {"id":"isegc", "name":"Integration · Security · Ethics · Governance · Compliance"},
  "right_band": {"id":"ecosystem", "name":"Ecosystem"},
  "bottom": [
    {"id":"cloud", "name":"SAP Cloud"},
    {"id":"customer-dev", "name":"Customer-Specific Dev"},
    {"id":"quantum", "name":"Quantum"}
  ]
}
```

## Cross-cutting visual semantics (preserved across renders)

- **Dashed teal arrow, upward (left side)**: `context compounds ↑`
- **Dashed red arrow, downward (right side)**: `trust governs ↓`
- **Bottom row** anchors the stack in real infrastructure choices

## Reusable Hermes skill

`design-architecture-render` (in `~/.hermes/skills/creative/`):

- Triggers: "create an architecture / diagram / design of X" requests
- Action: present the 14-paradigm menu, wait for Naren's pick
- Build: copy the proven template, swap data.json
- Lives in this repo at `skills/design-architecture-render.md`

The skill **explicitly forbids** Mermaid and the 28 rejected paradigms.

## Phoenix / recovery sequence

If everything is wiped:

1. Re-scrape source URL
2. Rebuild `sap-ai-native-data.json` matching the schema
3. Restore Excalidraw v2 from
   <https://excalidraw.com/#json=vf_uFdTBlxfx9MMcexv2v,9CtGRkajYnR_UJuwmqkaEg>
4. Re-render via the Hermes `design-architecture-render` skill
5. This README + session-notes provide the menu, palette, and pitfalls

## Cost

Session ran ~$5.50 in model spend. Major cost drivers:
- Initial scrape + Excalidraw v1
- ~30 paradigm builds (each ~10-30 KB of JS authoring)
- 2× v2 rebuild (Excalidraw bound-text, dashboard server-side)
- Final pruning conversation

## Resume points

If picking this back up:

- [ ] **Notion Kanban comparison** — patch our kanban.html with the gaps
- [ ] **Cross-cutting overlay** — add the teal/red context+trust arrows
      across all renders (currently in poster + Excalidraw only)
- [ ] **PNG/SVG export buttons** — per-render, especially deck-slides + poster
- [ ] **Compare page** — open any 2 renders side-by-side in iframes
- [ ] **Sequence-flow demo** — animate a real request walking the layers
      (an "agent dispute resolution" example would be great)

## Naren's verbatim signals (for tone-calibration)

- "soo good" — high signal keep
- "wow" — high signal keep
- "really good" — keep
- "good" / "okay" — keep but lukewarm
- "drop X" / "delete X" / "X out" / "X is of no use" — `rm -f` immediately
- "okay for now, but not much required" — kept-but-lukewarm; don't expand the family
- "more" — next batch, no overlap
