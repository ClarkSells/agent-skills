---
name: parcel-spatial-joins
description: Use when joining points to parcels, finding nearby comps, buffering around a site, or computing parcel areas/distances in Python or SQL.
---

# parcel-spatial-joins

1. Inspect every input first: CRS, geometry type, feature count, extent, and invalid geometries.
2. Reproject to one projected CRS in meters before buffering or measuring.
3. Repair invalid geometries before overlays or joins.
4. Choose the predicate on purpose: `intersects` includes boundary touches; `contains`/`within` exclude them.
5. In SQL, filter with index-friendly predicates (`ST_Intersects`, `ST_DWithin`), not distance comparisons in `WHERE`.
6. After a join, compare row counts and list unmatched rows. Dropped parcels usually mean a CRS or key mismatch.
7. Recompute one result another way (county recorded area vs computed area) as a sanity check.
8. Record source, download date, and license next to each spatial dataset.

Source: [TerraLab GeoAI skills](https://github.com/TerraLabAI/geoai-skills). Found: 2026-12-29
