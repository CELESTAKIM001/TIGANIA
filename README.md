# Baraka Mwenda 2027 — Tigania East (CONCEPT, mobile-first, Independent)

Poster-style, Kiswahili, mobile-first one-pager. Self-contained (no CDN at run time).
Fictional candidate; real IEBC Tigania East boundary + OSM roads clipped inside it.

## Highlights
- Emblem logo (BM + star, independent), "Mgombea Huru" badge, Ken-Burns hero, promo ticker.
- **Vijana band** — youth/digital focus over a connectivity photo.
- **Agano Langu** — 6 promises led by youth-digital: Kazi Mtandaoni (online jobs via
  institutions/vocations/CBE), WiFi Nafuu (cheap working wifi), Barabara & Mtandao (roads +
  network), Maji, Elimu & CBE, Afya. Custom SVG icons (no emoji).
- Interactive map (Africa→Kenya→Tigania East; 5 wards; roads overlaid inside boundary; tap a ward).
- Mashinani gallery (incl. roads + WiFi-village), Sauti za Wananchi, Jiunge.
- Sticky WhatsApp + Jiunge bar on phones. Breakpoints at 560px / 900px.

## Deploy
Drag this folder onto https://vercel.com/new (or `vercel --prod`). /assets holds d3, basemap,
data and photos — nothing loads from a CDN at run time.

## Edit
- Promises / ward pledges: `.pcard` blocks and `WARD_PLEDGES` in index.html.
- Photos: files in /assets (hero, connect, road, wifi, rally, youth, market, water, classroom, elder).
- Name / slogan / phone (0702 781 490): in the markup.

Boundaries: IEBC shapefiles. Roads: HOTOSM/OpenStreetMap (ODbL). Built by GEOPRAM Technologies.
