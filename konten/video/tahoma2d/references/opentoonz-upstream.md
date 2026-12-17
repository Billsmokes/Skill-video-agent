# OpenToonz (upstream) — documentation preserved from the `opentoonz` skill

> **Sumber:** isi skill `opentoonz` (diteliti 2026-11-17), digabungkan ke
> skill `tahoma2d` pada 2026-12-06 (konsolidasi skill, audit
> `~/workspace/custom-skills-audit-2026-12-06.md` §3.1 V3). Folder
> `opentoonz` dihapus setelah penggabungan; dokumen ini adalah tempat
> kanonis untuk semua pengetahuan OpenToonz yang dulu tinggal di sana.
> Fakta-fakta di bawah ini diverifikasi 2026-11-17 terhadap upstream;
> periksa ulang bila versi OpenToonz sudah jauh lebih baru.

## What it is

OpenToonz is a full-featured 2D animation software published by DWANGO,
based on Toonz Studio Ghibli Version — originally developed in Italy by
Digital Video, Inc., customised by Studio Ghibli over many years of
production. Professional cel-animation tool: xsheet/timeline, vector +
raster levels, camera (pegbar) moves, FX schematic, palette/styles,
tcomposer headless renderer, and a JavaScript scripting engine
(`.toonzscript`, QScriptEngine ES5) that can build scenes, place cells
and save `.tnz` files from the command line.

## Upstream facts (verified 2026-11-17)

- Repo: `opentoonz/opentoonz` — **8,272 stars**, 951 forks, 5,347
  commits, created 2016-03-18, default branch `master`.
- License: Modified BSD (README: "Files outside of the `thirdparty` and
  `stuff/library/mypaint brushes` directories are based on the Modified
  BSD License… this software may be used or changed freely for business
  or personal use").
- Latest stable: **v1.8.0, 19 June 2026** (verified via the GitHub
  releases API).

## Why there is no OpenToonz binary on this VM

The v1.8.0 release ships only `OpenToonz.pkg` (macOS, 110 MB) and
`OpenToonzSetup.exe` (Windows, 60 MB) — **no Linux asset at all**. The
remaining Linux routes were all closed or stale:

- No official AppImage.
- Flathub (`io.github.OpenToonz`) needs Flatpak, which is not installed.
- The Morevna AppImage is 1.4.0 (2020, stale).
- The Snap is May 2021 (stale).
- Building from source needs Qt 5.15 dev + OpenCV + Boost and was not
  attempted (heavy, and Tahoma2D already provides the same engine as a
  verified binary).
- The GitHub Actions Linux build exists in CI but there is no
  artifact-download tool available here.

**If a real OpenToonz binary is ever needed, the honest routes are:
build from source, or run the Windows/macOS release on a machine that
has one.**

## Tahoma2D is the runnable equivalent (same engine)

Tahoma2D (`tahoma2d/tahoma2d`, 692 stars, Modified BSD, v1.6.3) is a
fork of the same codebase aimed at beginners / 2D + stop-motion
animators. It ships a Linux tarball that runs on this VM, and its
scripting API surface is **identical to OpenToonz 1.8.0** for everything
the probe covers (verified 2026-11-17 — see
`references/api-surface-tahoma2d.md`, which also matches the upstream
API doc `~/workspace/opentoonz-mcp-upstream/docs/api-surface.md`).
**All OpenToonz scripting/render knowledge in this document applies
unchanged to Tahoma2D** — the only differences are the binary name
(`Tahoma2D` vs `OpenToonz`) and the root flag (`-TAHOMA2DROOT` vs
`-TOONZROOT`). For any real work on this VM, use the `tahoma2d` skill,
not OpenToonz itself.

## Concepts (shared with Tahoma2D)

- **Scene (`.tnz`)**: plain XML. Holds cameras (`cameraRes`,
  `cameraSize`, `fps`), outputs, the xsheet (columns/cells), and level
  references. A fresh `new Scene()` has `framecount="0"`.
- **Level**: a sequence of drawings. Raster = PNG sequence
  (`name..png` / `name.0001.png`); Vector = SVG loaded as a vector
  level. Levels composite 1:1 and centred on the camera.
- **Xsheet**: rows = frames, columns = levels (plus a camera pegbar
  column). `setCell(row, col, level, fid)` places a drawing.
- **TOONZROOT / stuff**: the shared resource tree (`config/`,
  `library/`, `profiles/`, `projects/`, `fxs/`, `studiopalette/`).
  The `-TOONZROOT` / `-TAHOMA2DROOT` flag points the binaries at it.
- **tcomposer**: the official headless renderer.
  `tcomposer scene.tnz -o out.png [-range a b | -frame f]`
  → `out_0001.png` etc. Needs a display (xcb) or Xvfb on this VM.
- **Scripting** (`.toonzscript`): `new Scene()`, `scene.loadLevel`,
  `scene.setCell`, `scene.save`, `print()`; success is a printed
  sentinel marker, not the exit code (a fine script exits `1`).

## Hard limits (verified on Tahoma2D 1.6.3 — same engine)

- No setters/deletions in the scripting API (`setFrameCount`,
  `setFps`, `setCameraSize`, `removeLevel`, `clearCell` all absent).
  Resolution/fps are patched in the `.tnz` XML.
- SVG/Vector levels load but render blank (0 opaque pixels).
- `level.setFrame` never reaches the renderer — paint levels on disk.
- Camera splines, FX graphs, palette editing, auto-inbetweening and
  audio tracks are GUI-only. Camera motion = patch the camera's
  stage-object channels in the `.tnz`; audio = mux with ffmpeg.
- Full verified API surface (callable vs absent, per class):
  `references/api-surface-tahoma2d.md`.

## When to use OpenToonz docs vs Tahoma2D

- Use the **OpenToonz documentation** (this file) when the task is
  about OpenToonz itself: its history, its docs, reading a
  `.tnz`/`.toonzscript` that came from OpenToonz, or explaining the
  OpenToonz↔Tahoma2D relationship.
- Use the **`tahoma2d` skill** (the main `SKILL.md` in this folder) for
  any actual building, rendering, or MCP work on this VM — it has the
  install, the paths, the quirks, and the verified smoke test.
