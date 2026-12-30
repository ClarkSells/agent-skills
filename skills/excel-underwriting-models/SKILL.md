---
name: excel-underwriting-models
description: Use when building, editing or checking an Excel underwriting or financial model (Prism templates, deal pro formas) with openpyxl or an agent.
---

# excel-underwriting-models

1. Follow the spec exactly: tab names, headers, and formulas as written.
2. Write live formulas. Do not paste Python-computed values, so the model recalculates when inputs change.
3. Put every assumption in its own labeled input cell and reference it (`=B5*(1+$B$6)`). Do not bury a growth rate inside a formula.
4. Color code: blue font for inputs, black for formulas, green for cross-sheet links; yellow fill for key assumptions.
5. Formats: currency with units in the header, negatives in parentheses, zeros as dashes, percentages stored as fractions with `0.0%`, multiples as `0.0x`, years as text.
6. Keep formulas consistent across every projection column. A single edited cell mid-row is the usual silent error. Guard divisions that can be zero.
7. Drive Low/Base/High scenarios from one selector cell with `INDEX`/`CHOOSE` instead of duplicating columns.
8. Recalculate with LibreOffice headless after writing, then scan for `#REF!`, `#DIV/0!`, `#VALUE!`, and `#N/A`.
9. Audit before delivery: formula drift across rows, `SUM` ranges that miss a row or include a total, hardcoded plugs, totals that do not cross-foot, numbers stored as text.
10. When editing an existing workbook, find input cells by their formatting, write only there, and leave existing formulas and conventions alone.
11. Document each hardcoded number with a source note, or say it came from the user.

Source: [Anthropic xlsx skill](https://github.com/anthropics/skills/tree/main/skills/xlsx), [Spreadsheet Auditor](https://github.com/petehottelet/spreadsheet-auditor). Found: 2026-12-29
