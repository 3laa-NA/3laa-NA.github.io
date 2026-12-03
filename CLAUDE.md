# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal site (3laa: anime, football, MLBB, edits), served by GitHub Pages from `main` at `https://3laa-NA.github.io/`. Plain HTML, CSS and JavaScript: no package manager, no tests. Pushing to `main` publishes. Pages uses its default (legacy Jekyll) build from `/`; no file has front matter, so pages are served as they are.

## Preview

```sh
python3 -m http.server 8000      # from the repo root, then open http://localhost:8000 (and /mvt/)
```

## Structure

- **`index.html` + `assets/style.css`:** the homepage. It's a card grid ("Everything"). Each page on the site gets a hand-written `<a class="card-link">` card with tag pills (an HTML comment marks where to add more). Tags are plain labels; tag filtering was removed on purpose.
- **Report and guide pages** (`gintama-watch-order*.html`, `manga-extensions-report.html`, `repos-report.html`) are flat at the root and **self-contained**: each has its own inline `<style>` (and inline `<script>` where needed) and doesn't use `assets/style.css`. Keep new pages flat and self-contained the same way, then add a card to `index.html`.
- **`mvt/`:** a separate one-page site (Moroccan Verve Talent, a student-project talent platform) with its own `README.md`, styles and scripts. All paths in it are relative, so it works in a subfolder. Its `.nojekyll` only matters if it's deployed as its own repo; GitHub Pages only reads that file at the site root.
  - Content lives in `mvt/assets/js/data.js` (`window.MVT_DATA`: contact, talents, packages, fees, budget, survey, logo parts). The page renders from it. The long texts (introduction, mission, vision, 4 Ps, conclusion) are written directly in `mvt/index.html`.
  - `mvt/assets/js/main.js` holds the interactions: the spray-paint hero (mouse and touch events), talent filters, the plan builder, survey charts and tabs.
  - `mvt/assets/js/icons.js` is a generated Lucide icon set (`window.MVT_ICONS`). Don't edit it by hand.
  - The spray-paint hero must keep working on phones: tap, swipe, and hold-and-drag via touch events, with no text selection while spraying.

## Conventions

- The homepage loads the Inter font from Google Fonts. MVT uses Archivo and Permanent Marker.
- Commit messages are plain-English sentences describing the change (e.g. "Fix MVT talent filters and let the hero paint cover the logo and text").
