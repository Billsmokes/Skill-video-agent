# ffmpeg-skill scripts — render, delivery templates and scenes (detail)

Open before running render (project, plan, cache, timeline export, delivery templates) or scenes, when flags, result keys, refusals or edge cases matter. Check and batch are in `ffmpeg-scripts-check-batch-detail.md`. The short form is in `ffmpeg-skill/references/scripts.md`.

### render.py — the whole edit in one project.json
```
render.py --init project.json                # starter file
render.py project.json [--fast] [--dry-run] [--stop-after STAGE] [--work DIR --keep]
render.py project.json --cache DIR [--from STAGE]    # reuse identical stages from a previous run
render.py plan.json [--audit-log FILE]       # execute a plan written by <tool> --plan plan.json
render.py project.json --export-timeline edit.fcpxml|edit.edl|edit.otio   # the cut for an editor, nothing rendered
render.py project.json --intermediate-preset medium   # the stages' own encoder preset instead of superfast
```
A real render first runs its own dry run; when that is refused because a stage needs a filter or an
encoder this build lacks (`filter_missing`, `encoder_missing`), the real run is refused with the dry
run's document before the first stage encodes, not after the stages before it (`waveform.py` with a
title or captions does the same).
A `captions` block with `text` (a cue file) delivers the SRT the captions stage generates as
`<output>.srt` beside the output (`caption_srt`), guarded with the output before the first stage;
it is not delivered (a `caption_srt_not_delivered` skip) when the stage came from `--cache` or the
export trimmed the delivery. A Ctrl-C while a stage that writes the delivery runs (the export)
names a file it had already written there as kept, unverified; a file that was there before and
that the stage left alone is not claimed, and the work directory's files are not called kept when
the directory goes at exit. A stage's `--cache` key also covers the logo and font file its
`--brand` file names.
`--intermediate-preset` (2.15; default `superfast` since 2.16, `veryfast` in 2.15): when the project has an export stage that
re-encodes (any preset but `copy`) and the run goes that far (no `--stop-after` before it), the
stages before it that encode with x264 or x265 (clips, fit, join, silence, captions, graphics,
overlays, audiogram; x265 on the HDR path) encode with this preset instead of `medium`. export.py re-encodes their output and its own
preset sets the delivered quality, so the earlier `medium` passes cost time the file does not
keep: a 30 s 1080p reels render took 41.7 s instead of 51.8 s on FFmpeg 8.0.1 (SSIM 0.997
between the two deliveries); `superfast` (2.16) took it to 30 s from veryfast's 33 s on 8.0.1, the
same time on 6.1, at the same quality. `medium` restores the stages' default; `--fast` still overrides
everything; a stage given its own `--preset` keeps it. The result names it as
`intermediate_preset` (`null` when not applied).
`--export-timeline FILE` (2.1) writes the project's cut as an editor timeline instead of
rendering it: `.fcpxml` (FCPXML 1.10: Final Cut Pro, DaVinci Resolve), `.edl` (CMX 3600:
Premiere, Resolve, Avid) or `.otio` (OpenTimelineIO JSON: Resolve natively, others through
OTIO's adapters). Clips keep their in/out and speed (an M2 line, a `timeMap`, a
`LinearTimeWarp`); `transition` becomes a cross dissolve centred on each cut, trimmed so the
timeline is exactly as long as `join.py`'s crossfade would render it; `audio.music` is its own
track; inline `chapters` are markers. Times take the render's own grammar (`"0:05"`,
`hh:mm:ss:ff` at the source's fps; an `out` past a source's end ends at it, as the render
cuts it, with a note; a chapter metadata.py would refuse is refused). Source positions count
from each source's start timecode at its own frame rate (EDL source timecodes, drop-frame
where the source's is; the FCPXML asset's `start`; OTIO's `available_range`), so a conform
finds the frames (3.1.6). The sequence is the project's `frame` sized by
fit.py's rule (`{aspect 16:9, width 1920}` is 1920x1080; an aspect alone takes the export
preset's size when the preset has that aspect; an aspect fit.py refuses, such as `16/9`, is
refused unless the project's own `fit.aspect` replaces it in the render), with the project's
`fit` object's aspect, mode, sides and rate in place of the frame's where it gives them, as
the render's fit stage takes them, for one clip or several (#526). A clip of another
aspect gets its spatial conform in FCPXML (`adjust-conform`: `fill` for `frame.fit: crop`,
`fit` for pad); EDL and OTIO cannot state one. Everything else in the project -- captions,
graphics, overlays, the silence cut, fit, a reframe the format cannot state (and `blur`'s
background), audio processing, loudness, export -- is listed in the result's
`timeline.not_exported` and on stderr, never dropped silently. Media paths are absolute file URLs to the sources, nothing is
copied or encoded, and the existing-output rule applies (`--overwrite` to replace). The
timeline follows the project's numbers exactly; a render of the same project can come out a
few frames longer, because `join.py` offsets its crossfades by each part's container duration,
audio included.
A plan is a single tool's dry run as an artifact: `cut.py in.mp4 --start 2 --end 8
--plan cut.json` writes `{plan_version, tool, argv, inputs (path, size, sha256 of
head+tail), unbound_inputs, commands, output, verify}` and runs nothing
(`unbound_inputs`: inputs that did not exist yet, so carry no fingerprint).
`render.py cut.json` re-fingerprints the inputs (refusing, `kind: input`,
`error.reason: plan_inputs_changed`, if any changed since the plan: every input's
`{path, status, expected, actual}` -- `actual` `"missing"` for a file that is gone --
plus `plan_sha256` and `checked_at` are in `error.details`, and one JSON line goes
to `<plan>.audit.jsonl`, or to `--audit-log FILE`; a log that cannot be written is
a `diagnostics.warnings` entry, never the failure, and a `--dry-run` writes none),
runs the tool with the planned argv, then the verify steps (probe; `check`
for a `--platform` or a platform export preset; add `"content": true` to a check
step for the black/frozen/silence rows), and reports `plan`, `plan_sha256`, `tool`,
`tool_result`, `check` and `unbound_inputs` (each also a `diagnostics.warnings`
entry: nothing checked those files). Show the plan to the user, get the yes, execute:
one round trip instead of re-deriving the command.
Render's `verified` is every stage's: each stage's own verification steps (beyond
its intermediate's probe) are in the result's `verification`, tagged with `stage`,
and each stage's notes are in `notes`, prefixed with its tool -- an export that
misses its platform loudness leaves the render `completed` with `verified: false`
and the note naming the fix. `"check": {"platform": ...}`, `{"content": true}` or
both run `check.py` after the last stage (content alone: the black/frozen/silence
rows, youtube's spec assumed, as `check.py --content` without `--platform`); under
`--dry-run` the check is a `check_dry_run` entry in `diagnostics.skipped`.

`"export": {"preset": "reels", "normalize": true}` forwards `export.py --normalize`
so the rendered file meets the platform's loudness without a separate pass. Since
1.9.0 it is on by default when the preset is a platform's (`youtube`, `youtube4k`,
`youtube-hdr`, `youtube-av1`, `reels`, `tiktok`, `shorts`, `x`, `linkedin`, `facebook`:
`export.PLATFORM_OF`) and the project has no `loudness` stage; `"normalize": false` opts out.

`"audio": {"stems": {"dialogue": -2, "music": -18, "effects": -24}}` names one
level per element of the mix: `dialogue` is the main track's gain, `music` the
bed's level, `effects` the level of the third file `"audio": {"effects":
"sfx.wav"}` adds (never ducked). Each maps to the flag of the same meaning
(`--gain`, `--music-volume`, `--effects-volume`); an explicit flag next to a
stem wins, and a stems level with no file to apply it to (`effects` without
`"effects"`, `music` without `"music"`) is refused, `kind: input`.
`"audio": {"voice": "light"|"medium"|"strong"}` picks the voice strength
(`true` is `medium`).

An `overlays[]` entry draws one of `"logo": true`, `"image"`, `"text"` or
`"video"` (#326: a picture-in-picture or green-screen layer, `overlay.py
--video`), with `position`, `scale`, `opacity`, `start`, `end`, `margin`,
`platform` (and `fade`, `box`, `font*` for the still/text kinds) mapping to
overlay.py's flags. `scale` is the layer width in px for a logo, image or
video (`"scale": 480` is 480 px of the delivered frame, because the stage
runs after `fit`). A text entry's size is `font_size`; `scale` on a text-only
entry is refused (`kind: input`) rather than drawn at the default font size.
`"chromakey": "0x00ff00"`, `"chromakey_similarity"` and
`"chromakey_blend"` key a colour out of the video layer. A template's
safe margins apply as they do to a logo. Also refused before the
first stage: `video` together with `logo`/`image`/`text` in one entry (a
logo, image and text together still draw the first of them, as before), a
`chromakey*` key without `video`, `chromakey_similarity`/`_blend` without
`chromakey`, and a layer file that does not exist (under `--dry-run` too: no
earlier stage writes it). The layer's content is in the stage's `--cache`
key, so replacing the file re-runs `overlays` and what follows it; paths are
relative to the project file; `--export-timeline` lists the layer under
`not_exported`.

`"chapters"` is a chapters file path, or an inline list of `{"at": TIME,
"title": STR}`; it runs `metadata.py` on the delivered file as the last stage
before `check`, so the markers are in the file that ships (streams copied). The
entries and the file path are validated before the first stage runs, and the
stage plans its `metadata.py` command under `--dry-run`/`--plan` like every
other stage, so the plan lists `chapters` and the run does the same work. An
inline title is one line: a line feed, carriage return or NUL in it is refused
(`kind: input`), since the chapters file holds one `TIME TITLE` line per chapter
and FFmpeg ends a title at NUL. Under `--dry-run` the list is written to a
temporary file, not into the work directory.

**`--stop-after export`** stops once the delivery is written: the chapters and
check stages do not run (and their sections are not read). **Without an export
stage** the delivery is the last stage's file copied as it is (`.mp4`, or the
audio container of an audio-only output), so an output named for another
container (`.webm`, `.mkv`) is refused, `kind: input`, before the first stage
when the copy is certainly an intermediate and at the copy otherwise (a single
uncut clip that no stage touches is its source, copied as it is); `.mov`,
`.m4v`, `.m4a` and `.3gp` are the MP4 family and are accepted.

**The work directory.** Without `--work`, each run makes a new
`<output>_work_<pid>_<random>/` beside the output and removes it at exit (kept
with `--keep`, or by a `--stop-after` preview whose output is in it). `--work
DIR` is used as given and never emptied; a stage file an earlier render wrote
there, still unchanged (size, mtime, inode: `DIR/.ffskill-render-stages.json`
records them), is replaced without `--overwrite`, while any other existing file
is refused as before. A `--dry-run` writes nothing there and removes a `--work`
directory it had to create.

**`--cache DIR` (1.17)** reuses the artifact of a stage that already ran with
exactly the same arguments and the same inputs. Opt-in only: **there is no
default cache directory** — one appearing on someone's disk unasked would
contradict this tool's "a plan leaves nothing behind" posture. The key is a
sha1 over the stage name, the tool, its arguments (every existing path replaced
by its content hash), the input hashes, the **forwarded** flags (`--fast`,
`--overwrite`, `--timeout`; render.py has no `--codec`), the GPU setting (`--hw`/`--no-hw`,
`FFMPEG_SKILL_HW`), the output's extension, and **the ffmpeg
build banner, the skill version and the contract version**. `--fast` matters as
much as any of them: it rewrites every child's preset to `veryfast`, so without
it in the key a `--cache --fast` draft would be served back to a later run that
asked for the delivery. The banner rather than `major.minor` because two 7.1.x
builds with different libx264 produce different bytes from the same command. Those last three are in the key deliberately: a
different build simply *misses* rather than being asked to trust a file it did
not write, and a stage whose implementation changed cannot serve back an
artifact the old one produced. Each entry is `DIR/<key><ext>` plus a
`DIR/<key>.json` sidecar (stage, versions, creation time, size, seconds). A hit
hardlinks the artifact into the work directory, or copies it where the
filesystem will not link — never moves it, since the cache has to outlive the
run's own cleanup. A miss is work to do, not an error, but never a silent one:
`cache.miss_reasons` says why each stage missed (`not_cached`, `sidecar_missing`,
`artifact_missing`, `sidecar_corrupt`, `artifact_truncated`, `no_output_path`, and
`destination_not_owned` when the file already at a stage's path in `--work` is not one this
render wrote: the stage runs and refuses it by its own overwrite rule), and a
damaged entry (`sidecar_corrupt`, `artifact_truncated`) is also a
`cache_entry_damaged` warning and a line in `DIR/.ffskill-audit.jsonl`. A sidecar keeps
the stage's `verified`, `verification`, `notes` and `diagnostics`, and a hit replays
them, so a cached stage counts toward the render's `verified` as a live one does. A
store that fails is a `cache_store_failed` warning (the run is unaffected). The key is made
again when the stage ends: a stage whose inputs (a `--brand` file's logo or font included)
changed while it ran stores nothing, a `cache_inputs_changed` skip (#540); a change undone
before the stage ends is not seen.

A stage whose flags changed misses the cache, so editing the captions block (for
example to `"fit_size": "off"`) re-runs captions and everything after it and
serves the earlier stages from the cache. A file is keyed by its name, size,
modification time (in nanoseconds; in whole seconds up to 3.8.4) and
first and last MiB, the batch cache's key (`batch.file_key()`); a file whose
mtime was set back to the old value keeps its key. The chapters file an inline
`chapters` list is written to is new every run, so it is keyed by its content
instead, and the chapters stage hits when the delivery under it is the cached
one (an export served from the cache; a delivery copied without an export stage
is a new file, and misses).

`stages_done` is unchanged: a cached stage is still a stage that happened.
Nothing is written under `--dry-run`, which instead reports `cache.would_hit`.
Result: `cache.dir`, `cache.ffmpeg`, `cache.hits`, `cache.misses`,
`cache.miss_reasons`, `cache.saved_seconds`, `cache.entries`. `--from STAGE` starts at that stage and
takes every earlier one from the cache; without `--cache`, or when an earlier
stage is not there, it refuses (`kind: input`) rather than quietly re-encoding
what it promised to skip. An unwritable cache directory is `kind: output`.

`"snap": {"to": "beats", "tolerance": 0.12, "min_confidence": 0.5, "source":
"music.mp3"}` at the project root (or inside one clip) forwards `--snap beats`
to the clip cut for every clip that has `in`/`out`; the measured grid comes back
in the render result's `snap`. A project without `"snap"` builds the command
line 1.16 built.

Stages: clips (cut, optional speed) → join (transition) → silence → fit →
captions → graphics → overlays → audio → loudness → export → chapters → check. Keys mirror the
CLI flags of each script (see the docstring); a key `render.py` does not read -- at
the top level or in any stage/clip object -- is refused (`kind: input`) naming the
key and the nearest valid one, never silently ignored. Use it whenever an edit has
more than two steps or the user is likely to ask for changes: edit the JSON,
re-render, and the result is reproducible. `--dry-run --json` prints the
complete command plan for review.

### Delivery templates — one command per destination (1.14)
```
render.py --template tiktok INPUT [--cues cues.txt | --srt subs.srt] [--logo logo.png] [--title "..."]
          [--brand brand.json] [--chapters chapters.txt] [--image cover.png] [--fit crop|pad|blur] [-o OUT]
