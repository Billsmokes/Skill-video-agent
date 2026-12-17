---
name: tahoma2d
description: Run Tahoma2D 1.6.3 headlessly on this VM for 2D animation — the runnable fork of OpenToonz (ex-Studio Ghibli 2D animation software) — build scenes with the Toonz scripting API, render frames with tcomposer, and mux video with ffmpeg, driven through the opentoonz-mcp toolset (MCP, 23 tools). Use when making a hand-drawn 2D animation, a Toonz scene, a frame-by-frame clip, or a vector/raster level render. Also for "animasi 2D", "Tahoma2D", "OpenToonz", "OpenToonz script", "tcomposer render". GUI work goes under Xvfb; the agent path is script + tcomposer, never blind GUI clicking.
license: BSD-3-Clause
---

# Tahoma2D — 2D animation, headless, on this VM

> **Installed 2026-11-17 (audit: CLEAN) — Tahoma2D v1.6.3, pinned.**
> Release tarball `Tahoma2D-linux-gcc.tar.gz` (498,184,612 bytes), sha256
> `fbedacc614207b96048d7140ca0aef08f5448b2ee894aeb2aeca0c0ea290280e`
> (verified against the GitHub release API). Extracted to
> `~/workspace/tahoma2d/Tahoma2D/` (1.1 GB). Upstream: `tahoma2d/tahoma2d`
> (692 stars, Modified BSD License, v1.6.3 released 1 Sep 2026).
> Audit: license file `LICENSE.txt` in the repo is Modified BSD (free for
> business/personal use); the release tarball contains only the application,
> its bundled ffmpeg + rhubarb binaries, and the `tahomastuff/` template —
> no install scripts, no network calls, no credential reads. No account,
> no API key, no GPU needed. CPU-only, headless via Xvfb (see quirks).
>
> **Merged 2026-12-06:** the standalone `opentoonz` documentation skill
> was folded into this skill (konsolidasi skill, audit
> `~/workspace/custom-skills-audit-2026-12-06.md` §3.1 V3). Everything
> OpenToonz — the trigger, the upstream facts, the shared concepts and
> the scripting API — now lives here: see "OpenToonz (upstream)" below
> and `references/opentoonz-upstream.md`.

## OpenToonz (upstream)

Tahoma2D is a fork of **OpenToonz**, the full-featured 2D animation
software published by DWANGO, based on Toonz Studio Ghibli Version —
originally developed in Italy by Digital Video, Inc., customised by
Studio Ghibli over many years of production. Professional cel-animation
tool: xsheet/timeline, vector + raster levels, camera (pegbar) moves, FX
schematic, palette/styles, tcomposer headless renderer, and a JavaScript
scripting engine (`.toonzscript`, QScriptEngine ES5).

- **Upstream:** `opentoonz/opentoonz` — 8,272 stars, 951 forks, 5,347
  commits, created 2016-03-18, default branch `master`, Modified BSD.
  Latest stable **v1.8.0, 19 June 2026** (verified 2026-11-17 via the
  GitHub releases API).
- **OpenToonz itself has NO runnable Linux binary on this VM — by
  design, not by omission.** v1.8.0 ships only `OpenToonz.pkg` (macOS,
  110 MB) and `OpenToonzSetup.exe` (Windows, 60 MB); no Linux asset, no
  official AppImage, Flathub needs Flatpak (not installed), the Morevna
  AppImage is 1.4.0 (2020, stale), the Snap is May 2021 (stale), and
  building from source needs Qt 5.15 dev + OpenCV + Boost. If a real
  OpenToonz binary is ever needed, the honest routes are: build from
  source, or run the Windows/macOS release on a machine that has one.
  Full reasoning preserved in `references/opentoonz-upstream.md`.
- **The scripting API surface of Tahoma2D 1.6.3 is identical to
  OpenToonz 1.8.0** for everything the probe covers (verified
  2026-11-17, see `references/api-surface-tahoma2d.md`). **All
  OpenToonz scripting/render knowledge applies unchanged to Tahoma2D**
  — the only differences are the binary name (`Tahoma2D` vs
  `OpenToonz`) and the root flag (`-TAHOMA2DROOT` vs `-TOONZROOT`).
- **When to use which:** this skill covers both. Use the OpenToonz
  documentation (`references/opentoonz-upstream.md`) when the task is
  about OpenToonz itself — its history, its docs, reading a
  `.tnz`/`.toonzscript` that came from OpenToonz, or explaining the
  OpenToonz↔Tahoma2D relationship. Use the rest of this skill for any
  actual building, rendering, or MCP work on this VM.

