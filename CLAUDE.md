# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-page **Chord Key Finder** web app: given a set of chords, it identifies which musical keys contain them. Pure HTML/CSS/Vanilla JS — no build step, no dependencies, no framework.

## Running Locally

Open `index.html` directly in a browser, or serve it with any HTTP server:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Deployment

Deployed to Cloudflare Pages. Project name: `chord-key-finder`.

```bash
wrangler pages publish .
```

## Architecture

The entire application lives in `index.html`. JavaScript is organized into distinct logical sections (by comment blocks):

1. **Music theory data** — 12 chromatic notes, major/minor scale intervals, all 24 keys (12 major + 12 minor) generated from interval arrays, with diatonic chords and Roman numeral notation per key.

2. **Parser** — Converts free-text chord input to internal chord IDs. Handles Unicode accidentals (♯/♭), enharmonic equivalents (Db → C#), and multiple suffix formats (maj/m/dim/°). Returns structured errors on invalid input.

3. **State** — Two global variables: `selected` (a `Set` of active chord IDs) and `filterType` (active tab in the chord picker).

4. **Scoring algorithm** — For each of the 24 keys, counts how many selected chords are diatonic to it. Results are sorted by score; keys with score equal to `selected.size` are "perfect matches."

5. **Render functions** — `update()` is the master re-render function, calling `renderGrid()`, `renderPills()`, `renderTopMatch()`, and `renderOtherMatches()`. All rendering uses `innerHTML` string templates — no virtual DOM or diffing.

6. **Event wiring** — Text input fires the parser on every `input` event; chord grid uses event delegation on the grid container; pills remove themselves on click.

## Key Conventions

- Chord IDs are strings like `"C_M"`, `"F#_m"`, `"Bb_dim"` (note + underscore + type).
- All 12 notes are stored as sharps internally; flats are normalized at parse time.
- The chord picker grid is rebuilt from scratch on every `update()` call; DOM state is not preserved between renders.
