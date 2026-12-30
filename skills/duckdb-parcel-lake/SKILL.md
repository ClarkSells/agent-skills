---
name: duckdb-parcel-lake
description: Use when working with large public-data files (statewide parcel CSVs, Comptroller bulk files, GeoParquet, many county exports) or querying SQLite/Parquet analytically.
---

# duckdb-parcel-lake

1. Explore and transform large files in DuckDB. Keep SQLite as the app database the consoles read.
2. Query files in place (`SELECT ... FROM 'file.csv'`, `read_parquet`, `sqlite_scan('db.sqlite','table')`) before loading anything.
3. Profile first: `DESCRIBE`, `SUMMARIZE`, row counts, null counts, and distinct keys per source file.
4. Read messy county CSVs with explicit column types. Use `all_varchar=true` when ids have leading zeros.
5. Load the spatial extension for geometry work. Store lake geometry as GeoParquet; export simplified GeoJSON or tiles for the map.
6. Measure areas and distances in a projected CRS (Texas: EPSG:3083 statewide, or the local State Plane zone). Do not measure in degrees.
7. Write cleaned outputs as Parquet partitioned by county so a refresh replaces one county at a time.
8. Keep each transform as a SQL file in the repo so a coding agent can rerun it and diff row counts.
9. Load final tables into SQLite with indexes on lookup keys (account id, county, owner name).

Source: [DuckDB skills](https://github.com/duckdb/duckdb-skills), [TerraLab GeoAI skills](https://github.com/TerraLabAI/geoai-skills). Found: 2026-12-29
