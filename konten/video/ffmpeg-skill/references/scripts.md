# Script reference

The 42 tools in `scripts/` (next to `SKILL.md`) and the caveat that changes how you
call each. `--help` on a script is its cheapest complete flag list. Exact semantics,
result keys, refusals and edge cases are in the detail files at the end; open the one
for the tool in hand before a non-trivial run.

## Common to every tool

- All accept `--dry-run`, `--json`, `--json-brief` (trimmed JSON; failures print the
  full failure document), `--fast`, `--progress`, `--timeout SECONDS`, `--overwrite`,
  `--plan FILE` (dry run as a plan `render.py FILE` executes later; `render.py` and
  `verify.py` refuse it), and `-o OUT` — except `probe`, `check`, `cropdetect`,
  `scenes`, `batch`, `verify`, which take none.
- An existing output is refused before anything runs (`kind: input`,
  `error.reason: output_exists`) unless `--overwrite`. Refusals carry `error.reason`
  and `error.details`; decisions a run made on its own (fallbacks, substitutions,
  skipped measurements, every `warning:` line) are in
  `diagnostics: {warnings, fallbacks, skipped}` as well as on stderr. Text-drawing
  tools report `font_used: {asked, file, family, how, substituted}`.
- Re-encoding tools and `export.py` take `--hw`/`--no-hw` (Apple VideoToolbox;
  AV1 stays CPU; a job VideoToolbox itself refuses is re-encoded on CPU, reported in
  `hw.fallback`; GPU quality is not CRF-equivalent; `FFMPEG_SKILL_HW=1` defaults it
  on except for `export.py`). Results name the `encoder` that ran.
- Editing tools that re-encode (not `export.py`, whose preset decides) take
  `--codec h264|hevc|av1|prores` (default x264 SDR, x265 Main10 HDR) and
  `--quality N` (CRF scale, default 18, 30 for `proxy.py`, up to 63 for av1, ignored
  by prores). There is no `--crf` on these tools; `export.py` keeps its own.
  Missing encoder: `kind: missing_tool`, `encoder_missing`. SDR HEVC is 8-bit BT.709
  (`hvc1`); av1 is SVT-AV1 (libaom fallback); prores is 422 HQ and needs
  `-o NAME.mov` (or `.mkv`); `h264` refuses an HDR source — `color.py --to-sdr` first.
  A `render.py` project cannot choose a codec.
- `--dry-run` guarantees nothing is written, not that nothing runs: measuring tools
  still run their ffmpeg/ffprobe measurements so the plan rests on real numbers;
  `render`/`batch` dry-run each stage/step; `verify` ignores the flag.

## Time grammar

Every time-taking flag, cue file and project field: seconds (`12.5`), `mm:ss(.fff)`
(`1:30`), `hh:mm:ss(.fff)` (`00:01:30.250`; comma works, as in SRT). Four-part
`hh:mm:ss:ff` is SMPTE non-drop-frame timecode at the source's frame rate; append
`@fps` (`00:01:02:15@29.97`) to name the rate — the only way for a tool with no input
file. A four-part value with no fps anywhere is a `kind: input` refusal naming the flag.

## Platform delivery targets

From `scripts/_platforms.py`, the one table `check.py`, `export.py` and the templates
read. True peak passes at or below the ceiling + 0.1 dB. Max duration is an upload
limit (guidance — platforms change it): `check.py` WARNs over it, `export.py` trims
to it unless `--allow-long`.
**Our pipeline does not normalise to these targets — see the LOUDNESS RULE in
`SKILL.md` before using `loudness.py` or judging a `check.py` loudness row.**

