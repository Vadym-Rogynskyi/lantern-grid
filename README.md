# Lantern Grid

Light every room in the paper house. Lanterns shine in straight lines, must never see each other, and must obey the numbered walls.

**Live site:** https://vadym-rogynskyi.github.io/lantern-grid/

![Screenshot of Lantern Grid](cover.jpg)

## What it does

- Endless puzzles generated and solved in your browser
- Three house sizes and difficulties
- Warm light that spreads along corridors as you place lanterns
- Conflict warnings and hints that explain themselves
- Daily puzzle shared by everyone

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
