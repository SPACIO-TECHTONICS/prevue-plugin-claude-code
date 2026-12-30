---
name: prevue-clash-to-issues
description: Run geometric clash and clearance checks in Prevue, capture framed viewpoints of conflicts, and log punch-list issues after user confirmation.
---

# Prevue Clash-to-Issues Skill

Use the `prevuemcp` MCP server (`https://prevue.spaciotechtonics.info/mcp`) to detect clashes between discipline layers and convert confirmed conflicts into tracked review issues.

## Workflow

1. **Inspect real layer names**:
   - Call `get_active_model` first so layer regex patterns match real layers in the open model.
2. **Run clash and clearance checks**:
   - Call `detect_geometric_clashes` with exact `sourceLayerPattern`, `targetLayerPattern`, and optional `tolerance` (in meters).
   - Optionally call `check_minimum_clearance` for headroom or MEP-to-structure checks.
3. **Inspect top conflicts visually**:
   - For each key clash coordinate, call `focus_element` (or `capture_viewport` with `cameraPosition`/`target`) to frame the conflict.
   - Present a concise table of clashes (location, layers, severity/clearance).
4. **Log issues (only after user confirmation)**:
   - Ask the user which clashes to log as issues.
   - Call `create_issue` with `title`, `description`, exact `x`, `y`, `z`, and `focusCamera: true`.
   - Remind the user they can export all issues with `export_markup_bcf` or `export_markup_pdf`.
