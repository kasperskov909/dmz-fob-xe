---
title: "Map pins are re-imported from the source page's HTML; interior-map pins stay out"
author: Harness
date: 2026-12-03
branch: claude/map-legend-spawn-points-d78267
cost: { minutes: 5, tokens: 175441 }
id: l-8011d65c
scope: repo
status: active
src: agent
touches:
  - README.md
  - data/map-legend.json
  - data/map-markers.json
  - docs/screenshots/map-1280x720.png
  - docs/screenshots/map-2560x720.png
  - docs/screenshots/map-720x2560.png
  - docs/screenshots/map-open-1280x720.png
  - docs/screenshots/map-open-2560x720.png
  - docs/screenshots/map-open-720x2560.png
  - modules/map-icons.mjs
---

## Decided
Every Hajin pin comes from the source map page's server-rendered pin buttons (percent positions, layer, name, text). Gun stores are not a layer on the site: they use the positions of the two Gun Store Weapons Locker key pins. Pins that only exist on the X01 interior map (3D Printer, Keycard Encoder, Hidden Stash, floor connectors) are left out, so the Printer legend chip was removed.

## Tried and ruled out
Keeping the old hand-placed one-per-category pins: their positions were invented grid-cell centres.

## Watch out
Floor-tagged pins (data-floor set) belong to X01 and would land at wrong spots on the Hajin overlay. The source page is under clearance with its owner; see README credits.

In the code: data/map-markers.json, data/map-legend.json, modules/map-icons.mjs (icons for new categories).
