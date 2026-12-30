---
name: prevue-sheet-qa
description: Review 2D Revit sheets in Prevue alongside 3D storey slices and section cuts to verify sheet consistency and capture QA snapshots.
---

# Prevue 2D Sheet QA Skill

Use the `prevuemcp` MCP server (`https://prevue.spaciotechtonics.info/mcp`) to inspect 2D Revit sheets and cross-check them against the 3D model.

## Workflow

1. **Inspect active model & sheets**:
   - Call `get_active_model` first.
   - Call `toggle_sheets_mode` with `enabled: false` (or omit `enabled`) to list available sheets with their indices and names.
2. **Open and capture target sheet**:
   - Call `toggle_sheets_mode` with `enabled: true` and `sheetIndex` to open the requested 2D sheet.
   - Call `capture_viewport` to save a snapshot of the sheet view.
3. **Cross-check in 3D**:
   - Exit 2D sheets mode (`toggle_sheets_mode` with `enabled: false`).
   - Slice the matching building storey using `set_clipping_plane` (`storeyName`) or isolate it using `filter_by_storey`.
   - Set `set_camera_view` to `view: "Top"` and `projection: "Parallel"`, then call `capture_viewport`.
4. **Report discrepancies**:
   - Summarize differences between the 2D sheet and 3D slice, and ask the user before logging any `create_issue` items.