| platform | loudness | tolerance | true peak | max duration |
|---|---|---|---|---|
| `tiktok` | -14 LUFS | ±2 LU | -1 dBTP | 600 s |
| `reels` | -14 LUFS | ±2 LU | -1 dBTP | 90 s |
| `shorts` | -14 LUFS | ±2 LU | -1 dBTP | 180 s |
| `youtube` / `youtube-hdr` / `youtube-av1` | -14 LUFS | ±2 LU | -1 dBTP | 43200 s |
| `x` | -14 LUFS | ±3 LU | -1 dBTP | 140 s |
| `linkedin` | -14 LUFS | ±3 LU | -1 dBTP | 600 s |
| `facebook` | -14 LUFS | ±3 LU | -1 dBTP | 14400 s |
| `podcast` | -16 LUFS | ±1 LU | -1 dBTP | — |
| `broadcast` | -23 LUFS | ±1 LU | -1 dBTP | — |
| `custom` | — | ±2 LU | -1 dBTP | — |

Aliases: `youtube-shorts`/`yt-shorts` = `shorts`, `yt` = `youtube`, `instagram`/`ig`
= `reels`, `twitter` = `x`, `fb` = `facebook`. Pass/fail constants behind `verified`
and `check.py` are in the common/thresholds detail file.

## Inspect, cut, reframe, picture

Detail: `~/workspace/custom-skills/video/ffmpeg-scripts-cut-fit-detail.md`.

- **probe.py** `INPUT... [--compact] [--field F] [--keyframes-near T]` — duration,
  codecs, size, fps, colour, rotation, HDR, stream `start_time`. `hdr` is true only
  for PQ/HLG/Dolby Vision (BT.2020 on SDR = `bt2020_or_hdr`). `--keyframes-near`
  lists where a stream copy can start.
- **cut.py** `INPUT [--start/--end/--duration] [--segments A-B,...|--remove A-B,...] [--accurate|--smart] [--snap beats]`
  — default `-c copy` (keyframe-snapped, lossless); snap over `--tolerance` (0.5 s)
  re-encodes that segment, `lossless_alternative` names the nearest copyable start.
  `--accurate` = frame-exact re-encode; `--smart` re-encodes only partial GOPs
  (H.264, packet-checked, falls back with reason). `--snap beats` moves points only
  onto measured supported beats, never an invented grid. Still picture refused.
- **fit.py** `[--duration T --method speed|trim] [--aspect W:H --fit pad|crop|blur] [--width/--height] [--rotate] [--flip] [--fps]`
  — `speed` retimes picture+sound pitch-preserving (`--smooth blend|interpolate`
  slow motion); `--fit blur` = dimmed blurred bars (HDR never silently tone-mapped).
  Result `picture` locates the picture in the written frame.
- **crop.py** `--x --y --width --height` — exact known rectangle; even width/height,
  refused never rounded.
- **cropdetect.py** `[--motion-centre]` — measurement only: black-bar rectangle for
  `crop.py` (full frame = no bars), optional motion centroid. Look before cropping.
- **deinterlace.py** `[--mode frame|field]` yadif (`field` doubles fps); **denoise.py**
  `[--strength]` hqdn3d picture only; **redact.py** `--x --y --width --height
  [--mode blur|pixelate|delogo]` covers a known rectangle, finds nothing itself
  (`delogo`: fixed mark, not at edge, 8-bit only); **sphere.py** v360 flat viewport
  from 360 (projection must match source; no tracking); **straighten.py**
  `--degrees -45..45 [--fit crop|pad]` tilt fix, does not measure tilt.
- **insert.py** `IMAGE --duration T [--zoom in|out] [--pan]` — still to silent clip.
- **background.py** `-o OUT --duration --width --height [--color|--gradient|--transparent]`
  — generated clip; `--transparent` = alpha canvas for per-element alpha work.
- **reverse.py** buffers whole clip in memory (warns >~2 GiB); **stabilize.py**
  two-pass vidstab (needs libvidstab; zoom 0 keeps framing/edges);
  **sequence.py** `--dir --pattern --fps` image sequence, frames decode-checked first.

## Timeline, silence, join

Detail: `~/workspace/custom-skills/video/ffmpeg-scripts-timeline-detail.md`.

