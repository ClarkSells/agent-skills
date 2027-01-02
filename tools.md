# Tools

Catalog of tools that fit Clark's CRE data, map, and agent builds. One line each. Starred repos reviewed 2026-12-29.

## Scraping and browsers

- [Scrapling](https://github.com/D4Vinci/Scrapling): Clark's scraping framework; HTTP and browser fetchers, adaptive selectors, spiders with pause/resume, MCP server and official agent skill.
- [api-anything](https://github.com/goodnight000/api-anything): learns the JSON requests a site's frontend makes so a scraper can call them directly instead of parsing HTML.
- [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer): records requests behind a site with no API and writes a typed client; candidate for county appraisal/clerk portals.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp): inspect network calls, console errors and performance in live Chrome; debug map consoles and spot data endpoints.
- [Crawl4AI](https://github.com/unclecode/crawl4ai): open-source crawler to clean Markdown/JSON; backup for text-heavy pages.
- [Firecrawl](https://github.com/firecrawl/firecrawl): scrape/search to Markdown, local binary available; hosted tier adds filings and court records.
- [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai): LLM extraction pipelines for one-off messy pages.
- [Obscura](https://github.com/h4ckf0r0day/obscura): lightweight Rust headless browser with CDP for JS-rendered pages.
- [agent-browser](https://github.com/vercel-labs/agent-browser): CLI browser driven by accessibility snapshots; verify scraper flows and console UIs.
- [browser-use](https://github.com/browser-use/browser-use): browser agent that writes Python against CDP; alternative to agent-browser.
- [Spider](https://github.com/spider-rs/spider): fast crawler for whole-site crawls Scrapling cannot keep up with.
- [public-apis](https://github.com/public-apis/public-apis): curated free APIs, including geocoding, government and open data.

## Data, GIS, and models

- [dbx](https://github.com/t8y2/dbx): small DB client with MCP for SQLite/DuckDB; inspect pipeline databases.
- [DuckDB](https://github.com/duckdb/duckdb-skills): official DuckDB skills for exploring CSV/Parquet/SQLite/spatial files in place.
- [QGIS MCP](https://github.com/nkarasiak/qgis-mcp): agent drives QGIS layers, processing and layouts for parcel/GIS prep.
- [Aleph](https://github.com/Belluxx/Aleph): buildings, elevation, satellite and street imagery for an area or point. Aleph's README says downloading Google imagery and Street View breaks Google's terms; terrain tiles are open.
- [TerraLab GeoAI skills](https://github.com/TerraLabAI/geoai-skills): GIS skills for CRS, spatial SQL, joins and data sourcing.
- [MapLibre agent skills](https://github.com/maplibre/maplibre-agent-skills): eval-tested MapLibre skills for tiles, PMTiles, styling and wiring.
- [manby](https://github.com/birkskyum/manby): pip-installable vector tile builder that writes PMTiles straight from GeoParquet or a DuckDB query, tippecanoe-compatible options and much faster per its README; pre-1.0, pin the version (BSD-2).
- [open-financial-data](https://github.com/naturalintell/open-financial-data): searchable catalog of ~1,478 public financial, real-estate and ownership datasets (Census permits, HUD User, FHFA, GLEIF, business registries) with resumable Python downloaders; run `./ofd show <id>` and `./ofd fetch <id> --limit 5` before a full pull; thin on Texas county data (MIT code; check each dataset's license).
- [Spreadsheet Auditor](https://github.com/petehottelet/spreadsheet-auditor): deterministic audit of Excel models for formula errors, drift and broken ranges.
- [MinerU](https://github.com/opendatalab/MinerU): PDFs, scans and Office docs to Markdown/JSON with tables; useful for recorded deeds, OM PDFs and appraisal reports.

## Agent workflow and intel

- [Agent-Reach](https://github.com/Panniantong/Agent-Reach): read/search Reddit, X, YouTube, GitHub from one CLI; possible feed for DFW market chatter.
- [Archify](https://github.com/tt-a1i/archify): plan or codebase to validated interactive HTML diagrams for specs and handoffs.
- [Obsidian skills](https://github.com/obsidianmd/obsidian-skills): edit Obsidian Markdown, Bases and Canvas; fits a markdown intel vault.
- [claude-mem](https://github.com/thedotmack/claude-mem): carries notes across coding-agent sessions on long builds.
- [agent-desktop](https://github.com/vercel-labs/agent-desktop): drive desktop apps via accessibility tree; could test the CRE Claw Electron app.
- [unfuck](https://github.com/DeadInternetStudios/unfuck): cleanup skill for agent-built repos; `/how-fucked` scores dead code, copy-paste and duplicate functions (read-only), `/unfuck` records current app behavior (browser if there's a UI), proves the replay catches planted bugs, then cleans in small steps on its own branch and drops any step that changes behavior, ending with a receipt of what nobody checked; fits older Claude Code/Codex builds like CRE Claw or the DFW consoles before adding features. Local only, lists bugs instead of fixing them; needs Node 22+ and git (MIT, found 2027-01-02).

## Product, SEO, and demos

- [Recordly](https://github.com/webadderallorg/Recordly): screen recorder with auto-zoom on clicks for demo videos.
- [awesome-claude-video-skills](https://github.com/zhuyansen/awesome-claude-video-skills): graded list of agent video tools for demo/tour videos.
- [OpenSEO](https://github.com/every-app/open-seo): open-source SEO with MCP/skills; relevant to Restaurant AI Norman sites.
- [single-file-html-qa](https://github.com/chillchill416/single-file-html-qa): copy an HTML file before an agent edit, then one Node command runs 12 pass/fail checks (protected numbers/text via protect.json, console errors, overflow at 5 widths, contrast, print text diff, dead external links); fits single-file map consoles and demo pages. Needs Node 20+ and local Chrome via playwright-core; `--static-only` runs with no deps (MIT; README mostly Chinese).
- [unslop-dashboard](https://github.com/yasirnoori/unslop-dashboard): skill that redesigns a vibecoded dashboard layer by layer while keeping every number; its look is light/white, so borrow the method for dark consoles, not the CSS (MIT).
