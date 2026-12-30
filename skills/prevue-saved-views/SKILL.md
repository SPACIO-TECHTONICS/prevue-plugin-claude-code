---
name: prevue-saved-views
description: List and restore saved 3D views extracted from Revit, SketchUp, Rhino, and IngeTrazo models inside Prevue Walkthrough, and attach or clear 2D images or 360° panoramas on saved views.
---

# Prevue Saved 3D Views Skill

Use the `prevuemcp` MCP server (`https://prevue.spaciotechtonics.info/mcp`) to browse saved 3D views inside Prevue Walkthrough and manage their attached 2D images or 360° panoramas.

## Workflow

1. **Inspect the active model and saved views**:
   - Call `get_active_model` first. If no model is open, show the returned project table with clickable **Open** links and wait for the user to open a model.
   - Call `list_saved_views` to retrieve each view's `index`, `id`, `name`, and attached 2D image or 360° panorama status.

2. **Restore a saved 3D view**:
   - Call `restore_saved_view` with one of `index` (0-based), `id`, or `name` (exact or substring match).
   - Prevue restores the saved camera, optional section box, layer overrides, and attached 2D image or 360° panorama inside Walkthrough mode.
   - Tell the user to check the Prevue 3D viewport (and optionally call `capture_viewport` if they want a snapshot).

3. **Attach or clear media on a saved 3D view**:
   - If the target view or Drive file is ambiguous, **ask the user** to confirm before calling `assign_media_to_saved_view`. Never guess a view assignment.
   - Call `assign_media_to_saved_view` with:
     - `viewId` or `viewName`
     - `fileId` or `fileName` (from the linked Google Drive folder)
     - `mediaType`: `"image"` (2D), `"pano"` (360°), or `"none"` to unlink
     - `yawOffset`: optional heading offset in radians for 360° panoramas
   - Prevue syncs `manifest.json` back to Drive automatically.

## Safety

- Do not invent view IDs, view names, or Drive file IDs — always read them from `list_saved_views` or `sync_panoramas_from_drive`.
- Confirm with the user before clearing (`mediaType: "none"`) or overwriting an existing attached image or panorama.
