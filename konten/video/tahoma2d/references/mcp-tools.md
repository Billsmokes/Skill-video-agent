# opentoonz-mcp tools (23, measured 2026-11-17 from the installed package)

Vendored patched copy: `~/workspace/opentoonz-mcp-tahoma/src/opentoonz_mcp/server.py`.
One-line descriptions are the tools' own docstrings (first line).

| Tool | What it does |
| --- | --- |
| `opentoonz_health` | Quick availability check for the runtime, tcomposer, and ffmpeg. |
| `opentoonz_doctor` | Full diagnostic: resolved paths, versions, and prepared state. (`runtime: None` on Tahoma2D — cosmetic, see SKILL.md.) |
| `opentoonz_create_workspace` | Create a self-contained workspace folder (idempotent). |
| `opentoonz_list_workspaces` | List workspaces with their scenes and rendered videos. |
| `opentoonz_clean` | Delete a workspace's generated files to reclaim disk space. |
| `opentoonz_delete_workspace` | Delete a whole workspace, including its scenes and renders. |
| `opentoonz_scene_new` | Create (or overwrite) an empty scene, optionally setting its resolution. |
| `opentoonz_set_scene_settings` | Change a scene's camera resolution and/or frame rate (e.g. 1080p -> 720p). |
| `opentoonz_import_images_as_level` | Import an ordered image sequence as a raster level and place it on the xsheet. |
| `opentoonz_extract_frames` | Extract a video's frames into `drawings/<level_name>.%04d.png`, as a level. |
| `opentoonz_scene_info` | Report a scene's frame/column counts, its levels, and its cell map. |
| `opentoonz_set_cells` | Place/replace cells on a scene's xsheet. |
| `opentoonz_exposure` | Time a level's drawings on the xsheet by holding each one for N frames. |
| `opentoonz_camera_move` | Move the scene's camera over the shot — pan, zoom, and rotate. |
| `opentoonz_draw_frame` | Draw one RGBA frame with PIL primitives and save it as a level drawing. |
| `opentoonz_draw_frames` | Draw a whole sequence of frames, one op-list per frame. |
| `opentoonz_tween_frames` | Tween one drawing from a start pose to an end pose, saving the sequence. |
| `opentoonz_render_frame` | Render a single frame to a PNG — the agent's 'look' at the result. |
| `opentoonz_render` | Render a scene to PNG frames under `<workspace>/render/` with tcomposer. |
| `opentoonz_render_video` | Render a scene and mux the frames into an MP4 with ffmpeg. |
| `opentoonz_render_gif` | Render a scene to a looping GIF — the shareable form of a short move. |
| `opentoonz_render_batch` | Render several scenes in one call, reporting each scene's own result. |
| `opentoonz_run_script` | Run arbitrary OpenToonz JavaScript headlessly (the full-power escape hatch). |

## Draw ops (`opentoonz_draw_frame` / `draw_frames`)

Ops are `{op, ...}` dicts; wrong keys are rejected with a message naming
the allowed keys. Verified schemas (from `draw.py`):

- `rect`: `xy=[x0,y0,x1,y1]`, `fill`, `outline`, `width`
- `ellipse`: `box=[x0,y0,x1,y1]`, `fill`, `outline`, `width` (**`box`, not `xy`**)
- `line`: `xy=[x0,y0,x1,y1]`, `fill`, `width`
- `polygon`: `points=[[x,y],...]`, `fill`, `outline`, `width`
- `star`: `box`, `points`, `inner`, `rotation`, `fill`, `outline`, `width`
- `arc`: `box`, `start`, `end`, `style`, `fill`, `outline`, `width`
- `text`: `xy=[x,y]`, `text`, `fill`, `size`, `anchor` (e.g. `mm` = middle-middle)
- `image`: composites an existing PNG (`path` + placement keys)

Draw at the scene's size for full-frame output (levels composite 1:1,
centred). Default draw size is the scene size when a scene exists.
