# Scripting API surface — verified on Tahoma2D 1.6.3

Probe: `~/workspace/opentoonz-mcp-tahoma/scripts/probe_api.py`, run
2026-11-17 against Tahoma2D 1.6.3 via the patched MCP bridge
(`OPENTOONZ_BIN`/`OPENTOONZ_TCOMPOSER_BIN` = xvfb wrappers,
`OPENTOONZ_STUFF` = `tahomastuff/`). Full log: `/tmp/tahoma-probe.log`.
Result: **identical to the upstream OpenToonz 1.8.0 surface** documented
in `~/workspace/opentoonz-mcp-upstream/docs/api-surface.md` — every
callable/absent entry below matched. Re-run the probe after any Tahoma2D
upgrade; the API is a subset of the GUI and changes between releases.

## Globals

| Callable (`function`) | Absent (`undefined`) |
| --- | --- |
| `Scene`, `Level`, `Image`, `Renderer`, `FilePath`, `ImageBuilder`, `OutlineVectorizer`, `CenterlineVectorizer`, `Rasterizer`, `ToonzRasterConverter`, `Transform`, `print()` | `Camera`, `Cell`, `Column`, `Xsheet`, `Project`, `Palette`, `Style`, `Sound`, `Audio` |

## `Scene`

| Callable | Absent |
| --- | --- |
| `new Scene(path?)`, `load`, `save`, `loadLevel(name, "…/<level>..png")`, `setCell(row, col, levelOrName, fid)`, `getCell(row, col)`, `getLevels()`, `frameCount` (number), `columnCount` (number) | `setCameraSize`, `getCameraSize`, `setCameraRect`, `setFrameRate`, `setFps`, `setFrameCount`, `setFieldSize`, `setOutputSize`, `removeLevel`, `deleteLevel`, `clearCell`, `removeCell` |

Consequences: no setters and no deletions. Resolution/fps live in the
`.tnz` XML — patch them there (`opentoonz_set_scene_settings`); a JS
round-trip preserves the patch (verified: 1920x1080 → 640x360 → still
640x360 after re-save). Replace a level by reusing its name and
overwriting its drawings.

## `Level`

| Callable | Absent |
| --- | --- |
| `.name` (string), `.type` (string), `.path` (object), `.frameCount` (number), `getFrame(fid)`, `setFrame(fid, image)`, `load`, `save` | `saveAs`, `getPath`, `getFrameIds`, `getFrameCount`, `getFrameId`, `getPalette`, `isReadOnly` |

## `Image`

Members: `dpi`, `height`, `width`, `type`, `load(QScriptValue)`,
`save(QScriptValue)`, `toString()`.

## Behaviour (verified with renders as ground truth)

- `loadLevel` with an existing name errors clearly:
  `Error: Can't add the level: name(probelevel) is already used`.
- `setCell` by level name works; unknown level errors clearly:
  `Error: Level 'no_such_level' is not included in the scene`.
- **SVG/Vector loads but renders BLANK.** `loadLevel("svgrect",
  "shape_rect.svg")` → `ok type=Vector frames=1`, but the rendered
  frame has 0 opaque pixels (1920x1080, fully transparent). Same for a
  filled `<path>`. Use raster PNG levels.
- **`level.setFrame` never reaches the renderer.** After
  `setFrame(2, redImage)` + save + re-render, frame 2 stayed green
  (frame 1 blue, frame 3 yellow — the on-disk drawings). Paint levels
  on disk, not in script.
- **Raster levels DO render.** A 200x200 solid PNG level renders as
  40,000 opaque pixels, centred 1:1 in the frame (centre pixel = the
  level colour). The probe's pixel-(100,100) check missed it only
  because the image is centred, not top-left anchored.
- **Success is a marker, not an exit code.** A fine script exits `1`
  (harmless icon warnings); the `__OTMCP_OK__` marker decides.
- **Fresh scene = `framecount="0"`.** A cell-less scene renders
  nothing and tcomposer sits without an explicit `-frame`/`-range`.
  Placing cells grows the range.
- `tcomposer -version` prints `Tahoma2D  v1.6.3`. The MCP's version
  detection returns `None` (it greps for "opentoonz") — cosmetic.