## Layout (this install)

- App: `~/workspace/tahoma2d/Tahoma2D-linux-gcc.tar.gz` (kept for reinstall)
- Extracted: `~/workspace/tahoma2d/Tahoma2D/` — `Tahoma2D.AppImage`,
  `tahomastuff/` (the TOONZROOT template), `ffmpeg/`, `rhubarb/`
- Binaries (extracted AppImage): `~/workspace/tahoma2d/Tahoma2D/squashfs-root/usr/bin/`
  `Tahoma2D` (main binary), `tahoma2d` (launcher script), `tcomposer`
  (headless renderer), `tcleanup`, `tconverter`, `tfarmcontroller`, `tfarmserver`
- Xvfb wrappers: `~/workspace/tahoma2d/bin/tahoma2d-xvfb.sh`,
  `~/workspace/tahoma2d/bin/tcomposer-xvfb.sh`
- MCP (patched vendored copy): `~/workspace/opentoonz-mcp-tahoma/`
  (source + scripts + `e2e_smoke.py`); upstream audit copy:
  `~/workspace/opentoonz-mcp-upstream/` (do not edit — the audit source)
- MCP venv: `~/workspace/opentoonz-mcp-venv/` (Python 3.12,
  `fastmcp`, `pillow`, `pydantic` — installed from the patched copy)
- MCP data home: `~/workspace/opentoonz-mcp-data/` (stuff, isolated HOME,
  workspaces). Workspaces live under `<data-home>/workspaces/<name>/`
  with `drawings/`, `render/`, `scripts/` subdirs.
- Proof: `~/workspace/imagine_media/tahoma2d-smoke-frame2.png` (540x960
  frame, orange ball on cream) + `~/workspace/imagine_media/tahoma2d-smoke.mp4`
  (h264 540x960, 3 frames @ 24fps). Probe log: `/tmp/tahoma-probe.log`
  (also summarised in `references/api-surface-tahoma2d.md`).

## VM quirks — read first, they will bite you

- **`apt-get install -y libopengl0` is required** (tcomposer fails to load
  with `libOpenGL.so.0: cannot open shared object file` without it).
  APT packages do NOT survive a VM replacement — reinstall it first if a
  run fails on a missing `.so`. (`libgl1`/`libegl1` were already present.)
- **No offscreen Qt plugin is bundled** (only wayland + xcb platform
  plugins ship in the AppImage). `QT_QPA_PLATFORM=offscreen` does NOT
  work. **Both binaries must run under `xvfb-run -a`** — use the wrapper
  scripts in `~/workspace/tahoma2d/bin/`, never the raw binaries.
- **The root flag is `-TAHOMA2DROOT`, NOT `-TOONZROOT`.** tcomposer and
  the main binary both reject `-TOONZROOT` with
  `Usage error: unknown qualifier '-TOONZROOT'`. The MCP was patched
  for this (2 lines, see below) — if you call the binaries directly,
  use `-TAHOMA2DROOT <stuff-dir>`.
- **Script mode works, and success is a marker, not an exit code.**
  `Tahoma2D -TAHOMA2DROOT <stuff> script.toonzscript` executes the
  `.toonzscript` (QScriptEngine ES5 JavaScript) and exits by itself
  (about 6 s for a trivial script). It exits `1` even on success —
  print a sentinel like `__OTMCP_OK__` and decide by the marker, never
  by the exit code. The same applies to the MCP bridge.
