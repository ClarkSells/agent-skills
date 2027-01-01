---
name: dark-map-console-ui
description: Use when building, redesigning or polishing a dark-themed map console, dashboard or data UI, or when a screen looks generic or AI-generated.
---

# dark-map-console-ui

1. Write one line on who reads the console (broker, analyst) and the decision they make on it before styling.
2. Before touching a redesign, inventory the data on screen: every label, number, date, status, filter, action and chart. That list is the contract; the new screen must show all of it with identical values (prices, cap rates, SF, parcel IDs, owner names). Never invent metrics or fill empty slots; drop the slot and say so. Keep handlers, routes, form fields and test ids.
3. Lock one visual direction: dark neutral base, one accent for selection and highlights, a restrained palette for choropleths.
4. Strip common AI tells: purple-blue gradients, glow, emoji labels, cards nested in cards, gray text on colored panels, an icon tile above every heading, Inter as the only typeface, equal-weight buttons everywhere.
5. Fix one layer at a time, in order: hierarchy (what is largest, what stays quiet), spacing on one scale (e.g. 4/8/12/16/24/32), icons (one set, one stroke), type sizes (key figures much larger than their labels), then color. Color cannot save bad spacing.
6. Give map labels a halo that separates them from the background. On satellite imagery the halo must contrast every surface; on a flat dark basemap it can match the base.
7. When injecting parcels or points into a basemap, keep data layers below labels. Check parcel-outline contrast on both dark and imagery basemaps.
8. In dense tables and filters, right-align numbers, use tabular figures, put units in headers, and make the selected row obvious. Use the smallest chart that answers the question, drawn only from real data.
9. Before/after check on every agent edit: copy the file first (console.before.html), then verify (a) every protected number/label from step 2 still appears, (b) no console errors or failed requests, (c) no horizontal overflow at 1440, 1280, 1024, 768 and 390 px widths, (d) text contrast at least 4.5:1 (3:1 for large text). For single-file HTML consoles, single-file-html-qa runs all of this in one command with a protect.json list.
10. Review by screenshotting desktop and narrow widths, ranking problems from blocking to polish, fixing the top ones, then screenshotting again. Check keyboard focus and empty, loading and error states before calling it done.

Source: [impeccable](https://github.com/pbakaus/impeccable), [unslop](https://github.com/heydamir/unslop), [MapLibre agent skills](https://github.com/maplibre/maplibre-agent-skills). Found: 2026-12-29. Upgraded 2027-01-01 with the inventory-first contract and layer order from [unslop-dashboard](https://github.com/yasirnoori/unslop-dashboard) and the before/after regression check from [single-file-html-qa](https://github.com/chillchill416/single-file-html-qa).
