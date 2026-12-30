# Public data pipeline

End-to-end path from a public source to app SQLite and map exports.

1. Find the best source form: bulk file, then official API, then page scrape.
2. Fetch and archive raw data with source URL and timestamp.
3. Parse into typed rows. Keep raw ids as text.
4. Clean and join in DuckDB (county, account id, normalized owner/LLC names).
5. Validate counts and null rates against the last run.
6. Load SQLite for the app. Export Parquet and PMTiles for maps.
7. Write a short run note: what changed, row counts, known gaps.

Source: synthesized from [Scrapling](https://github.com/D4Vinci/Scrapling), [DuckDB skills](https://github.com/duckdb/duckdb-skills), and [TerraLab GeoAI skills](https://github.com/TerraLabAI/geoai-skills). Found: 2026-12-29
