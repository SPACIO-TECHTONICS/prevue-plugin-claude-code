---
name: prevue-room-setup
description: Audit room tags, levels, and naming in Prevue before exporting or matching 360° panoramas, so PanoramaRoomMatcher achieves clean automatic matches.
---

# Prevue Room Setup & Naming QA Skill

Use the `prevuemcp` MCP server (`https://prevue.spaciotechtonics.info/mcp`) to inspect room tags and prepare a project for 360° panorama export or Drive matching.

## Workflow

1. **Inspect model and rooms**:
   - Call `get_active_model` first (to get exact storeys/levels and units).
   - Call `list_rooms` to retrieve all room names, numbers, areas, and levels.
2. **Check naming readiness**:
   - Flag rooms missing a `level`, `number`, or unique `name`.
   - Flag duplicate room names on the same level (these reduce automatic matching accuracy in `PanoramaRoomMatcher`).
   - Recommend deterministic panorama filenames using: `{Level}_{RoomNumber}_{RoomName}_4K_360.jpg` (e.g., `GF_101_Living-Room_4K_360.jpg`, `L1_201_Master-Bedroom_4K_360.jpg`).
3. **Hand off to panorama export or Drive sync**:
   - Once naming is verified, proceed with the `prevue-panorama-drive` skill (`ensure_panos_drive_folder`, `export_panorama`, or `upload_panorama_to_drive`).
