# ffmpeg-skill contract — alpha-path keys, font_used, ASR and ffmpeg failures (detail)

Detail for `ffmpeg-skill/docs/contract.md`: alpha-path keys beyond `export.py`, the post-2.10.11 "nothing happens silently" keys (`font_used` etc.), `--transcribe` refusal reasons, ffmpeg failure classes and pre-checks, the `check.py` subtitles row, and the MCP `audio.voice` boolean. Open for alpha, font, transcription or ffmpeg-failure results.

Keys added for the alpha path beyond `export.py` (additive; the `alpha` step on an alpha source without `--keep-alpha` is the one change to an existing run, see below):

| key | tool | what it holds |
|---|---|---|
| `alpha_codec`, `alpha_mode`; step `alpha` | `color.py --correct/--lut --keep-alpha`, `graphics.py --keep-alpha`, `overlay.py --keep-alpha`, `background.py --transparent` | `alpha_codec`: the alpha line written (`--alpha-codec prores4444` (default), `qtrle`, `png`, `vp9`; the output must be a container that holds it, `.mov`/`.mkv`, `.mov` for qtrle, `.webm`/`.mkv` for vp9). `alpha_mode`: `straight` or `premultiplied` (`--alpha-mode`). The line keeps the source's colour tags and converts no matrix, as `--codec prores` does (an RGB source that is neither HDR nor BT.2020, on a `prores4444`/`vp9` line has no matrix to keep: it is converted to BT.709 and tagged so; an HDR or BT.2020 one is not: FFmpeg's own conversion makes its YUV, as before); `--codec` and `--keep-alpha` together are refused, and `--hw` leaves the line on the CPU. `alpha` step: `written {codec, pix_fmt, alpha_plane}` read back, `frames {expected, measured}`. `color.py`: the alpha is split off before the grade and merged back, so the written alpha must equal the source's frame by frame within 2 of 255 (`comparison {ok, paired, worst_delta, worst_frame}`). `graphics.py`/`overlay.py` (`property: alpha_at_least_source`): drawn layers add coverage, so every written frame's alpha must be at or above the source's within 2 of 255, the stream must store an alpha plane, and the output must not have turned opaque in every frame the source was transparent in (`reason`: `alpha_below_source`, `no_alpha_plane`, `opaque_everywhere`). `background.py --transparent`: every frame's alpha read back as 0 (`provenance: specification`). `--keep-alpha` on a source with no alpha plane is refused (`kind: input`) |
| `alpha_dropped`; step `alpha` with `reason: alpha_dropped` | `color.py --correct/--lut/--to-sdr` (and `--retag` when its copy falls back to a re-encode), `graphics.py`, `overlay.py` without `--keep-alpha` | on a source whose alpha is used (a frame below opaque; measured, streamed frame by frame, only when the source stores an alpha plane or a palette, so an opaque source runs and reports exactly as before; a stored plane whose alpha cannot be read counts as used and a kept step on it fails with `reason: source_alpha_unmeasured`; a VP9 source or layer with alpha needs the libvpx-vp9 decoder, `error.reason: decoder_missing` without it): the output's opaque line drops it, so the `alpha` step fails (`attribution: artifact`, a `hint`, an `alpha_dropped` warning) and `verified` is false. `--drop-alpha` says an opaque output is wanted: no step, `alpha_dropped: true` and a note. An `overlay.py --video` layer with alpha keeps it: a VP9 one is decoded with libvpx-vp9, an RGB one (qtrle, PNG) is converted to BT.709 with its alpha plane |

Per-tool keys added after 2.10.11 ("nothing happens silently"), all additive:

