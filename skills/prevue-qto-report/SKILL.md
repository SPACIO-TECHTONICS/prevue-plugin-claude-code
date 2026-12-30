---
name: prevue-qto-report
description: Run geometry quantity takeoffs and health audits in Prevue, export an Excel (.xlsx) takeoff workbook, and produce a concise layer/material summary.
---

# Prevue Quantity Takeoff & Report Skill

Use the `prevuemcp` MCP server (`https://prevue.spaciotechtonics.info/mcp`) to extract surface areas, solid volumes, and object counts directly from 3D geometry.

## Workflow

1. **Inspect the active model**:
   - Call `get_active_model` first to confirm units and real layer/material names.
2. **Run takeoffs and geometry audit**:
   - Call `calculate_quantity_takeoffs` with `groupBy: "layer"` and again with `groupBy: "material"` (or `"all"`).
   - Call `audit_geometry` to detect unassigned materials, mesh counts, and potential geometry issues.
3. **Export spreadsheet**:
   - Call `export_qto_excel` (with optional `filterPattern` and `filename`) to download a two-sheet `.xlsx` file (`By Layer`, `By Material`) in the user's browser.
4. **Present summary**:
   - Report totals with exact model units, highlight the top layers/materials by area and volume, and list any audit warnings (unassigned materials or open geometry).
