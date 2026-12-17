# ffmpeg-skill execution contract

`ffmpeg-skill contract --json` (or `python3 scripts/_contract.py --json`) prints a
machine-readable description of this skill: which tools exist, what each needs, takes
and writes, how its result is verified, and what an agent may assume about dry-run,
input preservation and repeatability. A planning agent consumes it instead of `SKILL.md`.

About 950 KB, almost all the 42 `tools` entries. `--tool NAME` (repeatable; `cut` or
`cut.py`) keeps only the named tools, every other key as-is: about 55–85 KB for one tool.
An unknown name is refused (exit 2) with the tool list; `doctor` does not take the flag.

Derived from the code that runs, not maintained beside it: the tool list is every
`scripts/` script not starting with `_`; every `input_schema` is generated from the
script's `argparse` parser when printed, so a new flag appears with no other edit; facts
a parser cannot express (role, required ffmpeg components, verification/visual policy)
live in one table in `scripts/_contract.py`, checked against scripts, MCP server and
installer by `tests/test_contract.py`. Detail is in the files at the end.

## Versions and floors

`contract_version` (`2.0`) is the document shape — changes when a key is renamed, removed
or changes meaning. `skill.version` (`3.10.1`) is the npm/package.json version — any
release. Adding a tool/flag keeps `contract_version`; a ToolSpec shape break bumps it.
Pin `contract_version`, read `skill.version` for provenance, pin the skill by npm version
or git tag, not `main`. The prose tool count here, in README, `SKILL.md` and
`package.json` is checked against `scripts/` on every CI run
(`test_docs_tool_count_matches_the_real_tool_list`).

Floors since 3.0.0: **Python 3.10+** (stdlib only), **FFmpeg/ffprobe 6.1+**. A tool
refuses an ffmpeg/ffprobe it can read as older than 6.1 (`kind: missing_tool`, exit 127,
`error.reason: ffmpeg_unsupported`); an unreadable git/vendor version is not refused.
`doctor` lists below-floor Python/FFmpeg in `unsupported`, `ok: false`; the `npx`
installer skips Python < 3.10.

## Stability and deprecation (3.x)

Whole of 3.x: tool ids (`ffmpeg-skill/<name>`) and script names never removed/renamed;
CLI arguments never removed, renamed or made newly required (new optional ones may be
added); `--json` / `contract --json` / `doctor --json` keys never removed or retyped (new
keys may be added); exit codes unchanged (0 success, 1 failure incl. ffmpeg, 2
unknown/undecidable in `doctor`, 124 timeout, 127 missing tool, 128+signal interrupted);
`contract_version` unchanged; MCP names/`inputSchema` properties derive from the above;
behaviour for same input+arguments changes only for a defect or FFmpeg change, with a
CHANGELOG line. Not covered: `--help` wording, descriptions, stderr, `details`/`notes`
free text, `scripts/_*.py` internals, evals, `.claude/` skills.

Retirement is three steps, never one: **deprecate** in a minor (old form works, stderr
warning naming replacement, CHANGELOG "deprecated", `--help` `(deprecated: use ...)`),
**keep** ≥2 further minors or 90 days (longer wins), **remove** only in the next major
under "Removed" with the deprecating version. A defect fix is a patch + CHANGELOG line,
not a deprecation. Top-level `deprecated`/`removed` carry this machine-readably;
`deprecated` is empty in 3.0.0 (Python 3.9, FFmpeg 5.x settled into `removed`).
Enforcement, the 2.0/3.0 waivers and "What 2.0/3.0 changed" tables — incl. `cut.py` 3.0
defaults (edit list kept, SDR HEVC stays HEVC, `--vfr-guard sampled`; restore 2.x with
`--no-edit-list`, `--no-keep-hevc`, `--vfr-guard average`) — are in the history detail.

## Skill

Top level: `contract_version`, `deprecated`, `removed`, `skill` (`id`, `version`,
`execution_mode: "local"`, `kind: "execution"`, `entrypoints: {cli, mcp, contract,
doctor}`, `not_provided`), `requirements`, `execution` (`shell`, `arbitrary_executables`,
`network`, `input_mutation` all `false`; `model_downloads`), `tools`, `provides`,
`capability_map`, `capabilities`, `invocation`, `json_output`.