| key | tool | what it holds |
|---|---|---|
| `font_used` | `overlay.py --text`, `graphics.py`, `caption.py` burn mode, `grid.py --label auto` | the font face the text was drawn with: `{asked, file, family, how, substituted, via?, fonts_dir?}`. `file` and `family` name that one face: drawtext (`overlay.py`, `graphics.py`, `grid.py`) draws every glyph from it (a glyph it lacks is its missing-glyph box), while libass (`caption.py`) draws a glyph it lacks from another face, which is not recorded. `how`: `font_file` (the caller's file), `script` (picked to cover the text's script), `resolved` (the asked family resolved to a file by `fc-match` or the Windows Fonts folder; for libass, the file fontconfig picks for the family), `by_name` (no file resolved: ffmpeg or libass look the family up themselves, `file` null), `fonts_dir` (`caption.py`: `--fonts-dir` holds the asked family, read with `fc-scan` among the folder's own files, not its subfolders, matched as libass matches a name: the family (name ID 1), or the full name of a TrueType face or the PostScript name of a CFF or Type 1 one. `file` names the folder's face in exactly the asked style (upright, weight 400, or 700 with `--bold`), or the face whose full or PostScript name was asked: libass takes such a face first, and an installed copy that ties is the same family and style, so the face drawn may be that installed copy. `file` is null, with a note, when the folder holds the family only in other styles (libass picks among those and the installed faces by its own scoring; not measured) or when the folder could not be read. A folder with no face of that name is reported as a run without `--fonts-dir` reports it, with `fonts_dir` still named (#531): `resolved` with `substituted: true` only when the file fontconfig picks is another family (an installed family resolves to its own file, `substituted: false`), `by_name` on Windows, where libass is given the family by name), `ass_styles` (`caption.py --ass`: the file's own styles name the fonts). `substituted: true` -- the file is not the asked family (a Windows machine without it gets a CJK system font or Arial; fontconfig answers every name) -- is also a `font_substituted` fallback |
| `windows`, `windows_failed` | `cropdetect.py` | the sampled windows and how many ffmpeg could not decode (skipped; a `cropdetect_windows_failed` warning when above 0). Every window failing stays a `kind: ffmpeg` failure |
| `drift_skipped_reason` | `sync.py --fix-drift` (top level for one SOURCE, and in each `sources` entry) | why the drift correction was not applied: `too_short` (no tail window far enough from the head) or `low_confidence` (the tail did not correlate); `null` when it was. Also a `drift_correction_skipped` entry under `diagnostics.skipped` |
| `ass_shifted`, `ass_unshifted`, `ass_malformed` | `caption.py --ass` (inside `caption`) | with `--offset`: the Dialogue lines moved, and those whose timestamps could not be read (copied as they were); every run: Dialogue lines that could not be read (too few fields, an unreadable start/end) and are not counted as cues. A count above 0 is a warning |
| `matched_untimed`, `matched_too_long` | `silence.py --filler` (inside `filler`) | listed words that were not cut: no usable timing in the transcript (also a `filler_words_untimed` warning), or longer than a filler (`FILLER_MAX_WORD`, a held vowel) |

`caption.py --transcribe` and `silence.py --transcribe` (with `--filler` or a sentence flag): when a local speech engine ran
and produced no cue (for `--filler`: a Whisper transcript with no text at all; text without word
timings is a build without them, refused as such), the refusal is `"<engine> found no speech in
<input>"` with `kind: input`, `reason: "no_speech"` and `engine` in the failure document (the
three ASR reasons below are in `error.reason` too, with `error.details`) — distinct from the "no local
speech-to-text engine found" refusal, which now only means no engine was found. When `--engine
auto` found engines and none transcribed, the refusal is `kind: input` with `reason:
"engine_failed"` (one ran and failed) or `"english_only"` (the only engines found were Parakeet
engines auto passed over for a language that is not English), `engine` (the first one it names)
and `engines: [{engine, reason, detail}]`, where `detail` carries an engine's own error line. A
named `--engine` that is not installed is `kind: missing_tool`; one that is installed and failed
is `kind: input`, `reason: "engine_failed"`, with `engine` and `detail`. Since 3.1.0 the "no local
speech-to-text engine found" refusal itself is `kind: missing_tool` with `reason:
"asr_engine_missing"` (it was `kind: input`): a missing dependency, like a named engine that is
not installed.

An ffmpeg run that fails keeps `kind: ffmpeg` and exit code 1, and since 3.1.0 carries
`error.reason` and a `hint` when ffmpeg's own message names a cause a caller can act on
(`_common.runner.FFMPEG_FAILURE_CLASSES`): `disk_full` ("No space left on device"),
`encoder_missing` and `filter_missing` (`details.name`; the build lacks it, `doctor` says how to
get one that has it), `input_incomplete` ("moov atom not found": a cut-off recording or an
unfinished copy, which `--repair` cannot rebuild) and `input_unreadable`. After 3.8.4 an ffmpeg
command a tool runs through `run()` that names an encoder (`-c:v`/`-c:a`/`-c:s` and their
spellings, after the last input, for a stream kind the output keeps: not one `-an`/`-vn`/`-sn`
drops or no input file carries) or a filter (`-vf`, `-af`, `-filter:v`, `-filter:a`,
`-filter_complex`, `-lavfi`) the build's own list lacks is refused with that same `kind`, `reason`
and `details.name` before ffmpeg runs, under `--dry-run` too
(`_common.runner._check_build_components()`). Not checked: a measurement pass run through
`run_analysis()` (`loudness.measure()` and its loudnorm filter, for one: a pass that reports its
own failure carries ffmpeg's `reason` after the run, `ffmpeg_failure_extra()`), a VideoToolbox encoder,
a `-filter_complex_script` or lavfi input, an explicit `-map` selection, and any command when the
list could not be read (that refuses nothing). A tool that copies the
source's subtitle and data streams retried the whole encode without them after any failure; it
now retries only when the source has such a stream and the failure is none of these.

`check.py` also gains an informational `subtitles` row on **every** platform:
`PASS` when every soft subtitle stream carries a language tag, `WARN` when one
does not (or when there are none). Like `channels` and `chapters` it is never
counted in `failed` — no platform refuses a delivery over it.

The MCP `audio` tool publishes `voice` as `{"type": "string", "enum": ["light",
"medium", "strong"]}`. A client that still sends the 1.12 boolean `{"voice":
true}` keeps working: `true` emits the bare `--voice`, which is `medium` — the
chain the flag has always produced. Send the string when you can; the boolean
is accepted at runtime and means `medium`.
