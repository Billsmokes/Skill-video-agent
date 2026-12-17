---
name: concat
description: "Edit video with Concat 0.2.13 headlessly on this VM — a free, open-source, local-first video editor (CapCut-style) driven by an agent through its built-in MCP server (`concat --mcp headless`, 50 tools): create projects, import media, cut/trim/split, titles, captions, keyframes, effects, preview frames, export. Use when cutting or assembling real footage (clips, Shorts, Reels), adding titles/captions/overlays to video, or exporting an edit — especially the shoe-anatomy v2 edit workflow. Also for \"Concat\", \"video editor MCP\", \"potong video\", \"edit video agen\". NOT a replacement for Remotion stickman episodes or Blender 3D renders."
license: AGPL-3.0-or-later
---

# Concat — agent-driven video editing, headless, on this VM

> **Installed 2026-11-17 (audit: CLEAN) — Concat v0.2.11, pinned.
> Upgraded 2026-12-08 to v0.2.13 (re-audit CLEAN, see
> `~/workspace/custom-skills-update-2026-12-08-concat-audit.md`).**
> Release AppImage `Concat-0.2.13-x86_64.AppImage` (144,120,312 bytes),
> sha256 `30457e72486771a0498b440fdd2068ee8a6898c24c82edb3d787b38be46d39c9`
> (verified against the release `SHA256SUMS` before extraction).
> Extracted to `~/workspace/concat-0.2.13/squashfs-root/` (FUSE is absent
> on this VM so the AppImage cannot mount — always run the extracted
> binary). The 0.2.11 binary is kept at `~/workspace/concat/` for
> rollback; do not delete it. Upstream: `jub0t/Concat` (AGPL-3.0-or-later,
> v0.2.13 released 27 Nov 2026; repo created 25 Aug 2026 — a young,
> fast-moving project). Audit: LICENSE is GNU AGPL v3 in-repo;
> `CODE_SIGNING.md` states network is used only when asked (update check
> → GitHub, model downloads from a user-picked source, Remote API off by
> default, loopback-only + token) and "there is no telemetry"; source
> audit of the v0.2.13 tarball found the network chokepoint in
> `concat-host/src/net.rs` unchanged, MCP over stdio only
> (`concat-mcp/src/lib.rs`), env reads limited to `CONCAT_*` config vars +
> HOME, subprocess spawns in the self-updater (`updates.rs`) **plus the
> export/transcription worker** (the Concat exe re-invoked as a worker;
> `CONCAT_EXPORT_IN_PROCESS` / `CONCAT_TRANSCRIBE_IN_PROCESS` force
> in-process). No credential reads, no exfiltration, no account, no API
> key, no GPU needed. (The 0.2.11 audit note "subprocess spawns only in
> the self-updater" is outdated as of 0.2.13 — see above.)

## The binary

```
~/workspace/concat-0.2.13/squashfs-root/usr/bin/concat
concat --version            # concat 0.2.13
concat --schema             # full JSON API schema (83 $defs) -> references/api-schema.json
concat --mcp headless       # MCP server over stdio (the agent path)
concat --mcp auto           # through the window if open, else headless
concat --mcp window         # fail rather than run headless
```

The GUI cannot start on this headless VM (no display; it tries a zenity
dialog and quits). **The agent path is MCP headless only** — never try to
drive the window, even under Xvfb (untested and pointless).

## Driving it (MCP over stdio)

Protocol: newline-delimited JSON-RPC 2.0 on stdin/stdout, `initialize`
(`2025-06-18`) → `notifications/initialized` → `tools/list` / `tools/call`.
See `references/mcp-driver.py` for a reusable stdlib-only driver, and
`references/mcp-tools.md` for the 50-tool table with schemas.

Minimal flow (verified end-to-end 8 Dec 2026 on v0.2.13, see
`~/workspace/concat/smoke/`):

```json
{"method": "tools/call", "params": {"name": "project_create", "arguments": {
  "location": "/home/hatch/workspace/concat/smoke", "name": "smoke-test",
  "video": {"width": 540, "height": 960, "rateNum": 24, "rateDen": 1}}}}
{"method": "tools/call", "params": {"name": "media_import", "arguments": {
  "path": "<project folder>", "file": "<absolute media path>"}}}
  // -> response has "createdId" (the bin id — read it from the response,
  // do NOT assume "m1": on a fresh 0.2.13 project it was "m6")
{"method": "tools/call", "params": {"name": "clips_add_sequence", "arguments": {
  "path": "<project folder>", "mediaIds": ["<createdId>"], "start": 0}}}
{"method": "tools/call", "params": {"name": "title_add", "arguments": {
  "path": "<project folder>", "start": 0.2, "duration": 1.6,
  "style": {"content": "YOUR TITLE"}}}}
{"method": "tools/call", "params": {"name": "export_start", "arguments": {
  "path": "<project folder>", "output": "<absolute out.mp4>",
  "codec": "h264", "preset": "veryfast"}}}
  // -> {"job": "j1", ...}; then export_wait {"job": "j1", "timeoutSeconds": 300}
  // -> {"state": "done", "fraction": 1.0, "frame": 48, "total": 48}
```

One-shot calls also work via the connector client
(`~/workspace/custom-connectors/custom.concat/bin/concat_mcp_client.py`),
but **an export job lives in the server process** — a multi-step edit +
export must run in one persistent MCP session (use `mcp-driver.py` or your
own driver), not one `call-tool` per process.

## What the agent can do (50 tools, v0.2.13)

Projects: `project_list/create/open/save/close`, `project_set_video`,
`project_get`, `project_cover` (write the project's cover as PNG),
`timeline_read`. Media: `media_probe`, `media_import`.
Editing: `clip_add`, `clips_add_sequence`, `clip_trim`, `clips_split`,
`clips_move`, `clips_move_to_new_lane` (each clip to a new lane in one
step), `clips_remove`, `clip_update`, `clip_transform` (now also
`stretchX`/`stretchY` keyframes), `clip_speed`, `clip_frame`, `track_add`,
`timeline_linkage`. Picture: `clip_masks`, `mask_key_set`,
`clip_stabilize`, `timeline_background`. Titles/captions: `title_add`,
`title_style_words`, `captions_add` (since 0.2.13: places captions on a
**dedicated caption lane** via the `placeCaptions` op — one look for the
whole lane; restyle them all with `edit_apply` + `setCaptionLook` — not
the old batch of `addTextClip` titles on the lane above the picture).
Keyframes/effects: `keyframe_set/clear`, `effects_list`,
`effect_layer_add`, `effect_key_set`. Looking: `clips_bounds` (measured
painted block of each title/shape), `shapes_list` (Stickers cards; lay one
with `edit_apply` + `addShapeClip`).
Other: `edit_apply` (any edit command or a batch as one undo step),
`edit_undo/redo`, `template_list/instantiate`. Export:
`export_start/status/wait/cancel`. Looking: `preview_frame` (composited
frame as PNG — look before exporting). `concat_version` reports mode +
`writesUnder`.

## Gotchas (all verified live, 17 Nov)

- **Title text goes in `style.content`, NOT a top-level `text` field.**
  A `title_add` with `{"text": "..."}` is silently accepted and renders the
  default "Your text". Correct: `{"style": {"content": "Hello"}}`.
- **Edits live in memory until `project_save`.** The project folder only
  holds `concat.json` (name + video block); unsaved timeline state is lost
  when the MCP process exits. Save before closing.
- **Writes only under the home folder** in headless mode
  (`mcp.writesUnder: ["/home/hatch"]`). Set `CONCAT_MCP_ROOTS`
  (`:`-separated paths) to allow other roots. All our paths are under home.
- **Times are seconds; keyframe positions are fractions of the clip (0–1);
  sizes/offsets are fractions of the frame.**
- **Render is software-only here: llvmpipe (LLVM 20.1.2) + libopenh264.**
  No hardware adapter, no Vulkan on this VM — the engine falls back
  automatically. Measured: **~12 fps at 540×960** (48 frames in 3.97 s),
  so a 60 s Short takes ~5 min to export. Budget time accordingly; 1080×1920
  will be slower. `preset: "veryfast"` helps; default is `medium`, CRF 20.
- **Export is H.264 / HEVC / AV1, up to 4K 60, 10-bit.** One export at a
  time per server (second is refused `Busy`).
- **Project locks:** a project open in one Concat process is refused by
  another (`concat.lock`). One MCP session per project at a time.
- **No live mode:** the agent cannot edit the project open in the window
  while someone watches (planned, issue #337). Headless is the workflow.
- **Beta, young project:** v0.2.13, repo ~3.5 months old. Expect rough edges
  (e.g. unknown tool arguments are silently ignored rather than rejected —
  always verify with `preview_frame` / `timeline_read` after an edit).
  Re-check the release + rerun the smoke test after any upgrade.
- **One-way project migration (0.2.13):** opening a pre-0.2.13 project
  converts it to the new format — the original is preserved byte-for-byte
  as `concat.earlier.json` in the project folder, but earlier versions
  cannot read the converted file. Never open a production project in a
  new version without a backup; smoke-test projects only.
- **Media ids are not "m1" anymore:** on a fresh 0.2.13 project the first
  import returned `createdId` "m6". Always read `createdId` from the
  `media_import` response (and the `job` id from `export_start`) instead
  of assuming values. `references/mcp-driver.py --smoke` already does this.
- **Export runs in a worker process** (the Concat exe re-invoked as a
  worker) since 0.2.13 — a crash in export/transcription no longer closes
  the editor. `CONCAT_EXPORT_IN_PROCESS` / `CONCAT_TRANSCRIBE_IN_PROCESS`
  force in-process (debugger use only).
- **AI features (auto-captions, TTS/voice clone, background removal) need
  model downloads first** (Settings → Downloads; one-time, then offline).
  **NOT tested on this VM** — captions/TTS/cutout via MCP are unproven here;
  test with a tiny clip before depending on them. `captions_add` (manual
  timed text) IS tested and works.
- **AGPL note:** using Concat (including via its MCP API) is fine. Do not
  redistribute a modified build without offering its source under AGPL.

## When to use / not use

- **Use:** cutting/assembling real footage, trimming, sequencing clips,
  titles/captions/overlays on video, picture-in-picture, simple effects and
  keyframes, exporting Shorts/Reels from footage. This is the tool for the
  shoe-anatomy v2 edit workflow (real shoe footage/photos + labels + VO).
- **Do NOT use for:** Remotion stickman episodes (karaoke + rig live there),
  Blender 3D renders, or anything needing frame-accurate programmatic
  compositing that ffmpeg already does faster. Concat's export (~12 fps
  software) is slower than ffmpeg for pure cuts — use it when you need its
  timeline/titles/effects, not as a ffmpeg replacement.

## Proof (17 Nov on 0.2.11; re-verified 8 Dec 2026 on 0.2.13)

- `~/workspace/concat/smoke/smoke-out.mp4` — 540×960, 2.0 s, H.264 + AAC,
  509 KB; title "CONCAT SMOKE TEST" visibly burned in (frame verified).
- Logs: `~/workspace/concat/smoke/mcp-phase1.log` (46 tools + schemas, 0.2.11),
  `mcp-phase2.log` (full create → import → sequence → title → export flow),
  `api-schema.json` (copied to `references/api-schema.json`).
- Reproduce: `python3 ~/workspace/custom-skills/video/concat/references/mcp-driver.py`
  (runs the same flow; expects rc=0 and `smoke-out.mp4` in the smoke dir).
- **8 Dec 2026, v0.2.13 smoke test: PASS.** `concat_version` → `0.2.13`;
  live `tools/list` → **50 tools** (46 + `clips_move_to_new_lane`,
  `project_cover`, `clips_bounds`, `shapes_list`, 0 removed); full flow
  create → import → sequence → title → export OK in one persistent MCP
  session; `smoke-out.mp4` 508,836 bytes, H.264 540×960 @ 24 fps + AAC,
  2.0 s; project manifest `"concat": "0.2.13"`; export ran in the separate
  worker process (worker log: `Concat 0.2.13 · linux-x86_64 · commit
  b4d73be30bf8`). Smoke project backup (0.2.11):
  `~/workspace/concat/smoke-backup-0.2.11/`. Upgrade report:
  `~/workspace/custom-skills-update-2026-12-08-concat-upgrade.md`.
