# Dungeon Room Painter — Free 16x16 Pixel Dungeon Tileset Tool

Paint a dungeon room in your browser with free 16×16 pixel-art tiles — seamless floors, autotile walls, a door, stairs, carpet and torch — then export a PNG. No sign-up, nothing uploaded.

![Dungeon Room Painter](social-preview.png)

**Play it:** https://mateoe123.github.io/dungeon-room-painter/ *(live once GitHub Pages is enabled on this repo)*

## How it works

- Pick a tile, click or drag to paint. Right-click erases.
- The **Wall** brush auto-picks the correct autotile rim from its neighbours (16-mask autotile set).
- **Torch** paints as an overlay on the floor beneath it.
- Export at 1× (320×224), 2× (640×448) or 4× (1280×896), nearest-neighbour, no grid lines.

## Get the tiles

The painter uses the free lite set — short but good: 24 tiles, one full room, full paid quality.

- **Free:** [Free Dungeon Tileset Lite — 24 Tiles, 1 Room](https://mateoe12.itch.io/free-dungeon-tileset-lite) — commercial use included
- **Full pack:** [Dungeon Tileset Vol. 1 — 72 Tiles, 16x16 Autotile Walls](https://mateoe12.itch.io/dungeon-tileset-vol-1) — lava, water, bridges, pillars, secret walls, decor; Godot + Tiled ready
- **Sale:** [End-of-Year Sale — 75% off pixel packs](https://itch.io/s/237416/end-of-year-sale-75-off-pixel-art-packs) (Dec 17, 2026 – Jan 5, 2027: packs $2, Dungeon $1.75, tileset $1.99)
- **Custom work:** [Custom pixel art props for your game on Fiverr](https://www.fiverr.com/mateoe1/create-5-custom-pixel-art-props-for-your-game)

## Licence

Tool code (`index.html`): MIT — see `LICENSE`.

Tile art (`tiles/`, `sample-room.png`, `social-preview.png`): original procedural pixel art, no generative AI. Commercial and non-commercial game use allowed, modify freely, do not resell or redistribute the pack itself as assets. Not CC0. Full terms in `TILES-LICENSE.txt`.

## GitHub Pages setup (owner, one time)

1. Push this folder as repo `dungeon-room-painter` under MateoE123.
2. Settings → Pages → Deploy from branch `main`, folder `/ (root)`.
3. Settings → General → Social preview: upload `social-preview.png` (1280×640).
4. Add topics from `TOPICS.txt` (max 20).
5. Optional: verify in Google Search Console with the existing Google account and submit `sitemap.xml`.
