---
name: prevue-panorama-drive
description: Export 360° equirectangular panoramas from Prevue, create or reuse a panos folder in the user's authenticated cloud drive (Google Drive now; extensible to other drives), upload panoramas with manifest.json, and verify them in Prevue Walkthrough.
---

# Prevue Panorama Export & Drive Folder Skill

Use the `prevuemcp` MCP server (`https://prevue.spaciotechtonics.info/mcp`) to export 360° room panoramas from Prevue and organize them inside a `panos` folder in the user's authenticated cloud drive.

## Supported Drive Providers

- **Active now**: `gdrive` (Google Drive, using `drive.file` scope).
- **Planned interface**: `zoho`, `onedrive`, `sharepoint`, `dropbox`. If the user requests a provider other than `gdrive`, explain that only `gdrive` is currently implemented and ask whether to proceed with Google Drive.
- **Same Drive & Same Email Rule**: Panoramas may **only** be saved to the **same cloud drive provider** and the **same authenticated email** as the parent project. If the Drive account or provider differs from the parent project, Prevue blocks folder creation and upload and reports the mismatch.

## Workflow

0. **Ask where the user wants to upload panoramas first**:
   - Before uploading user-provided panorama files, ask in plain language (do **not** mention technical details such as staging URLs, bandwidth, buckets, or endpoints):
     - *"Would you like to upload your panoramas directly in Prevue or here in chat? Uploading in Prevue is faster."*
   - Proceed according to the user's choice. If they choose chat, keep batches to **10 panoramas at a time**.

1. **Inspect the active model and rooms**:
   - Call `get_active_model` first. If no model is open, display the returned project table with clickable **Open** links and wait for the user to open a model.
   - Call `list_rooms` to confirm the model has room nodes and to get exact room IDs, names, numbers, and levels.

2. **Ensure the `panos` folder exists in Drive**:
   - Call `ensure_panos_drive_folder` with:
     - `provider`: `"gdrive"`
     - `folderName`: optional custom name (defaults to `"<ProjectName> - panos"` or `"panos"`)
     - `parentFolderId`: optional parent folder ID
   - Report the returned `folderUrl` and whether the folder was created or reused.

3. **Export and upload 360° panorama(s)**:
   - For a single room: call `export_panorama` with `scope: "single"`, `nodeId`, `resolution` (`"4K"` default or `"8K"`), `format` (`"jpg"` default or `"png"`), `uploadToDrive: true`, and `provider: "gdrive"`.
   - For all rooms + `manifest.json`: call `export_panorama` with `scope: "all"`, `resolution: "4K"`, `format: "jpg"`, `uploadToDrive: true`, and `provider: "gdrive"`.
   - Set `download: true` only if the user also wants a local browser download.

4. **Sync, correlate, and verify in Walkthrough**:
   - Call `sync_panoramas_from_drive` to match uploaded images and `manifest.json` back to room nodes.
   - Check the returned `matched`, `unmatchedFiles`, and `roomsWithoutPanorama`.
   - **If any panorama is unmatched or ambiguous** (or missing a `nodeId` before upload), **ask the user** which room or location it belongs to before assigning it or updating `manifest.json`. Never guess a room location. Once the user confirms, call `assign_panorama_to_room` with `{ fileId, fileName, nodeId }`.
   - Optionally call `control_walkthrough` with `action: "enter"`, `mode: "360"`, and `nodeId` so the user can inspect the result directly in Prevue.

## Safety & Guardrails

- **Max 10 panoramas per batch**: Warn the user and split uploads into batches of **at most 10 panoramas** per `upload_panorama_to_drive` call to avoid timeouts and browser memory pressure.
- **External 4K+ panoramas**: Never send 4K+ image bytes as base64 in MCP tool JSON. Stage each file with `POST https://prevue.spaciotechtonics.info/mcp/pano-stage` (authenticated with Bearer token), pass `{ filename, sourceUrl, stagingPath }` to `upload_panorama_to_drive`, and confirm the staged copy is deleted immediately after upload.
- Confirm with the user before running a **bulk `8K` export** (`scope: "all"`, `resolution: "8K"`) because it can take longer and upload large files.
- Never claim a file was uploaded unless `export_panorama` or `upload_panorama_to_drive` returns `uploadedFiles` with file IDs or links.
- Remind the user to check the Prevue 3D viewport after switching into Walkthrough / 360° mode.
