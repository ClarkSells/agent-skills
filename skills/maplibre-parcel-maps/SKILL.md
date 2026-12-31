---
name: maplibre-parcel-maps
description: Use when building a MapLibre map of parcels, permits or market data, choosing GeoJSON vs tiles, serving PMTiles, or debugging a blank map or dead hover.
---

# maplibre-parcel-maps

1. Size the source: GeoJSON is fine for hundreds to a few thousand features (one submarket's comps). County- or statewide parcel sets belong in vector tiles.
2. For static hosting, use PMTiles: one file on S3, R2, or GitHub Pages, read with HTTP range requests and no tile server. Keep tippecanoe or Planetiler for existing builds that already work.
3. For new builds from GeoParquet or DuckDB, try manby (`pip install manby`) before writing an intermediate export. It reads GeoParquet directly and streams a DuckDB result into PMTiles: `manby.tile(parcels, "parcels.pmtiles", layer="parcels", maximum_zoom=14)`. Name the layer so it matches the map's `source-layer`. Use the default tile format, not MapLibre Tiles, unless the map has been checked with that format.
4. Before switching an existing pipeline, build one county both ways. Compare timing and `manby stats`, confirm every parcel is present at the highest zoom, and preview with `manby serve`. The Python `manby.tile` overwrites an existing file unless `force=False`, so write to a new candidate file and replace the published one after checks pass. Pin the version; manby is pre-1.0 and its incremental builds are experimental.
5. Register the `pmtiles` protocol once before adding the source, then point the source at `pmtiles://<url>`.
6. Prefer a TileJSON `url` over hand-written `tiles` templates when the endpoint provides one.
7. Set the correct `source-layer` on every vector tile layer. A wrong name draws nothing and logs no error.
8. Insert data layers below label layers so street names stay readable.
9. For hover and click highlighting, give features stable ids (`promoteId` on the tile property) so `setFeatureState` works.
10. For low-zoom views of many points (permits, comps), consider manby `--supercluster` or `--h3` instead of dropping points silently.
11. If the map is blank and the console is clean, check CORS on the tile host, a missing glyphs URL, and zoom or scale mismatch between basemap and overlays.
12. Put popup attributes in the tiles. Fetch heavy detail (owner history, permits) from SQLite or an API on click.

Source: [MapLibre agent skills](https://github.com/maplibre/maplibre-agent-skills). Found: 2026-12-29
Source: https://github.com/birkskyum/manby (found 2026-12-31)
