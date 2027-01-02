# Changelog

## 2027-01-02

Daily scout.

Added to tools.md:
- unfuck

Cut: game/3D/animation and video skills, a multi-angle code-review skill (Claude Code ships /code-review; spec-and-fresh-review covers it), a value-tracing playbook (one-task benchmark), UI microcopy skill, remote-sensing GIS skill (parcel-spatial-joins and TerraLab cover the parts that matter), OpenStreet3D street LiDAR (not CRE-relevant yet), another from-scratch headless browser (overlaps Scrapling), cross-harness memory MCPs (claude-mem listed).

## 2027-01-01

Daily scout.

Upgraded:
- `skills/dark-map-console-ui/SKILL.md`: inventory the on-screen data before a redesign and treat it as a contract, fix layers in a fixed order, and run a before/after regression check (protected numbers, console errors, overflow, contrast) on every agent edit.

Added to tools.md:
- single-file-html-qa
- unslop-dashboard

Cut: game/3D/video skills, memory MCPs (claude-mem already listed), marketing skill packs, new browser agents (overlap Scrapling/agent-browser), prompt-injection scanners, AI resource directories.

## 2026-12-31

Daily scout.

Upgraded:
- `skills/maplibre-parcel-maps/SKILL.md`: manby path for building PMTiles straight from GeoParquet/DuckDB, with a side-by-side check before swapping a working tippecanoe build.

Added to tools.md:
- manby
- open-financial-data

Cut: new headless browsers/scrapers (overlap Scrapling), new GIS/map consoles (overlap QGIS/DuckDB tools), small spreadsheet linters (overlap Spreadsheet Auditor), heavy orchestration frameworks, incremental Claude Code/Codex/Cursor changelog items.

## 2026-12-29

Seeded the repo from the first research pass.

Added:
- `skills/start-here/SKILL.md` (entry skill)
- `skills/scrapling-public-data/SKILL.md`
- `skills/dark-map-console-ui/SKILL.md` (impeccable + unslop + MapLibre cartography)
- `skills/maplibre-parcel-maps/SKILL.md`
- `skills/duckdb-parcel-lake/SKILL.md`
- `skills/excel-underwriting-models/SKILL.md`
- `skills/parcel-spatial-joins/SKILL.md` (kept short: joins, buffers, and predicates are not covered by the MapLibre or DuckDB skills)
- `workflows/spec-and-fresh-review.md`
- `workflows/public-data-pipeline.md`
- `tools.md`
- `README.md`

Reviewed 38 public GitHub stars for @ClarkSells (private stars were not visible): 3 skill, 1 workflow, 22 tool, 12 skip.