- **A fresh `new Scene()` has `framecount="0"`.** tcomposer with no
  `-frame`/`-range` on a cell-less scene prints `Generating ...` and
  then sits (killed by timeout after 90 s with no output). Always
  render with an explicit frame/range, or place cells first (placing a
  cell grows the scene's range, and then a full-range render works).
- **Levels composite 1:1 and centred.** Draw art at the scene's size
  for full-frame output; a smaller level sits in the middle (a 200x200
  level in a 1920x1080 scene covers only the centre).
- **`opentoonz_doctor` reports `runtime: None`** (version detection
  looks for "opentoonz" in `tcomposer -version`, Tahoma2D prints
  `Tahoma2D v1.6.3`). Cosmetic only — the runtime resolves fine.
- **RAM is tight on this VM** (about 0.5–1.4 GB available while other
  renders run). One Tahoma2D process at a time; keep scenes small
  (540x960 for Shorts) and render in chunks.

## The MCP layer (how an agent actually drives it)

`opentoonz-mcp` 0.8.0 (`c0d33ngr/opentoonz-mcp`, 2 stars, MIT, 8,262 lines
Python, created Oct 2026) drives OpenToonz via its CLI scripting engine +
`tcomposer`. **Audit 2026-11-17: CLEAN** — zero network calls in `src/`
(no urllib/requests/httpx/socket/urlopen), no eval/exec/`__import__`/
`os.system`, no credential reads (only `OPENTOONZ_*` env vars for paths),
subprocess only with list-form args to local binaries, file writes
contained to its own data home/workspaces. Deps: fastmcp, pillow,
pydantic only. Caveat: tiny project (2 stars, one author, Alpha) —
treat as experimental; the code is clean but the project is young.

**Tahoma2D adaptation (vendored patch, 2 lines, fully disclosed):**
in the vendored copy `~/workspace/opentoonz-mcp-tahoma/src/opentoonz_mcp/`,
`bridge.py:103` and `render.py:90` change `"-TOONZROOT"` to
`"-TAHOMA2DROOT"`. Nothing else differs — verified by `diff -r`
against the upstream audit copy (only those 2 lines). The installed
venv was built from the patched copy (`pip install
~/workspace/opentoonz-mcp-tahoma/`). If upstream ever ships a Tahoma
flag, drop the vendored copy and use upstream directly.

**Environment (set these before every MCP call):**

```text
OPENTOONZ_BIN=/home/hatch/workspace/tahoma2d/bin/tahoma2d-xvfb.sh
OPENTOONZ_TCOMPOSER_BIN=/home/hatch/workspace/tahoma2d/bin/tcomposer-xvfb.sh
OPENTOONZ_STUFF=/home/hatch/workspace/tahoma2d/Tahoma2D/tahomastuff
OPENTOONZ_MCP_HOME=/home/hatch/workspace/opentoonz-mcp-data
OPENTOONZ_SCRIPT_TIMEOUT=120
OPENTOONZ_RENDER_TIMEOUT=150
```

**23 tools** (measured from the installed package, 2026-11-17):
`opentoonz_health`, `opentoonz_doctor`, `opentoonz_create_workspace`,
`opentoonz_list_workspaces`, `opentoonz_clean`, `opentoonz_delete_workspace`,
`opentoonz_scene_new`, `opentoonz_set_scene_settings`,
`opentoonz_import_images_as_level`, `opentoonz_extract_frames`,
`opentoonz_scene_info`, `opentoonz_set_cells`, `opentoonz_exposure`,
`opentoonz_camera_move`, `opentoonz_draw_frame`, `opentoonz_draw_frames`,
`opentoonz_tween_frames`, `opentoonz_render_frame`, `opentoonz_render`,
`opentoonz_render_video`, `opentoonz_render_gif`, `opentoonz_render_batch`,
`opentoonz_run_script`. One-line descriptions:
`references/mcp-tools.md`. Full docs in the upstream clone:
`~/workspace/opentoonz-mcp-upstream/docs/` (`tools.md`,
`api-surface.md`, `troubleshooting.md`).

**Client:** `~/workspace/custom-connectors/custom.opentoonz-mcp/bin/opentoonz_mcp_client.py`
(`list-tools`, `call-tool <name> '<json>'`) — sets the env above itself.
Connector doc: `~/workspace/custom-connectors/custom.opentoonz-mcp/CONNECTOR.md`.

## Loop (MCP path — the normal way)

1. Health check (harmless read first):
   `~/workspace/opentoonz-mcp-venv/bin/python ~/workspace/custom-connectors/custom.opentoonz-mcp/bin/opentoonz_mcp_client.py call-tool opentoonz_health '{}'`
2. `opentoonz_create_workspace` → `opentoonz_scene_new` (pass
   `width`/`height`/`fps`; use 540x960 @ 24fps for a Shorts vertical,
   1920x1080 for landscape).
3. Make art: `opentoonz_draw_frame` / `opentoonz_draw_frames` (PIL
   primitives: rect/ellipse/line/polygon/star/arc/text/image — note
   `ellipse` takes `box`, `rect` takes `xy`), or draw elsewhere and
   `opentoonz_import_images_as_level` (PNG sequence, RGBA).
   Or `opentoonz_extract_frames` to turn a video into a level.
4. Place cells: `opentoonz_set_cells` or `opentoonz_exposure` (hold
   each drawing N frames). Camera: `opentoonz_camera_move` (pan/zoom/
   rotate keyframes — patched into the `.tnz` XML, not the JS API).
5. Look: `opentoonz_render_frame` (one frame, downscaled preview by
   default; `max_width=0` for full res). **View the frame before
   rendering the whole scene.**
6. Deliver: `opentoonz_render` (PNG frames) or
   `opentoonz_render_video` (MP4 via ffmpeg; optional external audio
   muxed as AAC) or `opentoonz_render_gif`.
7. Full-frame check with the ffmpeg-skill afterwards
   (`check.py --platform shorts --lufs -24`, `look.py` contact sheet).

## Loop (direct path — no MCP, for one-off renders)

1. Write a `.toonzscript` (ES5 JS, `print("MARKER")` at the end):
   `var scene = new Scene();` + `scene.loadLevel(name, "…/level..png")`
   + `scene.setCell(row, col, level, fid)` + `scene.save("…/scene.tnz");`
2. Run it: `~/workspace/tahoma2d/bin/tahoma2d-xvfb.sh -TAHOMA2DROOT ~/workspace/tahoma2d/Tahoma2D/tahomastuff script.toonzscript`
   (check the marker in stdout; ignore exit code 1).
3. Render: `~/workspace/tahoma2d/bin/tcomposer-xvfb.sh -TAHOMA2DROOT <stuff> scene.tnz -frame 1 -o out.png`
   (or `-range a b`). Frames come out as `out_0001.png` etc.
4. Mux with ffmpeg if you need video.

## Hard limits (verified by the probe — do not work around them)

- **No setters, no deletions in the scripting API.** `Scene` has no
  `setFrameCount`/`setFps`/`setCameraSize`/`removeLevel`/`clearCell`
  (all `undefined`). Resolution/fps are patched in the `.tnz` XML
  instead (`opentoonz_set_scene_settings` does this; a JS round-trip
  preserves the patch — verified). A level is *replaced* by reusing its
  name and overwriting its drawings.
- **SVG / Vector levels load but render BLANK.** `loadLevel(name,
  "shape.svg")` reports `type=Vector, frames=1`, but the render has
  0 opaque pixels (verified). Use raster PNG levels.
- **`level.setFrame(fid, image)` never reaches the renderer.**
  Verified: frame 2 stayed green after setFrame(2, red image). Paint
  levels on disk, not in script.
- **Camera splines, FX graphs, palette editing, auto-inbetweening,
  audio tracks are GUI-only** (not bound in the scripting API). Camera
  motion goes through `opentoonz_camera_move`; audio is muxed with
  ffmpeg at the end (`opentoonz_render_video --audio`).
- **No delete tool exists** (by design — the API cannot delete).
- **GUI is not agent-drivable.** The main window runs under Xvfb, but
  there is no GUI automation wired up; the agent path is scripts +
  tcomposer. A human can open the GUI (`xvfb-run` + screenshots) for
  manual drawing — that is a user-side workflow, not an agent one.

## Reproduce the smoke test

```text
cd ~/workspace/opentoonz-mcp-tahoma && ~/workspace/opentoonz-mcp-venv/bin/python e2e_smoke.py
```

Expect rc=0: workspace `smoke`, scene `main` 540x960 @ 24fps, 3 drawn
frames, level imported, `look_0002.png` (540x960, orange ball centre),
`smoke.mp4` (h264 540x960, 3 frames @ 24fps). About 30 s total on this VM.

## When NOT to use it

- Stickman explainer episodes stay Remotion (the rig, karaoke and
  pipeline live there; Tahoma2D is frame-by-frame hand-drawn animation,
  a different craft). Use Tahoma2D for a genuinely hand-drawn 2D clip,
  a Toonz-native scene, or when a client explicitly asks for
  OpenToonz/Tahoma2D files (`.tnz` scenes are the deliverable).
- Do not use it for 3D (Blender), motion graphics (Remotion/
  HyperFrames), or quick image edits (ffmpeg-skill / svg-design).

## References

- `references/api-surface-tahoma2d.md` — verified scripting API surface
  (callable vs absent, per class); identical to OpenToonz 1.8.0.
- `references/mcp-tools.md` — the 23 MCP tools, one line each + draw ops.
- `references/opentoonz-upstream.md` — OpenToonz upstream facts, why no
  Linux binary exists on this VM, shared concepts, and when to use the
  OpenToonz docs vs Tahoma2D (preserved from the former `opentoonz` skill).
