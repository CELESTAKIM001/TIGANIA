# Baraka Mwenda 2027 — Tigania East (CONCEPT, mobile-first)

Poster-style, Kiswahili, **mobile-first** campaign one-pager. Fully self-contained (no CDN at
run time). Fictional candidate; real IEBC Tigania East boundary + OSM roads clipped inside it.

## Highlights
- Full-bleed hero (his face), big name, slogan, sticky WhatsApp + Jiunge bar on phones.
- **Agano Langu** — 6 plain-language promises (Kazi, Maji, Barabara, Karo, Afya, Soko).
- **Interactive map** — zoom Africa→Kenya→Tigania East; 5 wards with roads overlaid inside the
  boundary; tap a ward for its pledge; auto highlight cycle; Rudia (replay).
- Story, Mashinani (photos), Sauti za Wananchi, Jiunge.

## Deploy
Drag this folder onto https://vercel.com/new (or `vercel --prod`). Everything (d3, basemap,
data, photos) is in /assets.

## Edit
- Promises / ward pledges: the `.pcard` blocks and `WARD_PLEDGES` in index.html.
- Photos: replace files in /assets (hero, elder, rally, youth, market, water, classroom).
- Name / slogan / phone (0702 781 490): in the markup.

Boundaries: IEBC shapefiles. Roads: HOTOSM/OpenStreetMap (ODbL). Built by GEOPRAM Technologies.
