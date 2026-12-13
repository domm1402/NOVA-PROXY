# NOVA

A static browser arcade built with HTML, CSS, JavaScript and SVG. It includes both locally hosted games and a curated directory of external experiences.

## Run locally
Open `index.html` in a modern browser, or serve the repository with any static web server.

## Publish with GitHub Pages
1. Open the repository settings.
2. Select **Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Locally hosted HTML games
These games are actual files in this repository, not external game links:

- `games/2048/index.html` — number-tile puzzle with keyboard, swipe and touch-button controls.
- `games/snake/index.html` — Snake with keyboard and touch-pad controls.
- `games/memory-match/index.html` — card-matching puzzle.
- `games/tic-tac-toe/index.html` — two-player Tic Tac Toe.
- `games/breakout/index.html` — Breakout with keyboard and touch-button controls.

Each local game is self-contained HTML with its CSS and JavaScript included.

## Portal features
- Search and category filters
- Favourites saved in local storage
- Responsive layout and optional Mobile Mode
- Local game previews inside NOVA, with a new-tab option
- SVG brand mark

## Notes
- The local games above are original NOVA implementations. The external directory entries remain links to their publishers.
- External publishers may block iframe previews. Use Open in new tab if a preview does not load.
- NOVA's Mobile Mode adjusts the portal interface; it cannot inject keyboard events into third-party cross-origin games.
- This is an initial local collection, not a 7,500-game archive. Only add third-party game files when their licence or the creator's permission allows redistribution, and preserve required notices.
- jsDelivr is a CDN for static files, not the recommended host for the full website. Use GitHub Pages for the site itself.
