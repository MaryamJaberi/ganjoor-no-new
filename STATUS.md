# Project Status — Ganjoor No (Anonymous Build) (`ganjoor-no-anonymous`)

## What It Is
A standalone static build/variant of Ganjoor No (گنجور نو) — a Persian poetry reading room and literary discovery app backed by the public Ganjoor API, with interactive poet timelines, birthplace maps, Shahnameh trees, meter/rhetoric tools, and search.

## What Works Now
- Complete static SPA (`index.html`, `landing.html`, `app.js`, `styles.css`) ready for static hosting (`.nojekyll` included).
- Interactive literary discovery tools: contemporary poets map (`iran.svg`, `realm.svg`, `mideast.json`), poet timeline, tazmin bridges, literary figures, meters, rhetoric, search, and local reading library.
- Local curated dataset (`data.json`, documented in `DATA.md`) combined with live Ganjoor public API calls.

## What Is Half-Done
- Separate standalone snapshot from `MaryamJaberi/ganjoor-no-new`; potential merge/consolidation decision pending.
- No automated tests inside this repo (previously tested externally via `maryamjaberi.github.io/tests/`).

## Known Bugs / Security Notes
- Needs a clearer user-facing fallback message when the external Ganjoor API is unreachable (noted in `README.md`).
- No hardcoded secrets or `.env` files found.

## Tech Stack
- Vanilla HTML5, CSS3, JavaScript (SPA), SVG maps
- Python 3 helper script (`build-mideast.py`)

## Where Data / Images Live
- Data files: `data.json`, `mideast.json`, `DATA.md`
- Vector maps & icons: `iran.svg`, `realm.svg`, `favicon.svg`

## Live Link
- Main Ganjoor No deployment: https://maryamjaberi.github.io/ganjoor-no/ (this anonymous variant is not separately deployed)
