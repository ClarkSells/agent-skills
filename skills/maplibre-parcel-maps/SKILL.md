---
name: maplibre-parcel-maps
description: Use when building a MapLibre map of parcels, permits or market data, choosing GeoJSON vs tiles, serving PMTiles, or debugging a blank map or dead hover.
---

# maplibre-parcel-maps

1. Size the source: GeoJSON is fine for hundreds to a few thousand features (one submarket's comps). County- or statewide parcel sets belong in vector tiles.
2. For static hosting, use PMTiles: one file on S3, R2, or GitHub Pages, read with HTTP range requests and no tile server. Build with tippecanoe or Planetiler from GeoJSON or GeoParquet.
3. Register the `pmtiles` protocol once before adding the source, then point the source at `pmtiles://<url>`.
4. Prefer a TileJSON `url` over hand-written `tiles` templates when the endpoint provides one.
5. Set the correct `source-layer` on every vector tile layer. A wrong name draws nothing and logs no error.
6. Insert data layers below label layers so street names stay readable.
7. For hover and click highlighting, give features stable ids (`promoteId` on the tile property) so `setFeatureState` works.
8. If the map is blank and the console is clean, check CORS on the tile host, a missing glyphs URL, and zoom or scale mismatch between basemap and overlays.
9. Put popup attributes in the tiles. Fetch heavy detail (owner history, permits) from SQLite or an API on click.

Source: [MapLibre agent skills](https://github.com/maplibre/maplibre-agent-skills). Found: 2026-12-29