render.py --template all INPUT ...        # or a comma list: one delivery per destination + <stem>_pack.md
render.py --list-templates                # the table below, from the running install
render.py --template tiktok INPUT --write-project project.json    # fill it, edit it, render it later
```
A template is a `render.py` project shipped in `templates/<name>.json` with `$INPUT`, `$OUTPUT`,
`$CUES`/`$SRT`, `$LOGO`, `$TITLE`, `$BRAND`, `$CHAPTERS` and `$IMAGE` placeholders. Filling it substitutes
what the run was given and **drops any block whose placeholder has no value** — no `--logo` means
no overlay stage at all, not an overlay of nothing. The filled project then renders through the
normal stages, so `--dry-run --json`, `--stop-after` and the work directory behave as always. An
unknown name is refused (`kind: input`) with the list. Output defaults to
`<input>_<template>.mp4` **next to the input** (`.m4a` for an audio-only destination such as
`podcast`) — the same rule for one template and for a pack. A pack writes each destination as
`<input>_<template>.<ext>` and the table as `<input>_pack.md` in the **directory of** `-o`:
`-o packs/talk.mp4` writes into `packs/`, and `-o packs` into the folder that holds `packs`
(the file name in `-o` is not used).
Alias spellings are accepted everywhere one name is: `youtube-shorts`/`yt-shorts` = `shorts`,
`yt` = `youtube`, `instagram`/`ig` = `reels`, `twitter` = `x`, `fb` = `facebook`
(`check.py --platform`, `export.py --preset`, `caption.py`/`graphics.py`/`overlay.py
--platform`, `look.py --safe`, `render.py --template`).

**Caption size on the template path (1.17.1).** A template's caption `size` and
`margin` come from the delivery table, not from a literal in the JSON, so the
filled project also states `"fit_size": "on"`: a size nobody asked for must not
switch off the size fitter the way a stated `--size` does (before 1.17.1 a long
cue was split across two consecutive cues on every `--template` run). A template
file that states its own `fit_size`, and a `--brand` whose caption block states a
size, both win. A project may state the policy itself — `"captions": {"fit_size":
"auto"|"on"|"off", "min_size": N, "fit_size_scope": "file"|"cue"}` — and
`"fit_size": "off"` renders the captions 1.17.0 rendered, byte for byte. The
render result carries the caption stage's own block as `caption`.

Under `--dry-run` a pack prints every child's planned commands and its table reads `planned`
with no size or duration: nothing was encoded, so nothing is reported as verified. `--chapters`
reaches a pack's audio destination like it does the single-template form. `--stop-after`,
`--cache`, `--from`, `--work`, `--keep` and `--export-timeline` apply to one render and are
refused with a pack; `--audit-log` is handed to every destination.

Each template's frame, duration limit, loudness target and safe zones come from the one delivery
table (`scripts/_platforms.py`). Safe zones are the fraction of the frame the app's own UI covers;
the template places captions, graphics **and the `--logo` overlay** clear of them, and
`caption.py --platform`, `graphics.py --platform` and `overlay.py --platform` apply them to a
hand-built step:

| template | frame | max duration | loudness | safe top | safe bottom | safe left | safe right |
|---|---|---|---|---|---|---|---|
| `tiktok` | 1080x1920 (9:16) | 600 s | -14 LUFS / -1 dBTP | 0.10 | 0.22 | 0.05 | 0.14 |
| `reels` | 1080x1920 (9:16) | 90 s | -14 LUFS / -1 dBTP | 0.08 | 0.20 | 0.05 | 0.12 |
| `shorts` | 1080x1920 (9:16) | 180 s | -14 LUFS / -1 dBTP | 0.06 | 0.18 | 0.05 | 0.12 |
| `youtube-shorts` | 1080x1920 (9:16) | 180 s | -14 LUFS / -1 dBTP | 0.06 | 0.18 | 0.05 | 0.12 |
| `youtube` | 1920x1080 (16:9) | 43200 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |
| `x` | 1280x720 (16:9) | 140 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |
| `linkedin` | 1080x1080 (1:1) | 600 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |
| `facebook` | 1920x1080 (16:9) | 14400 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |
| `podcast` | audio only | — | -16 LUFS / -1 dBTP | 0.00 | 0.00 | 0.00 | 0.00 |
| `audiogram` | 1920x1080 (16:9), or `--platform` / `--image` | 43200 s | -14 LUFS / -1 dBTP | 0.05 | 0.05 | 0.05 | 0.05 |

`podcast` is audio: silence trim, −16 LUFS / −1 dBTP, chapter markers when `--chapters` is given,
and `check.py --platform podcast`. `--template all` renders `tiktok, reels, shorts, youtube, x,
linkedin, facebook` (not the audio template, not the `youtube-shorts` alias) into
`<stem>_<platform>.mp4`, runs each platform's check and writes `<stem>_pack.md` with one row per
destination; `report.py --pack <stem>_pack.md` renders that table (and refuses a file whose first
table has other columns) as a single HTML page. A pack
whose destinations did not all pass exits non-zero with the per-destination rows in `pack`.

`audiogram` (1.16) is the one-call form of the podcast-to-video job: an `audiogram` stage runs
**first** (it makes the picture the rest of the chain works on, through `waveform.py --image`),
then captions, a `--title` lower third (graphics, as the youtube template draws it), loudness,
export and check, with `--brand` reaching the audiogram, caption and graphics stages. It needs `--image` (a local file) or a `background`
colour in the project — this skill fetches nothing and invents no cover art; `--template
audiogram` without `--image` is refused before anything runs, and a project with an `audiogram`
and more than one clip is refused (it is drawn from one audio source) — and it is
deliberately **not** part of `--template all`, whose destinations all assume a source that
already has a picture.

### scenes.py — scene changes and highlight candidates
```
scenes.py INPUT [--threshold 10] [--min-scene 1] [--highlights N [--target SECONDS] [--max-scene 15] [--edl picks.txt]] [--sheet scenes.png] [--json]
scenes.py INPUT --beats [--beat-step 0.01] [--beat-range 60-200] [--min-confidence 0.5] [--json]   # INPUT may be audio-only
scenes.py INPUT [--shots] [--audio-peaks] [--speech] [--json]
```
Lists scenes with audio energy, the loudest moments, and (with
`--highlights`) proposes N ranges that add up to `--target` seconds, biased to
the loudest window of each scene; each range lies inside its scene (it starts at the cut or on
the 0.5 s grid after it, to the hundredth rounded inward). Review the sheet + JSON, adjust the EDL, then
`cut.py --segments`. Cut detection is a one-frame spike test (benchmark on
hard cuts between real single takes: precision 0.95, recall 1.00 at the default
threshold; raise `--threshold` to 12 for 0.98 precision at 0.94 recall).
Dissolves and very slow fades are not cuts and will be missed. Highlights are
a proposal engine, not a judgement of content: tell the user what it picked
and why (energy, scene length).

**`--beats` (1.17)** measures the music's beat grid and reports it:

```json
"beats": [0.0, 0.5, 1.0, ...],            // 25 of them over a 12 s click track
"beat_grid": {"tempo_bpm": 120.0, "interval": 0.5, "confidence": 0.997,
              "supported_beats": [0.0, 0.5, 1.0, ...],   // the 24 an onset marks
              "phase": 0.0, "onsets": 24, "supported": 24, "unsupported": 1,
              "method": "rms-flux-autocorrelation", "step_s": 0.01,
              "range_bpm": [60, 200], "usable": true}
