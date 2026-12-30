---
name: prevue-sun-study
description: Run a daylight and shadow study in Prevue by adjusting solar hours and dates, capturing viewport snapshots, and summarizing shadow behavior across the day.
---

# Prevue Sun & Shadow Study Skill

Use the `prevuemcp` MCP server (`https://prevue.spaciotechtonics.info/mcp`) to evaluate daylight and shadows on the active 3D model.

## Workflow

1. **Inspect the active model**:
   - Call `get_active_model` first. If no model is open, display the returned project table with clickable **Open** links and wait for the user to open a model.
2. **Prepare view style**:
   - Call `set_view_style` with `mode: "Arctic"` or `"Shaded"` and `shadows: true` so cast shadows are clear.
   - Optionally call `set_camera_view` (`view: "Isometric"` or `"Top"`) or `zoom_extents` to frame the site consistently.
3. **Sweep solar hours**:
   - Ask the user for date (`month`, `day`) and hours if not given (default: `9`, `12`, `16`).
   - For each hour:
     - Call `set_sun_position` with `{ enabled: true, hour, month, day }`.
     - Call `capture_viewport` (with `restoreCamera: true` if preserving a custom viewpoint).
4. **Summarize findings**:
   - Note which facades, courtyards, or openings receive direct sun vs. shade at each hour.
   - Remind the user to check the Prevue 3D viewport after the final sun position is applied.
