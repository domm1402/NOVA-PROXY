# NOVA

A static browser arcade built with HTML, CSS, JavaScript and SVG. It combines a curated directory with locally hosted HTML5 games.

## Run locally
Open `index.html` in a modern browser, or serve the repository with a static web server.

## Publish with GitHub Pages
1. Open repository **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select `main` and `/ (root)`, then save.

## Local HTML game collection
The `games/` directory contains NOVA's own small games plus a larger imported collection. Imported games are copied as complete game folders with their HTML, JavaScript, CSS, images, audio and other local assets. Phaser engine files are vendored under `assets/vendor/` so the imported games do not need to fetch Phaser from a CDN at play time.

The import workflow is in `.github/workflows/import-local-games.yml`. It imports a curated allowlist of redistributable games from an MIT-licensed public source project, keeps the upstream MIT notice, and generates `games/imported-catalog.json`. It can be run again from the repository's **Actions** tab.

## Portal features
- Search, genre filters and favourites
- Locally hosted HTML game previews inside NOVA
- New-tab launch option
- Responsive layout and optional Mobile Mode
- SVG brand mark

## Notes
- The imported collection is a curated batch, not a 1,000-game archive.
- Touch support varies by game; Mobile Mode adjusts NOVA's interface but cannot invent touch controls for a game that does not have them.
- The external directory entries remain links to their publishers. Only entries labelled **Local HTML** are stored in this repository.
- Respect each game's licence and keep attribution notices when redistributing source files.
- jsDelivr is a CDN for static files, not the recommended host for the full website. Use GitHub Pages for NOVA.
