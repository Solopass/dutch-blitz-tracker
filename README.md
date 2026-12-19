# Dutch Blitz Score Tracker

A single-file, offline-ready score tracker for **Dutch Blitz** with zero external dependencies.

## Features
- **Fast Round Entry:** Automatic net score calculation (`Played − 2 × Left`), optional **Simple Points-Only** toggle (hide Blitz pile penalty), live validation, quick-fill helpers, and a thumb-friendly **Quick Card Tally** tap counter.
- **Standings & Tournament Mode:** Tie-aware ranks, Blitz streaks, **Dealer** rotation badge, and **Series Mode** (Best-of-3 / 5 / 7 / Open).
- **History & Charts:** Editable round history matrix, inline delete confirmation, interactive cumulative & per-round net SVG charts with touch scrubbing.
- **Archive & Presets:** Save completed games, **Head-to-Head** win/loss matrix, all-time leaderboard, and saved player group presets (*Family*, *Friday Crew*).
- **Theme, Audio & Accessibility:** Dark/Light mode, 5 surface palettes, custom color pickers, layout/width/column tweaks, 4 synthesized Web Audio sound packs with compressor, optional voice readout, high-visibility focus rings, colorblind-friendly dashed chart lines, and `@media print` scoresheet support.
- **Backup & Shortcuts:** LocalStorage autosave (including half-typed round drafts), Undo/Redo (`Ctrl+Z` / `Ctrl+Y`), `Alt+1`–`Alt+8` Blitz toggle, `?` shortcuts modal, JSON/CSV/Markdown export.

## Deploy on GitHub Pages
1. Create a new public repository on GitHub (e.g., `dutch-blitz-tracker`).
2. Upload `index.html`, `.nojekyll`, and `README.md` (or push via `git`).
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, and click **Save**.
5. Your live tracker will appear at `https://<your-username>.github.io/<repo-name>/` within a minute or two.
