# dmz-fob-xe

A Corsair iCUE widget for the XENEON EDGE touch display that shows Call of Duty: Modern Warfare 4 DMZ reference info at a glance. It is plain HTML, CSS and JS, with no bundler needed.

## Features

- **Map**: the DMZ map, taken from codcentral.net. Round icon pins per category (our own inline SVG icons), key pins coloured per rarity (Uncommon, Rare, Epic, Legendary, Ultra, Unknown; dashed border = unverified) with a rarity colour key under the Keys legend chip. Tapping a pin centres it and opens a collapsible info sheet over the map (name, layer, grid, rarity, verified tag, description). Escape, the close button or tapping empty map closes it.
- **Printer**: 3D printer recipes and ingredient costs, read from `data/printer-items.json`.
- **Guides**: placeholder tab. No guide content ships yet.

## Install into iCUE / Xeneon Edge

Official docs: https://docs.elgato.com/icue/widgets/ (Widget API). Details are summarized in `docs/research/icue-widget-conventions.md`.

1. Install iCUE 5.47 or later (use 5.47 to be safe) and have a XENEON EDGE connected.
2. Make sure Node and npm are installed (the CLI is fetched on demand through `npx`).
3. Build the package with `node tools/package.mjs [output-path]`. It copies only the runtime files (`index.html`, `manifest.json`, `translation.json`, `modules/`, `scripts/`, `styles/`, `resources/`, `assets/`, `data/`, `vendor/`) to a clean temp folder, runs `npx --yes icuewidget-cli validate`, then `npx --yes icuewidget-cli package`. The default output is `dist/dmz-fob.icuewidget` (about 288 KB). Do not package the repo root directly: it would include docs and screenshots.
4. Validation runs as part of that script. To check the repo root alone: `npx --yes icuewidget-cli validate .`
5. Open iCUE, go to the Widgets panel, click "+" and select the `.icuewidget` file (or double-click the file).
6. The widget now appears for supported devices. Add it to a XENEON EDGE slot and test on the real hardware, since browser preview can differ from the device.

Network access (fetch) needs matching `permissions` entries in `manifest.json`. iCUE may show an Allow/Deny dialog for undeclared hosts.

## Local preview

No official preview tool exists. Opening `index.html` by double-click (file://) does not work, because ES modules and data fetches need HTTP. Serve the widget folder with a stub for `iCUE`, `icueEvents`, `iCUE_initialized` and `device`, then resize the browser between 2560x720 and 720x2560:

```
npx serve <widget-dir>
# or
python -m http.server 8080 --directory <widget-dir>
```

## Updating data/printer-items.json

1. Edit `data/printer-items.json`. Top-level keys: `version`, `updated`, `methodology`, `sources`, `items`.
2. Add or change entries in `items`, and add any new source to the `sources` list (`id`, `title`, `url`).
3. Bump `updated` (and `version` if the shape changes).
4. Check the file still parses: `node -e "JSON.parse(require('fs').readFileSync('data/printer-items.json','utf8'))"`
5. Reload the preview, or repackage and reinstall in iCUE.

## Screenshots

Map tab at 2560x720, 1280x720 and 720x2560:

![Map 2560x720](docs/screenshots/map-2560x720.png)
![Map 1280x720](docs/screenshots/map-1280x720.png)
![Map 720x2560](docs/screenshots/map-720x2560.png)

Map tab with the info sheet open on the F5 Hospital Chemical Lockers pin:

![Map open 2560x720](docs/screenshots/map-open-2560x720.png)
![Map open 1280x720](docs/screenshots/map-open-1280x720.png)
![Map open 720x2560](docs/screenshots/map-open-720x2560.png)

Regenerate all tab/viewport shots (nine, plus three map-open) with `npx --yes -p playwright node tools/screenshots.mjs` (see `tools/screenshots.mjs`).

## Data sources and Credits

Credits:

- Icons: all map and legend icons are our own inline SVG drawings (`modules/map-icons.mjs`), not the site's art.
- DMZ map: codcentral.net, https://codcentral.net/blog/mw4-dmz-map/. Map imagery belongs to its respective owners.
- Map pins (272 in `data/map-markers.json`): positions, grid cells, names and descriptions of the 78 key pins (taken 2026-11-25) and of every other Hajin pin (taken 2026-12-03: spawns, exfils, safes, lockers, ammo caches, POIs and the rest) come from codcentral.net (same page), used at the project maintainer's decision, who is clearing it with the site owner. Key rarities and verified flags are from there too; the unverified note and the extra key detail lines are our own wording. The two gun stores sit at the positions of the Gun Store Weapons Locker key pins. X01 interior pins (3D Printer, Keycard Encoders, Hidden Stash, floor connectors) are not on the Hajin map and are left out.
- Printer recipes and item data, from the `sources` list in `data/printer-items.json`:
  - allthings.how, "MW4 DMZ where to find Electronic Sensors and High-Tenacity Fibers": https://allthings.how/mw4-dmz-where-to-find-electronic-sensors-and-high-tenacity-fibers/
  - Gamerfuzion, "MW4 DMZ 3D Printer Guide, first six recipes": https://www.gamerfuzion.com/modern-warfare-4-dmz-3d-printer-crafting-recipes-costs-resources-ingredients/
  - Gaming ProMax, "MW4 DMZ all 3D printer recipes": https://gamingpromax.com/modern-warfare-4-dmz-all-3d-printer-recipes/
  - games.gg, "How to print legendary materials in X01": https://games.gg/call-of-duty-modern-warfare-4/guides/how-to-print-legendary-materials-in-x01/
  - Destructoid, "Where to find comms modules in MW4 DMZ" (search-result summary; page returned 403 to direct fetch): https://www.destructoid.com/where-to-find-comms-modules-in-call-of-duty-modern-warfare-4-dmz/

## Disclaimer

This is an unofficial fan project. It is not affiliated with, endorsed by, or sponsored by Activision or Corsair. Call of Duty, Modern Warfare and DMZ are trademarks of Activision Publishing, Inc. Corsair, iCUE and XENEON are trademarks of Corsair Memory, Inc. All other trademarks and copyrights belong to their owners.
