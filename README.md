# NOVA

A multi-mode browser arcade with a locally hosted HTML5 game library and separate GN Math and Reid’s Games modes.

## Modes
- **NOVA Arcade** — the main searchable catalogue, with original NOVA games and 96 imported local HTML5 games.
- **GN Math** — opens GN Math in its own full-page mode. The GN Math service and its game catalogue remain hosted by GN Math.
- **Reid’s Games** — a cleaned-up version of the game list from the uploaded HTML file. It keeps 31 selected game links, adds search and category filters, and opens third-party games in new tabs. The original Movies tab and panic-redirect shortcut are not included.
- **Dogeub** — placeholder mode ready for the source files when they are available.

Every mode has the same top navigation so users can switch between them.

## Galaxy-themed main menu
The main NOVA Arcade page now has an animated starfield, drifting nebula glow, and a subtle cursor-aura trail. It also includes 20 curated game entries linking to single-file HTML games in [CoolDude2349/Offline-HTML-Games-Pack](https://github.com/CoolDude2349/Offline-HTML-Games-Pack). Those pack entries are served from jsDelivr and are **not copied into NOVA's repository**, so they are online links rather than locally hosted NOVA files. The original pack describes its collection as offline-capable single-file games; browser and publisher compatibility can still vary.

## Local HTML game collection
The `games/` directory contains NOVA's original small games plus 96 imported game projects:
- 65 games from `sausi-7/games`
- 31 single-file games from `mashukui/web-games`

The importer copies game folders and their local assets where applicable, vendors the Phaser versions used by the first collection, preserves both upstream MIT licence notices, and generates `games/imported-catalog.json`.

The import workflow is `.github/workflows/import-local-games.yml`. It is pinned to specific upstream commits and can be rerun from the repository's **Actions** tab.

## Run locally
Open `index.html` in a modern browser, or serve the repository with a static web server. Some imported games use browser features that work best over HTTP rather than opening the file directly.

## Publish with GitHub Pages
1. Open repository **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select `main` and `/ (root)`, then save.

## Portal features
- Search, genre filters and favourites in NOVA Arcade
- Local HTML game previews and new-tab launch
- Mobile-friendly layout and optional Mobile Mode
- One-click switching between the portal modes

## Notes
- The 96 imported games are real project files stored in this repository; the 31 Reid’s Games entries and 20 Offline-HTML-Games-Pack entries are third-party links, not locally hosted files.
- Touch support varies by game. Mobile Mode changes the portal layout but cannot add touch controls to a game that does not support them.
- External publishers may block embedding, move, or remove their games.
- Keep the upstream MIT licence notices when redistributing the imported source.
- jsDelivr is a CDN for static files, not the host for the full website. Use GitHub Pages for NOVA.