An execution skill: measures, transforms, verifies media with local FFmpeg; does not
reason, plan, decide or hold a project model (`not_provided`: AI reasoning, decisions,
production plans, project IR, approvals, network access, transcription engine). Sole
network caveat: transcription weights — skill code opens no connection, but
faster-whisper (in-process) and parakeet-mlx/openai-whisper (child processes) may fetch
weights on first `--transcribe`; `execution.model_downloads` says which, per engine.

## ToolSpec

One entry per tool under `tools`, sorted by stable id (`ffmpeg-skill/cut`, …):
`id`/`name`/`version`/`executable` (`scripts/cut.py`); `examples[]` (`{prompts[], command}`
from SKILL.md's "User says"/"Do" rows, parsed at read time, ≥1 per tool); `role` (below);
`capabilities.required` and `optional[]` (`{capability, when}`); `inputs`/`outputs` in
words; `input_schema` (argparse `properties` by dest with `type`/`cli`/`enum`/`default`/
`description`, `required`, `positional`, `mutually_exclusive`); `output_schema`;
`supports_dry_run`/`dry_run`; `supports_json`/`supports_json_brief` (brief: `probe` →
compact `summary`, `commands` → count, per-step `verification` dropped, verdict stays;
failures identical); `mutates_input` always `false`; `produces_artifact`;
`verification: {required, tools}`; `requires_visual_verification` (run `look`, inspect
PNG); `unverified_properties` (results carry it as `unverified`);
`reencodes_video`/`reencodes_audio` (`always|never|conditional` when that stream is
present; conditional `cut, export, render, batch, verify, caption, color, join` carry a
`reencode_note`; visual `fit, overlay, graphics, multicam, silence` re-encode audio too —
never assume the audio codec survives); `audio_only`; `video_required`;
`deterministic_inputs`/`idempotency_hint`; `mcp` name + positionals.

### Roles

One row per tool; a test compares both tables here with `contract --json`.

| Role | Tools |
|---|---|
| `analysis` (measures, writes no media) | cropdetect, probe, scenes (`--sheet` PNG, `--edl` text list) |
| `analysis_and_execution` | loudness (`--measure-only`), silence (`--list`), sync (offset JSON without `-o`) |
| `execution` (writes an artifact) | audio, background, batch, broll, caption, color, crop, cut, deinterlace, denoise, export, fit, freeze, graphics, grid, insert, join, loop, metadata, multicam, overlay, pad, proxy, redact, render, reverse, sequence, speedramp, sphere, stabilize, straighten, waveform |
| `verification` | check, look, report, verify |

`batch` writes per input only when a step names `{out}` (or a render project); a step
writing a default output without `{out}`/`-o` is refused
(`error.reason: step_writes_without_out`), later rows `skipped: "recipe_refused"`.

### Verification policy

"Probe first, verify last", per tool:

| Tool | After it wrote an artifact, run |
|---|---|
| audio, batch, cut, metadata, silence, sync | probe |
| export, loudness | probe, check |
| background, broll, caption, color, crop, deinterlace, denoise, fit, freeze, graphics, grid, insert, join, loop, multicam, overlay, pad, proxy, redact, reverse, sequence, speedramp, sphere, stabilize, straighten, waveform | probe, look |
| render | probe, check, look |
| check, cropdetect, look, probe, report, scenes, verify | nothing | `requires_visual_verification` is true exactly for the
`look` rows, per tool not per run: audio-only `join`/`render` templates need no `look`
(`Look: not needed`). `check` rows carry `kind: format|judgement`,
`basis: requirement|guidance` — platform upload limits are guidance (WARN, never FAIL),
caller-stated limits are requirements. Check rows, `--content`/`--compare`/`--levels`: ToolSpec detail.

### Dry run

Prints the commands it would run, `dry_run: true`, no output probe, `verified: false`,
empty `verification`; measured by tests behind a recording fake ffmpeg, not merely
declared. Exceptions (per tool in `dry_run`): `probe`/`check` read-only (ffprobe runs);
`sync, multicam, scenes, cropdetect, report, silence, loudness, stabilize` still measure
(artifact/side files skipped); `metadata --auto-chapters`, `cut --snap beats` decode to
measure; `overlay` measures multi-line `--text` on FFmpeg 8.0–8.1.0; `probe --analyze`
decodes to sample levels; `render`/`batch` dry-run each stage/step; `verify` has no dry-run. Dry and real
runs report the same missing filter/encoder. `cut --dry-run` cannot know where a copy
lands: a `copy`/`smart` plan lists in `possible_reencode_reason` what a real run may add
(`tolerance`, `copy_failed`, `stream_lost`, `concat_fallback`, `smart_fallback`).

### Common flags

`--codec h264|hevc|av1|prores` + `--quality N` (CRF; default 18, `proxy.py` 30) on every
re-encoding tool (`common`, resolved in `_common.encoder_args()`): hevc keeps HDR Main10
+ tags, 8-bit BT.709 for SDR; av1 SVT-AV1, libaom fallback; prores 422 HQ, `.mov`/`.mkv`;
h264 refuses HDR (`kind: input`). No `--codec` = unchanged (x264 SDR, x265 Main10 HDR).
SDR is tagged BT.709, BT.601/RGB sources converted so label and pixels agree.
`export.py` refuses `--codec` (presets decide), keeps its own `--crf`; `--crf` elsewhere
removed in 2.0.

`--hw`/`--no-hw` (same tools + `export.py`; `render`/`batch` forward): h264/hevc/prores
to Apple VideoToolbox on Apple Silicon, AV1 stays CPU; `FFMPEG_SKILL_HW=1` makes GPU the
machine default (export presets ignore it). No `libx264`/`libx265` but matching
VideoToolbox → VideoToolbox without `--hw`. A refused VideoToolbox job re-encodes on CPU
(`hw.fallback`/`hw.notes`); other failures are not retried. VideoToolbox quality is not
CRF-equivalent; `encoder`/`hw` keys say what ran.

`--plan FILE`: dry run plus plan document (`plan_version: 1`, tool, argv, cwd,
fingerprinted `inputs`, `unbound_inputs` not yet existing, `output`, `verify` steps).
`render.py FILE` executes it, refusing changed inputs (`plan_inputs_changed`).
`verify.py`/`render.py` refuse `--plan`. Colour/hw/plan: ToolSpec detail.

### Repeatability

No state, no randomness; `deterministic_inputs: false` only for `verify`, `cropdetect`.
`idempotency_hint`: `bit_exact` — probe, check, scenes, look, metadata, background;
`content_equivalent` — every encoding tool, cut, sync, report; `cached` — batch
(content-hash cache), render only with `--cache DIR` (hint stays `content_equivalent`);
`environment_dependent` — verify, cropdetect. Hints describe CPU encoders: VideoToolbox
results are `content_equivalent` at best.

## `provides` and `capability_map`

`provides`: the 42 tools as `[{"id": "ffmpeg-skill.<tool>", "lifecycle": "EXPERIMENTAL",
"tool_id": "ffmpeg-skill/<tool>"}]` for `kajisho5/AI-video-production-OS`, sorted, derived
from `public_tools()`, purely additive. `capability_map`: small hand-authored
`[{"capability": "<domain>.<verb>", "tool_id", "params"}]` lookup (`video.trim` → `cut`;
`video.reframe` → `fit` with fixed `params: {"fit": "crop"}` — fixed inputs, not
defaults). It executes nothing; the skill never picks a capability for the caller. Kept
deliberately short: mechanical lookups only (no `video.highlight` — `scenes --highlights`
ranks by measured proxy, not understood content).

## Delivery table and templates

`scripts/_platforms.py` is the one table delivery tools read — per destination (`tiktok,
reels, shorts, youtube, youtube-hdr, youtube-av1, x, linkedin, facebook, podcast`, plus
`broadcast`/`custom`): `frame`, `fps`, `spec`, `safe`, `caption` defaults, `preset`,
`check`. Internal, not a tool. `check.SPECS`, `export.PRESETS`/`PLATFORM_OF` derive from
it, so frame/cap/loudness/spec are one value. Exceptions: `youtube4k` is 2160p; no
`youtube*` preset trims at YouTube's 12-hour limit (check reports it). Aliases
(`youtube-shorts`/`yt-shorts`=shorts, `yt`=youtube, `instagram`/`ig`=reels, `twitter`=x,
`fb`=facebook) accepted by check/export/caption/graphics/overlay/look/render.
`render --template NAME INPUT` fills `templates/<name>.json`; `--template all`/comma list
renders each destination + `<stem>_pack.md`.

## Capabilities and doctor

Names: `ffmpeg`, `ffprobe`, `encoder:`/`decoder:`/`filter:`/`bsf:<name>`,
`external:whisper`, `external:parakeet`. `capabilities.required`/`optional` are unions
over tools; detection (default) adds `available`/`missing`/`missing_optional` from
`doctor` (`--static` omits it). No environment values are printed — only capability lists,
versions, ffmpeg/ffprobe paths, a font path. Read a pasted `doctor` before posting it.

Per capability: `available`/`missing` from a read listing; `unknown` when unreadable —
never folded into either. `doctor` exits 0 all required available, 1 missing or below
floor (`unsupported`), 2 required only unknown; `ok` only for 0. `doctor.tools` gives
per-tool `usable: yes|no|unknown` + `missing`/`fix`/`unknown`/`covered_by` — overall
`ok` ≠ every tool usable. `covered_by`: VideoToolbox standing in for a missing
`libx264`/`libx265` (in neither available nor missing, blocks nothing, not
CRF-equivalent). macOS Homebrew lean `ffmpeg` is substituted by the same prefix's
keg-only `ffmpeg-full` (`ffmpeg_source: "homebrew-ffmpeg-full"`); nothing else is.

`external:whisper`/`parakeet` are optional for `caption`/`silence --transcribe`, never a
dependency (caller transcript accepted); `--engine auto` = Parakeet for English, Whisper
otherwise. Informational, never affecting `ok`/`usable`/exit: `ffmpeg_security` (offline
CVE table, ffmpeg.org/security.html checked 2026-10-22; "older than upstream fix", never
"vulnerable"), `gpu_encoders` (build capability, not proof GPU accepts a job), `hw`
booleans, `fonts` (default font, per-script coverage, emoji render-probe mode; `missing`
script → caption/graphics/overlay refuse rather than render boxes, `unknown` runs with a
warning).

## Invocation

Structured arguments canonical (CLI or MCP): positionals in `input_schema.positional`
order, `key` → `--key` (`_`→`-`), booleans bare flags, arrays repeated, `output` → `-o`,
`loudness.lufs` → `-I`, `--json` appended except `probe` (JSON by default) and `look`.
Dash-leading values go as one `--flag=value` token; any dash-leading positional puts all
positionals after `--`. MCP `{"argv": [...]}` is compatibility only (`canonical: false`).
Nothing runs a shell or executes anything but the named script, `ffmpeg`, `ffprobe`.

## JSON output

Non-finite numbers never appear: `-inf`/`inf` → strings, NaN → `null`,
`allow_nan=False`. Success (exit 0): `output_schema` document with `status: "completed"`,
`output`, `dry_run`, `commands`, output `probe` when a file was written (`probe` prints
its measurement directly). Writing tools report `verification` steps and `verified`
(true only if written, probed, every step met target; a spec miss stays `completed`,
`verified: false`, fix in `notes` — key on that one field). `verify_output`
(`scripts/_common/probe.py`) decides success, not ffmpeg's exit code: file exists,
non-empty, ffprobe finds a stream; a 0-byte artifact is `kind: output` and removed.
`unverified` lists unmeasured properties — pass it on with any verdict.

Failure (non-zero; 127 ffmpeg/ffprobe missing): stderr message; with `--json`, stdout
`{"status": "failed", "exit_code", "error": {"kind":
"input|ffmpeg|output|missing_tool|timeout|verification|interrupted", "message", "code",
"retryable": false}, "commands"}`. `code` statically relabels `kind`; `retryable` always
`false` today. Optional `error.hint` = flag change making retry meaningful; refusals add
`error.reason` (stable snake_case, `json_output.error_reasons`, e.g. `output_exists`,
`output_is_input`, `media_path_is_url`) + `error.details` — never parse prose.
`kind: ffmpeg` adds `ffmpeg_returncode` (process exits 1). Child-tool `reason`/`details`
are forwarded. Timeout/interrupted: 124 or 130/143; a written deliverable is named as
kept, not "nothing was written".

Honesty, additive: `source_carry: {kept, dropped}` (subtitles, chapters, cover art,
surround channels, attachments, extra video streams, creation_time, audio_language,
timecode vs output — report, not check); `diagnostics: {warnings, fallbacks, skipped}`
(codes in `json_output.diagnostic_codes`); a result that is not the one asked for says so
(`verified` conjoins stage/row steps, unmeasurable steps fail with `reason`, deliberate
changes are fields like `trimmed`). Audit events append as JSON lines, never under
`--dry-run`; unwritable log warns, never blocks. Full shapes/reasons/codes: json detail file.

## MCP relationship

`mcp/server.py` is transport only, no tool table/schema: argparse → ToolSpec.input_schema
→ contract → `tools/list` inputSchema, built at start-up; script changes change MCP with
no `mcp/` edit. Structured-arguments note sent once in `initialize` instructions. No
schema lists `json`/`progress` (server-set; sending them is not refused). `readOnlyHint`
only `probe`/`check`/`cropdetect` (MCP `--plan` refused, `read_only_plan_refused`, no
file written); others `destructiveHint: true`. Hints are not a security boundary.
`tools/list` defaults to core 12 (`render, look, caption, export, check, fit, cut, audio,
loudness, graphics, silence, probe`); all 42 callable by name;
`FFMPEG_SKILL_MCP_FULL=1` lists all. Five prompts (`reel, podcast, multicam,
delivery_check, hdr`) via `prompts/list`/`get` name command lines, not new tool calls.

## Consuming the contract

1. `ffmpeg-skill contract --json` once; register skill by `skill.id`, tools by `id`.
2. Resolve `capabilities.required` against `capabilities.available` before planning.
3. Pick by `role`, `inputs`/`outputs`, `video_required`, `audio_only`.
4. Build the call from `input_schema` + argument mapping; plan with `--dry-run`.
5. Run, parse `output_schema`, run `verification.tools`, add `look` when
   `requires_visual_verification` and the output has video.

Measurement documents (`probe`, `check`, `scenes`, `sync`) are ffmpeg-skill's own shapes;
convert in the agent's adapter. No agent-specific code in the skill.

## Where things live

`scripts/_platforms.py` delivery table · `templates/*.json` render templates ·
`scripts/_contract.py` generator (`--json`, `--static`, `doctor`) · `bin/install.js`
(`contract`, `doctor`) · `tests/test_contract.py` schema/consistency/MCP/dry-run/JSON/
verification/real-media · `evals/contract/` contract-only questions ·
`tests/release_check.sh` packed+installed contract check.

## Detail Files

Open with `muse.read` when pointed there or the full rule is needed (all under
`~/workspace/custom-skills/video/`):

- `ffmpeg-contract-history-detail.md` — stability enforcement, waivers, What 2.0/3.0 changed. Migrating majors, retiring a surface.
- `ffmpeg-contract-toolspec-detail.md` — ToolSpec notes, batch refusals, check rows, dry-run tests, colour conversion, `--hw`, `--plan`, repeatability.
- `ffmpeg-contract-delivery-detail.md` — `provides`/`capability_map` rationale, delivery-table fields, 1.14 additions.
- `ffmpeg-contract-capabilities-detail.md` — doctor states, ASR routing/downloads, `covered_by`, Homebrew substitution, CVE table, fonts/emoji.
- `ffmpeg-contract-json-keys-1-13-detail.md` — JSON keys 1.13–1.18, non-finite numbers, silent tracks.
- `ffmpeg-contract-json-keys-2-2-detail.md` — JSON keys after 2.2.2–2.18: encoder/hw, cut reasons, verification provenance.
- `ffmpeg-contract-json-keys-2-20-detail.md` — JSON keys 2.20–3.8: verification steps, silence, alpha presets, smart cut, fit picture.
- `ffmpeg-contract-json-keys-alpha-asr-detail.md` — alpha-path keys, `font_used`, ASR refusals, ffmpeg failure classes.
- `ffmpeg-contract-json-detail.md` — invocation detail, success/failure shapes, every `error.reason`, source carry-over, diagnostics, audit log.
- `ffmpeg-contract-mcp-detail.md` — MCP translation, annotations, core-12 `tools/list`, prompts, JSON-RPC errors.