```

Method: onset strength as the half-wave-rectified first difference of
`log(envelope)`, peaks above `median + 1.5·MAD` over a ±1 s window with a 60 ms
refractory gap, tempo from the autocorrelation of the onset signal inside
`--beat-range` with its half and double checked, phase chosen to catch the most
onset strength. `confidence` is half how far the winning lag stands above the
other lags (in standard deviations) and half the fraction of onsets that land
on the grid. With `--beats` the file is decoded once, at 22050 Hz, and the
`supported + unsupported == len(beats)` always, and `supported_beats` is that
supported subset — the list `cut.py --snap beats` moves onto.

**Audio-only input and timing (after 3.2.0).** INPUT may be a WAV, FLAC, MP3 or any
file with no video stream: no scene detection runs, the file is one scene from 0 to
its duration, and the document carries `"audio_only": true`. `--beats`,
`--audio-peaks`, `--speech` and `--highlights` measure the sound; `--sheet` and
`--shots` need a picture and are refused (`kind: input`). Three things set how close
the grid is to the music, each of which was off by tens of ms before:
`beat_grid.step_s` is the envelope's real step (220 samples at 22050 Hz = 9.977 ms
for `--beat-step 0.01`; timing it as 10 ms stretched every time by 0.23 %, 68 ms over
30 s); the tempo and phase are refitted by weighted least squares to the strongest
onset at each grid point, so a tempo between two envelope steps (90 BPM = 0.6667 s)
is not rounded to one (0.67 s, 3.3 ms a beat); and each onset is placed on the
decoded samples (`onset_refinement: "pcm-window-ratio"`) instead of at the start of
its 10 ms block. A grid point within 10 ms before 0 s is the beat at `0.0`; one further before is not reported (it would make `0.0` a snap target the grid does not mark). Measured on
synthetic click tracks at 90 and 120 BPM (first click at 0, 0.137 and 0.25 s): every
beat within 1 ms on WAV/FLAC, 9 ms on MP3 (the encoder's pre-echo), 6 ms through AAC;
the test holds every click to 20 ms.

The 0.5 s scene envelope is derived from that same 22050 Hz pass rather than a second 8 kHz decode.
One consequence worth knowing: `scenes.py X --json` and `scenes.py X --beats
--json` report very slightly different `audio_rms`/`audio_peak` figures for the
same file, because the two envelopes are built from PCM at different rates. The
scene boundaries and their ranking are unaffected; only the fourth decimal of
the level moves. `--beats` also holds ~2.75x the samples in memory, which is
worth knowing on a feature-length input.

**A beat grid is a measurement of the music's periodicity, not of where a cut
belongs.** A low confidence means the audio has no steady pulse — speech,
ambience, rubato — and the skill will not snap to a grid it cannot measure.
`scenes.py` is the analysis tool, so it *reports* a weak measurement
(`usable: false`) rather than refusing it; refusing belongs to the tools that
would change a file on the strength of it (`cut.py --snap beats`). `--edl` with
`--beats` is unchanged: beats are never written as an EDL, because a beat is
not a cut. No audio stream is a `kind: input` refusal.

**`--shots`, `--audio-peaks`, `--speech` (1.18)** are three independent
measurements that combine with each other and with `--beats`/`--highlights`:

- `--shots` labels each already-detected scene `static`/`pan`/`motion` by a
  lightweight block-matching optical-flow proxy (frames decoded at 4 fps,
  48x27, no external dependency), reporting `shots: [{start, end, label,
  flow_magnitude}]`. A shot too short to sample two frames is `static` with
  `flow_magnitude: 0` — there is nothing to measure motion between. A proxy,
  the same spirit as `--rank-by`: it reports what a coarse block match saw,
  not what is interesting about the shot.
- `--audio-peaks` reports loudness peaks as measured dBFS: `audio_peaks_db:
  [{time, level}]`. This is a new key, kept separate from the pre-existing
  (always-on) `audio_peaks` list, whose entries are an unrelated unitless RMS
  figure used for `--highlights` scoring — a different unit needed a
  different key so `audio_peaks`'s meaning does not change underneath a
  caller reading it since 1.0.
- `--speech` reports a per-second zero-crossing-rate ratio,
  `speech: [{time, speech_music_ratio}]` — speech's rapid consonant
  transients raise the zero-crossing rate; sustained tones (music, room
  tone) cross zero at a steadier rate. `1.0` means "typical for this file's
  own median," not an absolute threshold. This is a measured number, not a
  speech/music classification — nothing here decides which stretch is which.