- **waveform.py** `[--style waveform|spectrum] [--image PATH]` — audio as video,
  audio carried; `--image` = audiogram (local decodable file only, never fetched/
  invented; `--platform` frame, `--title`, captions). Silent input warns/refuses.
- **freeze.py** `--hold T [--at T] [--mode insert|extend]`; **pad.py**
  `[--start/--end]` pads the timeline, not the frame; **speedramp.py**
  `--segment START-END:FACTOR` pieces covering the clip, factor 0.05..20;
  **loop.py** `--times|--duration [--crossfade S|--boomerang]` (`--crossfade` repeat
  = clip − S, seam measured; boomerang silent, memory-heavy).
- **broll.py** `A --insert B --at T [--audio a|b|mix]` — cutaway windows over A;
  output exactly A's length; windows may not overlap/overrun.
- **metadata.py** `[--chapters FILE|--clear-chapters|--auto-chapters] [--title/...]`
  — markers + tags, streams copied. Chapters need a container that holds them;
  `--auto-chapters` proposes from silence/scenes with placeholder titles (naming is
  the caller's job), `--chapters-out`/`--description-out` write editable lists.
- **grid.py** `CLIPS --cols N --rows N [--audio-from I] [--pad]` — letterboxed grid,
  count = cols×rows, no audio unless `--audio-from`, shortest clip unless `--pad`.
- **silence.py** `[--threshold -35] [--min-silence 0.6] [--margin 0.2] [--list] [--edl] [--timemap] [--speech-aware] [--filler --words F]`
  — removes dead air frame-aligned (no drift). Quiet rooms `-40..-45`, noisy `-30`;
  `--margin-lead/tail` split kept air; `cut_warnings` flags cuts near sound. Always
  report seconds removed. `--filler` needs measured word timings, no heuristic
  fallback; discourse markers excluded unless `--filler-extra`.
  `removed_seconds` = silence only, `removed_seconds_total` = all.
- **join.py** `CLIPS [--transition X|none] [--list FILE] [--copy]` — normalises
  size/fps/audio, xfade+acrossfade; length = sum − transition×(n−1). `--copy`
  stream-copies only exact matches (refuses naming differences). `--list` checks
  inputs first (missing/silent/short/duplicate handling in detail). Still refused.

## Render, scenes, check, batch

Detail: `~/workspace/custom-skills/video/ffmpeg-scripts-render-check-detail.md` (render, templates, scenes) and `~/workspace/custom-skills/video/ffmpeg-scripts-check-batch-detail.md` (check, batch).

- **render.py** `project.json|--init|--template NAME INPUT|plan.json` — whole edit:
  clips → join → silence → fit → captions → graphics → overlays → audio → loudness →
  export → chapters → check. For 3+ steps/revisions; unknown keys refused.
  `--dry-run --json` = full plan. `--cache DIR` reuses identical stages (opt-in;
  `--from` requires it); `--export-timeline .fcpxml|.edl|.otio` writes the cut for
  an editor, unexportable parts listed. Plan inputs are re-fingerprinted before
  executing. Platform export normalises loudness by default — mind SKILL.md rule.
- **Templates** `render.py --template tiktok|reels|shorts|youtube|x|linkedin|facebook|podcast|audiogram INPUT [--cues|--srt] [--logo] [--title] [--brand] [--image] [--fit]`
  — blocks with no value are dropped; `--template all` writes every destination +
  `<stem>_pack.md`; `--write-project` fills an editable project. Safe zones (detail)
  clear captions/graphics/logo. `podcast` audio-only; `audiogram` needs `--image`,
  not in `all`.
- **scenes.py** `[--highlights N --target S] [--sheet] [--beats] [--shots] [--audio-peaks] [--speech]`
  — scenes + audio energy; highlights are a proposal (say what/why); dissolves
  missed. `--beats` reports tempo/confidence/`supported_beats`; weak grid =
  `usable: false`, not refused. Audio-only input OK for beats/peaks/speech.
- **check.py** `--platform NAME [--content] [--compare REF] [--levels] [--max-duration] [--lufs] [--max-mb]`
  — PASS/WARN/FAIL with fixing script; fix FAILs, mention WARNs. No platform =
  youtube assumed, judgement rows WARN. Platform limits are guidance (WARN);
  caller limits are requirement (FAIL). `--content` black/frozen/silence/dropout/
  flash rows; `--compare --expect-changed` fails changes outside the declared span.
- **batch.py** `FOLDER --recipe batch.json [--jobs N|auto] [--watch S]` — recipe
  (`steps` with `{in}`/`{out}`, or render `project`) over a folder, cached. Failed
  item = a row, not a dead run; `ok` ≠ `verified`. Jobs cap min(N, cores, 8);
  `--watch` waits for files to settle.

## Captions, graphics, look

Detail: `~/workspace/custom-skills/video/ffmpeg-scripts-caption-graphics-detail.md`.

- **caption.py** `INPUT --srt FILE[:LANG]|--ass FILE|--text CUES [--mode burn|mux] [--animate] [--karaoke] [--platform] [--brand]`
  — burn re-encodes; mux copies picture/sound (multi-language tracks; `.mkv` best).
  Cues wrapped to safe area, split past `--max-lines` (2), held `--min-duration`
  (1.0 s); text never rewritten. `--fit-size auto` shrinks a skill-chosen size
  before splitting (floor 4.5% of frame height). `--margin` is vertical only.
  Side files are overwrite-guarded; no visible cue = refusal; font picked by
  script, no covering font = fail, not boxes. Karaoke uses real word timings when
  present. `--write-srt` alone generates the SRT.
- **caption.py --transcribe** `[--language] [--model] [--engine auto|parakeet-*|whisper*|faster-whisper]`
  — optional local STT; nothing uploaded, skill downloads no model (engine may fetch
  weights first run). `auto`: English → Parakeet, else Whisper; pass `--language`
  if speech may not be English. Name the engine used; transcript is a draft.
- **graphics.py** `--template lower-third|title|chapter|progress|countdown|bug|sticker|hook|meme [--brand] [--platform] [--keep-alpha]`
  — drawn templates, no PNG assets; shaping scripts route through libass;
  `--keep-alpha` verifies alpha survives (else used alpha fails unless `--drop-alpha`).
- **brand.json** — font/colours/logo/margin/language/shared caption look in one
  file; flags win; unknown keys refused. Write once, reuse everywhere.
- **report.py** `--after FINAL [--before] [--platform]` — self-contained HTML
  report; a missing section makes it `verified: false`, never silently shorter.
- **multicam.py** `REF CAM2 [...] [--switch "S-E:CAM"|energy] [--fix-drift]` —
  audio-aligned switching (gaps = camera 0, overlaps refused; `energy` is a proxy).
- **verify.py** `FILES [--quick]` — toolchain PASS/FAIL on user's footage; run
  first on an unseen device. **look.py** `[--tiles] [--at] [--compare] [--safe]`
  contact sheet/frames PNG — view and judge; `--safe` shades app UI zones.
- **MCP** `python3 mcp/server.py` — for other MCP hosts; here call scripts directly.

## Overlay, sync, colour, audio, export

Detail: `~/workspace/custom-skills/video/ffmpeg-scripts-overlay-audio-export-detail.md`.

- **overlay.py** `INPUT --image|--text|--video [--position] [--scale] [--start/--end/--fade] [--chromakey] [--place SRC@AT] [--keep-alpha]`
  — logo/image/title/PiP (PiP audio dropped); `--place` shows layer ranges at chosen
  times in one pass. Text size = `--font-size`; shaping scripts/colour emoji refused
  here (use caption/graphics). `--platform` margins clear safe zones.
- **sync.py** `REFERENCE SOURCE [...] [--fix-drift] [--replace-audio|--trim-second]`
  — envelope xcorr; positive offset = source started later; confidence <0.3 doubtful;
  `--fix-drift` over ~10 min; `--analyze-seconds` ≥ 4× `--max-offset`.
- **color.py** `--to-sdr|--lut F|--correct ...|--retag|--strip-dovi [--legalize] [--keep-alpha]`
  — run first on HDR/Log (rest assumes SDR BT.709). `--to-sdr` really tone-maps;
  `--strip-dovi` lossless; `--retag` relabels only, verified; `--legalize` clamps
  legal range after 4:2:0 and measures.
- **audio.py** `[--voice [light|medium|strong]] [--denoise] [--music F [--duck]] [--effects F] [--stereo|--mono|--downmix] [--replace] [--tempo]`
  — video copied. Bare `--voice` (medium) has no limiter, can clip hot sources;
  `strong` limits −1 dBFS. `--denoise-strength` = tracked floor, not amount removed.
  Ducking lowers music under speech; effects never ducked; beds checked/measured
  first. Sample-exact length beside picture. `loudness.py` after for final levels.
- **loudness.py** `[-I -14] [--tp -1] [--lra 11] [--measure-only] [--versions=...]`
  — two-pass EBU R128, written file re-measured/re-encoded until TP meets `--tp`.
  Our default use is `--measure-only` (SKILL.md loudness rule).
- **export.py** `--preset youtube|reels|tiktok|shorts|linkedin|facebook|x|youtube-hdr|youtube-av1|prores|dnxhr-*|prores4444|qtrle|vp9-alpha|hap-alpha|key-fill|h265|gif|copy [--fit] [--allow-long] [--crf|--max-mb] [--normalize]`
  — scales/pads, BT.709, faststart, trims to platform max (says so); loudness
  measured/reported, `--normalize` fixes in-command. `--max-mb` size budget (x264,
  two-pass, measured); `copy --repair` remuxes damaged files; alpha presets refuse
  no-alpha sources; `--list` prints presets; still refused.
- **proxy.py** `[--width 640|--scale] [--quality 30]` — preview proxy, never wider
  than source, HDR stays HDR.

## Detail Files

Full semantics by tool group; open with `muse.read` before a non-trivial run.

- `~/workspace/custom-skills/video/ffmpeg-scripts-common-thresholds-detail.md` —
  common flags in full (`--json-brief`, `--plan`, `--hw`, `--codec`/`--quality`,
  refusals, `diagnostics`, `--dry-run` measurement), the verdict threshold
  table with constants, delivery-target rules.
- `~/workspace/custom-skills/video/ffmpeg-scripts-cut-fit-detail.md` — probe, cut
  (smart cut, snap beats, VFR guard, joins), fit, crop, cropdetect, deinterlace,
  denoise, redact, sphere, straighten, insert, background, reverse, stabilize, sequence.
- `~/workspace/custom-skills/video/ffmpeg-scripts-timeline-detail.md` — waveform/
  audiogram, freeze, pad, speedramp, loop, broll, metadata/auto-chapters, grid,
  silence (margins, sentence flags, timemap, filler lists), join (copy rules, list,
  silent inputs).
- `~/workspace/custom-skills/video/ffmpeg-scripts-render-check-detail.md` — render
  (project stages, plan execution, cache, timeline export), delivery templates and
  safe zones, scenes/beats.
- `~/workspace/custom-skills/video/ffmpeg-scripts-check-batch-detail.md` — check
  (content, compare, levels), batch (cache, jobs, watch).
- `~/workspace/custom-skills/video/ffmpeg-scripts-caption-graphics-detail.md` —
  transcribe engines/routing, MCP, graphics (alpha, text rendering, emoji),
  brand.json, report, multicam, verify, look, caption (fit-size, margins, wrapping,
  phrase rules, multi-language mux, fonts, karaoke).
- `~/workspace/custom-skills/video/ffmpeg-scripts-overlay-audio-export-detail.md` —
  overlay (PiP, chromakey, place, alpha), sync, color (HDR, LUT, retag, legalize),
  audio (voice chains, ducking, dynamics, sample-exact length), loudness
  (versions, true-peak retries), export (presets, alpha, key-fill, repair, max-mb), proxy.
