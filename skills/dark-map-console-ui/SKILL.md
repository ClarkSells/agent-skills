---
name: dark-map-console-ui
description: Use when building or polishing a dark-themed map console, dashboard or data UI, or when a screen looks generic or AI-generated.
---

# dark-map-console-ui

1. Write one line on who reads the console (broker, analyst) and the decision they make on it before styling.
2. Lock one visual direction: dark neutral base, one accent for selection and highlights, a restrained palette for choropleths.
3. Strip common AI tells: purple-blue gradients, glow, emoji labels, cards nested in cards, gray text on colored panels, an icon tile above every heading, Inter as the only typeface.
4. Fix hierarchy first (what is largest, what stays quiet), then spacing on one scale, then type sizes, then color.
5. Give map labels a halo that separates them from the background. On satellite imagery the halo must contrast every surface; on a flat dark basemap it can match the base.
6. When injecting parcels or points into a basemap, keep data layers below labels. Check parcel-outline contrast on both dark and imagery basemaps.
7. In dense tables and filters, right-align numbers, use tabular figures, put units in headers, and make the selected row obvious.
8. Review by screenshotting desktop and narrow widths, ranking problems from blocking to polish, fixing the top ones, then screenshotting again.
9. Before calling it done, check keyboard focus, contrast ratios, and empty, loading, and error states.

Source: [impeccable](https://github.com/pbakaus/impeccable), [unslop](https://github.com/heydamir/unslop), [MapLibre agent skills](https://github.com/maplibre/maplibre-agent-skills). Found: 2026-12-29
