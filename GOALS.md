# Goals — Ganjoor No

> **DRAFT — proposed by Claude on 2026-12-04. Not approved by Maryam. Nothing here is a commitment until she approves it.**

## Proposed goal

Make Ganjoor No a small, coherent Persian poetry reader: fewer pages, each with the same structure and a fixed way back, where every visualization first shows the whole picture on one screen and then lets the reader pan and zoom — right-to-left, with Persian numerals, and with a source for every number.

## Target user

A Persian reader who loves poetry but is not a specialist — on a phone as often as on a laptop — who wants to read a poem, hear it, and then see where it sits: which poets lived at the same time, who borrowed from whom, which metre and devices it uses.

## What "done" means

- The pruning list is closed: every page left either answers its own question or has been merged or removed, and Maryam has signed off the list.
- Every page uses the shared layout with the fixed back link.
- Every visualization follows [docs/viz-rules.fa.md](docs/viz-rules.fa.md): whole picture first, then pan/zoom; RTL; Persian numerals; sourced.
- Nothing visible depends on unused data (the `data.json` teaching layer is either used or removed).
- The external tests pass on phone and desktop widths in both light and dark themes.

## Success criteria

| Metric | Target | How measured | Baseline (2026-12-04) |
|---|---|---|---|
| Number of top-level pages/tools | Fewer than today, and every remaining one on a list Maryam approved | Count routes in `render()` that render a page (not redirects) | 18 distinct pages (`#/about` and `#/data` count as one), plus 3 redirects (`faal`, `words`, `layers`) |
| Visualizations that open showing the whole picture without scrolling or zooming | 100% | Manual check of each viz at 1300 px and 390 px | Not measured yet |
| Numbers and charts with a visible source | 100% | Manual check per viz page, against `DATA.md` | Not measured yet |
| Overflow or console errors at 1300 px and 390 px, light and dark | 0 | External tests in `maryamjaberi.github.io/tests/` plus manual check | Last run 2026-11-18: overflow fixed on poem page; one open item (message when Ganjoor is down) |
| Tool pages with the fixed back link | 100% | Check each route in `TOOL_ROUTES` renders `<p class="crumb">` | All routes in `TOOL_ROUTES` get it from `paint()`; non-tool pages not audited |

## Questions for Maryam

1. Is the timeline + map merge finished as it is now (one tool, two views on two addresses), or do you want them on a single page?
2. What should happen to the unused `data.json` teaching layer (verse meanings, lexicon, forms) — reuse it somewhere, or remove it?
3. What do you want to do with the `import/ganjoor-no-anonymous` branch (newer `app.js`, `landing.html`, your name removed) — merge parts of it, keep it apart, or drop it?

## Based on

- [docs/project-brief.fa.md](docs/project-brief.fa.md) — goal and final decisions (prune and merge; shared page structure with a fixed back link)
- [docs/viz-rules.fa.md](docs/viz-rules.fa.md) — whole picture first, then pan/zoom; RTL; Persian numerals; sourced
- [STATUS.md](STATUS.md) — what is in the code on 2026-12-04
- [DATA.md](DATA.md) and `README.md` (test notes)
