# Baraka Mwenda 2027 — Tigania East (CONCEPT campaign site)

Responsive, interactive, **fully self-contained** (no runtime CDN). Real IEBC Tigania East
boundary + OSM roads clipped inside it; fictional candidate.

## Features
- Hero, story, 6-point agenda, testimonials, join form (demo — stores nothing).
- **Interactive map**: animated zoom Africa → Kenya → Tigania East, 5 real wards with roads
  overlaid inside the boundary; hover/tap a ward for its pledge; replay button.
- Scroll reveals, mobile nav, responsive down to phones.

## Deploy
Drag this folder onto https://vercel.com/new (or `vercel --prod`). No internet needed at
run time — d3, topojson, the Africa basemap and all data are in `/assets`.

## Finalise (optional edits)
- **Ward pledges / manifesto words**: `WARD_PLEDGES` in index.html (script) + the 6 `.pledge` cards.
- **Photos**: replace files in `/assets` (portrait, elder, rally, youth, market, water, classroom, handshake).
- **Name / slogan / contacts**: in the markup.

Boundaries from uploaded IEBC shapefiles; roads from HOTOSM/OpenStreetMap (ODbL).
Built by GEOPRAM Technologies.
