---
name: scrapling-public-data
description: Use when building or fixing a Python scraper for public data (county appraisal/clerk sites, Texas Comptroller, Socrata portals, license files) with Scrapling.
---

# scrapling-public-data

1. Prefer a bulk download or official API over HTML. Comptroller and appraisal districts publish files; Socrata portals expose SODA JSON at `/resource/<id>.json` with `$limit` and `$offset`.
2. Use Scrapling's HTTP fetcher for server-rendered pages. Switch to a browser fetcher only when JavaScript or a background request loads the data.
3. Read the site terms and robots rules. Reuse one session, keep rates polite, and retry with backoff.
4. Parse with CSS or XPath selectors on stable attributes (ids, `data-*`, labels). Avoid positional indexes.
5. Enable Scrapling adaptive element tracking on sites whose markup drifts. Save one sample page per source so a break can be reproduced offline.
6. For multi-page crawls, use a Scrapling spider with pause/resume so a long county run survives a crash.
7. Store raw responses, or their hash and fetch time, next to parsed rows in SQLite so each record traces to its source.
8. After each run, compare row counts to the previous run, check null rates and duplicate keys, and fail loudly on a large drop instead of writing partial data.
9. Keep secrets and cookies out of the repo. Log URLs without tokens.

Source: [Scrapling](https://github.com/D4Vinci/Scrapling), [Scrapling agent skill](https://scrapling.readthedocs.io/en/latest/ai/agent-skill.html). Found: 2026-12-29
